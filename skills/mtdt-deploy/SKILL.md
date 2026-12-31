---
name: mtdt-deploy
description: Promote Salesforce metadata between orgs with mtdt.io. Use when the user asks to deploy, promote, or push Salesforce metadata (Apex classes, flows, fields, objects, permission sets, ...) from one org to another (dev → QA, QA → staging, staging → production), to deploy a local zip (SFDX project or Metadata API package) to an org, or to validate such a deployment. Also use for creating and editing Work Items, archiving/restoring cards, creating linked deployments, linking/unlinking existing deployments, and reading project environments, groups and delivery status. Covers the full workflow — create deployment, save its component selection, check it (check_deployment), dry-run actions, validate by ID, then deploy for real (quick deploy when eligible).
---

# Deploying Salesforce metadata with mtdt

You have the `mtdt` MCP server connected. It promotes metadata between the Salesforce orgs
connected to the user's mtdt.io team. Follow this workflow; do not skip `check_deployment` on shared or
production targets.

## Work Items, deployments and runs

| Entity | Purpose | ID used by MCP |
|---|---|---|
| Work Item | A project change: a manual card or a tracker ticket. Tracks its delivery along the environment chain. | `work_item_id` (UUID), with explicit `project_id` |
| Deployment | A reusable source→target draft containing saved components, overrides, deletions and execution settings. | `deployment_id` (number); `create_deployment` and `get_deployment` return it as `deployment_id` |
| Run | One attempt to validate or deploy a snapshot of the saved draft. The same deployment can have many runs and outcomes. | Launch returns `task_id` for asynchronous execution; poll deployment status using the deployment ID, never substitute the task ID |

A card can link to several deployments, and a deployment can serve several cards. These
associations let recorded runs contribute to delivery status; sharing a deployment does not
create a group. A group has a separate master and shared group deployment.

Creating a draft, editing its composition or changing a card association does not start a run.
Save and inspect the composition, dry-run the run, then validate/deploy by deployment ID.
A validation checks the package; it is not delivery. Unlinking does not undo changes in Salesforce.

## Read projects and Work Items

For status questions, use this read-only route without creating or running a deployment:

1. `list_projects({"team_id":"<optional-team-uuid>"})` discovers project IDs together with each
   project's ordered environments (names, kinds, positions, Salesforce org IDs, and
   `promotes_to_environment_id`: the environment each one promotes to, null at the end) and
   `work_items_ready` (at least two environments; existing cards can still be read in an
   unconfigured project). Omit `team_id` to read all visible projects. There is no automatic or
   saved current project.
2. `list_work_items({"project_id":"<project-uuid>"})` returns the non-archived cards of that
   project as short rows (key, caption, status, current/reached/next environment names,
   `validated_into`, `done`, linked `deployment_ids`, `bring_in`, group), 20 per page (`limit` up to 100).
   `total` counts every matching card; pass `next_offset` with the same filters until it is null
   to read them all. Use
   `status:"archived"` or `status:"all"` explicitly for archives. To find a card without knowing
   its project, pass `q` (key or caption text) or `deployment_id` (cards linked to that deployment)
   instead of `project_id`; rows then carry `project_id`.
3. `get_work_item({"key":"KAN-6"})` or `get_work_item({"work_item_id":"<item-uuid>"})` reads one
   card in full: tracker reference, active group/master context and delivery history. Add
   `project_id` only when it answers `ambiguous_work_item` (the key exists in several projects).

Report `delivery.reached_environment` as confirmed delivery that still stands. `current_environment`
may instead be the start working environment when nothing has reached an environment yet; it is
null for an undelivered card when the project has several start environments.
`bring_in` lists environments the card was delivered past but is not in (and was not dismissed
for): it still has to be brought into them.
`validated_into` is checked, not deployed. A successful rollback takes back the earlier deliveries of
that deployment: the card returns to the environment its other deliveries put it in, and `rolled_back`
marks an environment where none is left. A failed rollback changes nothing. `next_environment`
and `readiness_hint` are informative; they do not authorize promotion. Linked deployments and their
latest run/validation outcomes appear in `delivery.deployments`.

For a group participant, its own `delivery` and the master's `group_delivery` are separate; use
`based_on_work_item_id` to identify whose history is being described. Group IDs, master ID, state
and deployment ID come from the active group context. Do not describe the master's deployment as
an independent deployment of each participant.

If a project/item is not found, check the explicit IDs and access; do not switch projects automatically.

## Create and maintain Work Items

- Create manual work with `create_work_item({"project_id":"<project-uuid>","caption":"Billing change","description":"Optional context"})`.
  For a tracker ticket use `provider` (`jira`, `clickup`, `asana`, `azure_devops`) and `external_id`
  instead of caption/description. The server reads the ticket's text. Existing tickets return
  `created:false` without rewriting the card, reopening it or moving projects. A ticket in another
  project returns `ticket_project_mismatch`; use that project explicitly.
- Only creation needs two configured environments (`project_setup_required`). Existing-card edits,
  restore and deployment links remain available when a project's chain is incomplete.
- `update_work_item` requires project and item IDs and accepts only changed `caption`/`description`;
  `description:null` clears the description. Ticket-linked text rejects with `tracker_fields_readonly`.
  To detach the ticket, send `unlink_ticket:true` alone, then edit in a separate call. The current
  text is retained. Use `force:true` only when the user deliberately requests an override; it does
  not grant permissions, and a later tracker sync can replace the text.
- `update_work_item` with `status:"archived"` archives the card and `status:"open"` restores it.
  Repeating the same status is a no-op; archiving neither deletes the card nor detaches deployments.
  An active group returns `group_operation_required`: leave the group explicitly in the UI first.
  Text and status may go in one call: the text is saved first, then the status, and the answer
  reports `text_changed` and `status_changed`.
- Manual creation is not idempotent. After an uncertain response, inspect `list_work_items` before
  repeating it. Mutation tools require Run (`mtdt:deploy`) consent and the user's edit permission.
- To create a deployment for existing cards, pass both `project_id` and `work_item_ids` to
  `create_deployment` alongside its normal source/target. All cards must be open and in that project
  and team. Creation and linking happen in one MCP call; the chosen source can still be local files,
  org, repo or backup. The environment chain does not replace the requested source.
- If creation returns `work_item_link_failed`, the returned `deployment_id` already exists.
  `linked_work_item_ids` are confirmed; `unconfirmed_work_item_ids` need inspection (a network error
  may hide a committed link). Do not repeat creation. Inspect that deployment and the cards first;
  use `update_deployment` `link_work_items` for intended missing associations, or correct them in the UI.
- Use the UI for editing group membership; promotion of an existing group is supported through
  its master as described below.

## Link or unlink an existing deployment

Use `list_deployments` to find the existing draft and `get_work_item` to inspect the card and its
current links. Then call `update_deployment` with Work Item ids of the deployment's team; the
project comes from each card and the server handles the product RPC's link snapshot.

```json
{"deployment_id":42,"link_work_items":["<item-uuid>"],"unlink_work_items":["<other-item-uuid>"]}
```

- `link_work_items`, `unlink_work_items` and `work_item_ids` take at most 100 IDs per call; split a larger set.
- `link_work_items` attaches the deployment to open cards. Restore an archived card explicitly
  first (`work_item_archived`). An org comparison is not a deployment. A group assembly belongs to
  its master, so an invalid attachment fails with `group_operation_required`.
- `unlink_work_items` removes only those cards' associations; it also works on archived cards. It
  does not delete the deployment, change its saved config, cancel a run or roll back Salesforce. A
  locked group fails with `group_operation_required`; use **Unlink deployment from group** in MTDT
  UI. Do not detach members or unlock a group as an automatic fallback.
- Links are applied after the rest of the edit is saved. A failed link is listed in
  `changes.work_items.failed` with its error; everything else in that call is saved, so retry only
  the failed ids.
- Both return `linked` and `changed`; repeating the same operation is a no-op (`changed:false`).
  `work_item_links_changed` means refresh the card/deployment links and confirm the intended
  operation again, without blind retry. `work_item_link_superseded` means the historical carrier
  was replaced; inspect the current deployment instead of reattaching that carrier.
- Inspect `get_work_item` after either operation. Linking a deployment that already has successful
  runs can immediately change the card's displayed delivery state; unlinking removes that link's
  contribution. Neither call deploys metadata or creates a group.

## Promote a Work Item to the next project environment

Use this path when the change has already reached an environment and should move onward.
For the initial deployment, use `create_deployment` with the card IDs instead.

1. Read the card with `get_work_item` and the chain with `list_projects`. Call
   `promote_work_item` with `dry_run: true`, `project_id`, `work_item_id` and the environment
   **from which** to promote:

   ```json
   {"project_id":"<project-uuid>","work_item_id":"<item-uuid>","from_environment_id":"<environment-uuid>","dry_run":true}
   ```

   The dry run calls the same read-only operation as the MTDT Promote dialog (the tool, dry run
   included, needs Run (`mtdt:deploy`) consent).
   The product derives the next environment and donors from their delivered runs. It returns
   `verdict`, pending/blocking deployments, existing `carriers`, the **full** `fold` (components,
   smart overrides and deletions), delta options, `scope_fingerprint` and optional `stack` context.
   A green card alone does not prove readiness. The dry run does not create a draft or start a run.
   `bring_in_overlaps` names cards that still have to be brought into the from environment and
   share a component with this promotion. Tell the user; it is advisory and never blocks.
2. Review the verdict: `not_ready` needs its pending work resolved; `reopen` means open/reuse the
   existing carrier; `already_promoted` means this hop is complete. Read any `blocker` and donor
   reasons. If a full or delta creation is offered, explain the target, composition and deletions.
3. Call `promote_work_item` again without `dry_run`, with the same three IDs and the dry run's
   unchanged `scope_fingerprint` (without it the answer is `dry_run_required`):

   ```json
   {"project_id":"<project-uuid>","work_item_id":"<item-uuid>","from_environment_id":"<environment-uuid>","scope_fingerprint":"<scope_fingerprint from the dry run>"}
   ```

   Optional `caption` names the draft. `mode` defaults to `full`; `delta` requires
   `delta_allowed:true` and selects only the calculated difference from the dry run's full fold.
   For replacement in full mode, pass explicitly reviewed open carrier IDs as `supersede` using
   the dry run's `supersedable`; do not silently choose replacements. Delivered carriers cannot be
   replaced, and delta cannot replace the carrier whose contents it subtracts.
4. For an existing group use its master, pass `stack_version` = the dry run's `stack.version` and full
   mode without `supersede`. The product assembles the participants into one group deployment
   and locks the group as in the UI; this is distinct from an ordinary card/deployment link.
5. `scope_changed` or `stack_changed` requires a fresh dry run and another review; do not silently
   retry with a replacement fingerprint/version. Other product refusals retain their code and
   details. Creating is not idempotent: after an uncertain response, inspect the card's carriers
   before repeating it.
6. Success returns the new draft's `get_deployment` card plus `deployment_id` (also the original
   product `id`), `to_environment_id` and `mode`. If `supersede_failed` is present, the new draft exists but replacing some old carriers
   failed: keep the returned ID and inspect/correct the state in MTDT, rather than creating again.
   The product can link other cards that share donor content. Inspect resulting links; creation
   retains the product's existing best-effort link handling rather than promising an atomic batch.
7. This creates a **draft only**. Inspect the saved composition in the returned card, run
   `check_deployment`, and call `validate_deployment` / `execute_deployment` with `dry_run: true`
   before running them by ID as usual. The promotion dry run describes the assembled composition;
   the validate/execute dry runs describe the execution settings.

## 1. Resolve the target (and source)

- `list_orgs` to see connected orgs, or `list_orgs` with `query`: the user's free-text name ("QA",
  "acme prod"), part of the URL, or an org type ("production", "sandbox"). **Never assume the top
  hit** — confirm with the user, especially when a candidate has `org_type: production` or
  `is_important: true`. An org with `expired: true` (a scratch org past its expiration date) or
  `reauth_required: true` cannot be deployed to, validated against or read: pick another org.
- An org with `mcp_access: "read"` can be a source and can be read, but `validate_deployment` and
  `execute_*` refuse it as a target with `org_read_only`: the user set AI agents to Read only for
  it. Validate and deploy into it in mtdt, or ask the user to change the level (Profile → MCP, or a
  team admin in Team Settings → MCP). Orgs the user hid from AI agents are not listed at all.
- Source can be an org, or a git repo, metadata backup or uploaded archive from `list_sources`
  (`kind` narrows to `repos` / `backups` / `archives`); each row's `use_as` names the
  `create_deployment` parameter that takes its id. Backups are listed only when actually usable as a
  deploy source (status done with the archive present), each with a human `label` — pass
  `include_unusable: true` to also see the rest, each carrying an `unusable_reason`.
  A zip or project the user has locally is always uploaded fresh, see
  [Deploying a local zip](#deploying-a-local-zip): an archive with the same name in
  `list_sources` is an earlier upload, not this file.
- **Changes in local files?** If the user's changes are in the working directory (an SFDX
  project, a Metadata API folder, or a zip of either) and they did not name a source org, those
  files are the source: zip them and follow [Deploying a local zip](#deploying-a-local-zip). Do
  not pick an org whose metadata only looks related.

## 2. Create the deployment (or resume one)

- Resuming rather than starting fresh? `list_deployments` shows the team's existing deployments
  with source/target labels and each one's latest run — reuse its id instead of creating a
  duplicate. Read `get_deployment(deployment_id)` before editing a resumed draft: its saved
  composition may already contain components, deletions or partial selections configured in the UI,
  and it shows the saved test level, linked Work Items and recent runs.
- `create_deployment` with exactly one source (`from_org_id` / `from_repo_id` /
  `from_backup_id` / `from_archive_id`) and `to_org_id`; a source org must differ from the target. For Work Items include `project_id` and
  `work_item_ids` in this call. It returns the same card as `get_deployment`, with the
  `deployment_id` used below; check for an error first.
  Pass `caption` (short title) and, when you know what you are shipping, `description` — on a
  push-to-git deploy it becomes the git commit message (`update_deployment` can change
  it later). A backup source must be **usable** — finished, with its archive present: otherwise
  `create_deployment` returns `{ error: "backup_not_usable", reason }` and creates nothing, so pick
  another backup from `list_sources` with `kind: "backups"` (it lists only usable ones) or run
  `run_metadata_backup` first and wait for it to finish.
- **Repo, backup or archive as the source?** The deployment is populated asynchronously — call
  `get_deployment(deployment_id)` with `wait_seconds` (up to 50) until `ready` is `true` before
  browsing or validating: it answers as soon as both sides are ready or one failed, and a repo,
  backup or archive side can take several minutes. Each side (`source` / `target`) carries
  its `readiness` and the population task behind it, so `"failed"` comes with `task.error` (a
  partial or unfinished backup has no archive to unpack; an org may need re-auth). A failed side
  does not recover by polling — tell the user the error and create a new deployment from a usable
  source.
- **Source `readiness: "expired"`**: the metadata loaded from a backup, archive or repository is
  cleared 7 days after the load. The source is not empty, but nothing can be browsed, exported,
  checked, validated or deployed until the user presses **Unpack again** (**Load again** for a
  repository) on the deployment in the mtdt web app. Polling does not change it. Or create a new
  deployment.

## 3. Browse, then save the components

- `browse_metadata` with the `deployment_id` and a metadata type — it retrieves the type from the
  source org on first call and returns one compact row per component. Filter server-side with
  `name_contains`, `modified_since` (ISO date), or `modified_by` (display names: the last author
  or anyone in `change_authors`, the people who changed the component in the last 30 days).
  `last_modified_by` is `"Salesforce"` for a profile or permission set change the audit trail
  shows no person for, and null when the author is unknown.
- Rows come 25 per page (`page_size` up to 200), most recently modified first; `total` counts every
  matching component. Pass `next_page` with the same filters until it is null to read the rest.
  The retrieval status below describes the source, not whether one page holds every name.
- If it returns `{ status: "retrieving", partial: true, task_ids }`, the retrieval is still
  running and `components` holds only what has landed so far — **call it again with the same
  args and `wait_seconds`** (up to 50; without it the call waits 15 s) — safe to repeat,
  duplicates are impossible.
- `{ status: "names_ready", task_ids }` means every component **name** of the type is listed
  while Salesforce is still reading the contents. The list is complete: pick and save components
  now instead of polling. A validation started before the contents arrive reads them itself.
- Treat the list as complete only at `status: "names_ready"` or `"ready"` (0 components is a
  valid ready).
- `{ status: "retrieval_failed", failed_tasks: [{ id, status, error }] }` means the retrieval
  failed on the Salesforce side for **part** of that type (large Profiles timing out is the
  classic). The list in `components` may be incomplete. mtdt re-queues the retrieval automatically
  (up to 3 times): call `browse_metadata` again with the same args to get the list, and report
  `failed_tasks[].error` to the user only if the failure keeps repeating. The type is **not** empty.
- `{ status: "expired" }` means the metadata loaded from the backup, archive or repository was
  cleared after 7 days, not that the source is empty: follow the hint (see section 2).
- Types are fuzzy-resolved ("ApexClass" → `classes`); an unknown type comes back as a structured
  reject with `did_you_mean` suggestions — fix and retry.
- Components of installed managed packages are not listed: their absence does not mean the org
  lacks them.
- To look at an org without creating a deployment, pass `org_id` alone (any org from `list_orgs`);
  a list older than 5 minutes is read from the org again. An org that expired or must be
  re-authenticated answers `org_unavailable`.
- If the user already told you exactly which components they changed (or you edited the files
  yourself), you can save them without browsing. `add_components` does not check that a name
  exists in the source and saves a misspelled name as given, so browse the type when you are not
  sure of the exact spelling.

**Auto Collect: what changed in the source since a date.** `autocollect_deployment` runs the
web app's Auto Collect for a deployment with a Salesforce source org:

- `action: "start"` with `since` (ISO timestamp with `Z` or an explicit timezone, within the last
  31 days) and optionally `types` (omit them for the deployment scope). It starts an asynchronous
  collection and returns its `scan_id`; it changes no selection and never deploys.
- `action: "read"` with that `scan_id` (or none for the latest scan) returns progress and pages of
  component names with modification dates and authors. Call it every 15 seconds until the scan
  is terminal, then follow `next_cursor` with the same filters until it is null, including empty
  pages. `include_items: false` returns progress only; `type` and `modified_by` (a Salesforce
  User Id, matching anyone who changed the component in the window) filter the rows.
- Pass the chosen rows' type and name unchanged to `update_deployment` `add_components`; no
  `browse_metadata` step is needed for them.
- Results are kept for 24 hours. A partial or expired result does not show that nothing else
  changed, and a collection does not find deletions.
- A repeated `start` with the same arguments reuses the active scan; a different active scan
  answers `collection_in_progress`. If a `start` response was lost, `read` the latest scan before
  starting again. `action: "cancel"` needs `scan_id` and stops only that scan; cancel only a scan
  the user chose to stop.

Browsing does not change the deployment selection. Save the chosen full components with
`update_deployment` `add_components` (types can be API names such as `ApexClass` or canonical names
such as `classes`; names as in package.xml, `Folder/Name` for reports, dashboards, email templates
and documents). The same call can set the test level, caption, description and Work Item links:

```json
{"deployment_id": 42, "add_components": {"ApexClass": ["FooService", "FooService_Test"]}, "test_option": "specific", "tests_to_run": ["FooService_Test"]}
```

- Repeat adds are no-ops. `remove_components` takes the same shape and removes the components
  from the saved selection; it does **not** delete them from Salesforce.
- `test_option` / `tests_to_run` save the test level used by every later `validate_deployment` /
  `execute_deployment` that gets no `test_option` — the same setting as the Test Level control in
  the web app. `"relevant"` clears the saved test list; `"specific"` needs `tests_to_run`.
- Everything is checked before one save, so a refusal (`nothing_to_change`, `conflicting_changes`,
  `invalid_test_level`, `permission_denied`, `out_of_scope`, `identity_collision`,
  `description_from_ticket`, …) changes nothing. `description_from_ticket`: the deployment was created
  from a tracker ticket, so its description is edited in that ticket. `out_of_scope`: the deployment
  scope excludes the names in `excluded`. `identity_collision`: the component is already selected under another spelling (`conflicts`); remove that one first only
  if the user meant to replace it. Component edits need the source ready (`deployment_not_ready`);
  caption, description, test level and links work while it loads. The answer is the
  `get_deployment` card plus `changes`; `changed:false` means nothing differed.
- After saving, mtdt re-reads the added types from the Salesforce org of the source and target, as
  Collect does in the web app (`type_refresh`; absent when neither side is an org). A git
  repository, backup or archive side is not read again: a component committed after the deployment
  last read the repository appears only after Refresh in the web app. `type_refresh.failed` lists
  the side and type it could not start: the selection is saved, so ask the user to refresh those
  types on the deployment in mtdt before `check_deployment`.
- Saving follows the UI's last-save-wins model; there is no concurrent-edit check.
- Read `get_deployment(deployment_id)` to confirm the saved composition. It lists at most 20
  components, deletions and partial selections per call; `component_count`, `deletion_count` and
  `partial_selection_count` are the full counts. While `composition_next_offset` is present, call it
  again with `composition_offset` to read the next 20 before telling the user what the draft holds. Add/remove
  preserve other settings, including saved deletions and overrides. Manual overrides created in
  the UI do not block selection edits, including removing/re-adding their own component. Removing
  a component keeps its override saved; re-adding it reuses that override. Edit override contents,
  partial selections or deletion intent in the MTDT UI for now.
- `scope` on the card (and `{ id, caption }` on `list_deployments` rows) is the metadata scope that
  limits which components the deployment loads: `null` means all metadata, otherwise its caption,
  `built_in` and one rule per type. `available: false` means the scope is no longer readable for
  this team. No tool sets or changes a scope; do that in the MTDT UI.
- An archive source automatically selects its contents. After population finishes, inspect the
  saved selection and proceed to `check_deployment`; there is no need to pass `all_items` at launch.

## 4. Check the deployment (read-only; run it before validating)

`check_deployment` with just `deployment_id` checks the SAVED composition (selected components,
saved deletions and their timing) in one call. Save the selection with `update_deployment` first;
an empty one answers `empty_selection`, and a source still loading answers `deployment_not_ready`.

- `preflight` — the checks a human gets in the Deploy dialog: destructive-change impact, which
  profiles/permission sets grant access to the selection, record-backup recommendations, scheduled
  Apex (cron) jobs on classes you'd overwrite, Business Hours bindings the target would silently
  drop, report/dashboard folder sharing, non-source-deployable types and static-analysis findings.
  Act on `suggested_action` where present.
- `dependencies` — source components your selection depends on that are not saved (e.g. a field's
  global value set). `add_with` is the ready `update_deployment` call that adds them; add them or
  explain to the user why not. Org sources only. `required: true` (with `required_by`) marks a
  component the target org does not have while a selected component references it — the web dialog
  calls it Highly recommended, and the deploy most likely fails without it, so report these first.
  `not_addable` lists such components mtdt cannot add from the source, with `reason`: `package`
  (install or upgrade the package on the target, or remove the reference), `not_in_source` (the
  source lacks it too: remove the reference), `not_retrieved` (Salesforce does not return it from
  an org; `problem` has its message: fix that in the org, or remove the reference) or `other`.
  mtdt does not offer a component Salesforce did not return, or an installed or managed one, in
  `missing` or `add_with`. `required` counts both; `depth: "fast"`
  leaves the marks out because they query the target org.
- `target_conflicts` — components changed, deleted or created on the target since mtdt read them.
  A deploy would overwrite them: treat a conflict as a stop-and-ask.
- `tests` — the Apex tests that cover the selection. `save_with` is the `update_deployment` call
  that saves them as the test level, or pass them to a single validation as `test_option: "specific"`.

Everything is **advisory** — nothing blocks a deploy — but report warnings, missing dependencies
(required ones first) and conflicts to the user BEFORE validating. `summary` counts completed parts
(counters are omitted for failed, timed-out or skipped parts so they never read as `0`). `depth: "fast"` skips
the parts that query the target org; `checks: [...]` runs a subset. Dependencies identical on the
target are left out; `dependencies.pending_total` counts the ones still being compared with the
target, which are not in `missing` or `add_with` yet. Parts that are not finished (the time budget
ran out, or dependencies is still comparing) come back in `pending`: call again with `checks` set
to them, or pass `wait_seconds` (up to 50) to wait inside the call. Lists longer than 20 are cut
(`total` says how many). For a deployment created from an archive the saved selection already holds
every archive component; `all_items: true` checks the whole archive explicitly.

A check sends nothing to Salesforce, so it is not a validation. When the user asked to validate or
check a deploy, run `validate_deployment` and report its outcome.

## 5. Dry-run the validation, then validate

Call `validate_deployment` with `dry_run: true` first, with `deployment_id` and the same optional
execution settings as the actual launch. For example, a validation with specific tests:

```json
{"deployment_id": 42, "dry_run": true, "test_option": "specific", "tests_to_run": "FooService_Test"}
```

- A dry run uses the same parameter preparation as launch. It creates no tasks, saves no
  settings, does not touch view history and calls no Salesforce APIs.
- Read the component counts, deletions, test option, backups and `execution_settings`. Report
  consequential actions to the user before launch: `after_deploy` includes Apex code, git push,
  Flow/AI activation and Flow tests; `scheduled_jobs` lists saved jobs marked for pause/resume.
  Do not assume validation is free of other actions: saved post-deploy Apex and job pauses can
  still execute during validation, and the dry run explicitly warns about them.
- Read `warnings` and `would_refuse`. A dry run does not refresh saved jobs or prove permissions,
  approval, source readiness or Salesforce success. Flow activation and its exclusions are
  controlled only by the saved deployment config in MTDT; the dry run shows that current setting.
  The run tools do not accept `activate_flows_after_deploy`. Change the saved setting when
  necessary, then dry-run again.
- The draft can change between the dry run and launch. Dry-run again after editing the draft or
  changing execution options. There is no config or plan token to send back at launch.

- `validate_deployment` needs only `deployment_id`. It snapshots the full saved config,
  including partial selections, manual overrides, deletions and their timing. Do not pass
  `items`, `all_items`, `selected_items` or a replacement `config` at launch.
- Saved execution settings are used unless explicitly overridden for this run. If no saved test
  level exists, validation defaults to `local`. To make quick-deploy possible, use a level that
  **runs tests** (`"local"`, or `"specific"` + `tests_to_run`, which accepts an array of class names
  or a comma-separated string). Pass `backup: true` for risky
  deploys (pre-deploy snapshot → rollback). These options do not rewrite the saved config.
- `empty_selection` means nothing is saved yet: browse, add components, inspect, then retry.
  `run_in_progress` means a run of this deployment is still queued, running, finishing or
  waiting: follow `run` with `get_deployment_run` instead of starting another one.
  `org_unavailable` means the target or source org (`side`) expired or must be re-authenticated, or
  the target org is not visible to your team (`reason`: `"expired"`, `"reauth_required"` or
  `"not_visible"`): nothing was created. Re-authentication happens in the mtdt web app; an expired
  or non-visible org cannot be used, so use a deployment with another org.
  `deployment_not_ready` means archive selection is still populating: wait until `get_deployment` reports `ready`.
  `source_expired` means the metadata loaded from the backup, archive or repository was cleared after
  7 days: waiting does not help, the user loads it again in the mtdt web app (see section 2).
  Other rejects and recovery steps are covered by the `mtdt-troubleshoot` skill.
- The launch returns `{ run_id, task_id, state, outcome }` right away. Follow it with
  `get_deployment_run(deployment_id)` **while `state` is `queued`, `running` or `finishing`**: pass
  `wait_seconds` (up to 50) and the call answers as soon as the run leaves these states, or with the
  current state when the time runs out (`wait.stopped: "timed_out"`) — then call again the same way.
  Without `wait_seconds` it answers at once: call it every 15–30 s, never faster. `succeeded`, `failed` and
  `cancelled` are final. When `state` is `waiting` (`waiting_for: "approval"` — an approver must
  act in mtdt; `"schedule"` — it starts at `scheduled_at`), **stop polling and tell the user**.
  A succeeded validation carries `quick_deploy_eligible`; when it is `false`,
  `quick_deploy_ineligible_reason` says why.

## 6. Choose the deployment explicitly

- Only on an **explicit user instruction**, after confirming with the user the target, each deletion
  and, for a quick deploy, the selected validation.
  Call the chosen tool with `dry_run: true` first and show its plan.
- **Full deployment of the current saved draft:** `execute_deployment({deployment_id})`.
  It always uses the saved composition, raw overrides, deletions and saved or passed test and backup
  settings. It does not select a validation or switch to quick deploy.
- **Exact package of a selected validation:**
  `execute_quick_deployment({deployment_id, validation_run_id})`. Use the validation's mtdt `run_id`
  from `validate_deployment` / `get_deployment_run`, not `task_id` or the SF job ID. The server checks
  that it belongs to this deployment and resolves its SF ID. It never picks the latest validation;
  without an ID it answers `validation_required`.
  A changed draft or newer validation does not change the chosen package.
- A quick-deploy dry run describes the chosen validation snapshot. It does not promise full-workflow
  post-deploy Apex, Git push, record backup or scheduled-job pauses. Metadata rollback backup is
  attempted from validation artifacts; flow activation reads saved deployment settings at execution,
  and Flow tests and agent publication reuse validation data.
- An ineligible quick deploy answers `validation_not_eligible`; there is **no full-deploy fallback**.
  Revalidate or explicitly choose a full deployment after reviewing it with the user.
- Both tools honor role/approval policy and require `confirm_important_target: true` for an important
  target only after the user confirmed this specific deploy. Without direct permission but with
  approval permission they answer `state: "waiting", waiting_for: "approval"`.
- `scheduled_at` is available on `execute_quick_deployment`; a full deploy returns `scheduling_not_supported`.
- Follow the returned `run_id` with `get_deployment_run` (with `wait_seconds`, or every 15–30 s without it) until terminal, or stop at waiting.

## Deploying a local zip

Use this when the user (or you) already has the package as a zip — an SFDX project
(`force-app/...`, with or without `sfdx-project.json`) or a Metadata API package (`package.xml`
next to the type folders). The zip goes straight to mtdt storage with `curl`; **never** read it
into the conversation or pass its contents through tool calls.

1. Have the zip ready first (build it with `zip -r release.zip force-app` if needed; 50 MB max).
   Upload it even if `list_sources` (`kind: "archives"`) shows an archive with the same name: that
   archive is an earlier upload and may differ from the local files. Reuse an existing archive
   only when the user points to it.
2. `request_archive_upload(team_id, file_name)` returns `path` and a ready `curl` command. Replace
   `<LOCAL_ZIP_PATH>` and run it **right away** — the link lives only `expires_in_seconds`
   (can be as little as 2 minutes). The upload must answer HTTP 200; if the link expired, request
   a new one.
3. `register_archive(team_id, path, caption)` converts SFDX source to Metadata API format and
   creates the archive (it shows up on the Archives page). It returns `archive_id`,
   `component_count` and `types` — counts only.
4. `create_deployment` with `from_archive_id` = `archive_id` and `to_org_id`. Every component of
   the archive is selected automatically; call `get_deployment` with `wait_seconds` until `ready` is `true`. No
   `browse_metadata` or `update_deployment` `add_components` is needed.
5. `check_deployment` with `all_items: true`. When its `tests` lists the archive's own test
   classes, validate with `test_option: "specific"` and those tests: `"local"` also needs a 75%
   average across the whole target org, which the archive cannot fix.
6. `validate_deployment` by `deployment_id` as in section 5 above (dry run first; no `items` or
   `all_items` at launch). Validation may count a few more components than `register_archive`
   did: an object whose fields are shipped is sent as its own component too.
7. Follow the run with `get_deployment_run`, then choose the deployment explicitly as in section 6.

**No shell?** There is no way to upload the zip through the MCP connection itself. Ask the user to
upload it on the Archives page of the mtdt web app (then find it with `list_sources`
`kind: "archives"` and continue from step 4), or to push the project to a connected git repo and
deploy from the repo.

## Advanced / low-level

- A direct full deploy is `execute_deployment` (dry-run it first). It uses the same full saved config as validation.
  Execution options such as test level, approval requests and record backups remain optional.
  Flow activation is taken from the saved deployment config. For shared or production targets,
  validate first.
- Configure partial selections, overrides and deletions in the UI for now. MCP can inspect and
  run that saved composition; it cannot author those settings yet. Confirm intended target
  deletions with the user before launching a draft that contains them.
- Every long operation has its own status: runs → `get_deployment_run`, retrievals →
  `browse_metadata` / `get_deployment`, exports → `export_metadata`, usage searches → `find_usages`,
  backups → `list_sources`, comparisons → `compare_orgs`. There is no generic task poller.
  `get_deployment_run`, `get_deployment`, `check_deployment`, `browse_metadata`, `export_metadata`
  and `find_usages` take `wait_seconds` (up to 50) and wait inside the call.

## Adjacent intents on the same connection

- **"What differs between these two orgs?"** — `compare_orgs` with `from_org_id` (or
  `from_backup_id`) and `to_org_id`, or `deployment_id` for the two sides of an existing deployment.
  No draft deployment is needed. It reuses the latest comparison of that pair (and says how old it
  is) unless `start_new: true`. While `state` is `running` (a full comparison takes 7–11 minutes),
  wait and call it again with the same arguments; when `done` it gives counts per metadata type
  (only in source / only in target / different / same), and `types: [...]` lists the component
  names of those types. `expired` means the results are gone (they are kept for 7 days), not that
  there are no differences: call it with `start_new: true` to compare again. A git repo cannot be
  compared.
- **"Get me the source of these components"** — to read components or develop against them locally
  without a direct connection to the org, `export_metadata` with `org_id` (or `deployment_id` for
  that deployment's source: an org, a metadata backup or a git repo) and `components` as
  `[{ type, name }]`, exact names from `browse_metadata`, up to 2000 per call. The parts of an
  object are types of their own: `objects` gives only the object's settings, so ask for its
  `fields`, `recordTypes`, `validationRules`, `listViews` and so on by name too. While `status` is
  `"running"`, call it again with the same arguments and `wait_seconds` (up to 50), without
  `start_new`. `done` gives a `curl` command for an SFDX project zip: run it in the shell. The link
  works for about 10 minutes; the same call returns a fresh one. Read `skipped` before saying the
  zip is complete: it names every component left out, with the reason. An export built in the last
  10 minutes is reused; pass `start_new: true` after the org changed. The files hold the source as
  is, without the overrides and partial selections saved in a deployment. To deploy the edited
  files, follow [Deploying a local zip](#deploying-a-local-zip).
- **"What uses these components?"** — before changing or deleting components, `find_usages` with
  the `deployment_id` and up to 20 `components` as `{ type, name }` (exact names, as
  `browse_metadata` lists them) finds their direct users, one level, in the deployment's source
  org; a repo, backup or archive source answers `unsupported_source`. The call first loads the
  metadata types the search reads (`status: "retrieving"`), then searches (`"running"`): call it
  again with the same arguments and `wait_seconds` (up to 50) until `done` or `failed`. A repeated
  call reuses an earlier search for the same components (`reused`, `age_minutes`); `start_new: true`
  starts a new one (`"started"`), then call again without `start_new`. `done` gives `used_by`
  (`{ type, name, uses, found_by }`), `used_by_total` and `used_by_by_type`; `not_found` lists
  requested names mtdt did not find in the org (components of installed managed packages are not
  read, so they land here too). `failed`: call again with `start_new: true`.
- **"Back up the org's metadata"** — `run_metadata_backup(org_id)` returns the new `backup_id`;
  follow it with `list_sources(kind: "backups", org_id, include_unusable: true)` every minute or
  two until it shows `usable_as_source: true`. A finished backup also becomes a valid deploy
  *source* (`from_backup_id`) for restores.
- **Record (data) backup before a risky deploy** — when `check_deployment` recommends it
  (`record_backups/recommended` verdict), pass the objects as `objects_to_backup` on
  `execute_deployment`; mtdt snapshots the records before deploying. Every object must exist on
  the target org: otherwise the call answers `unknown_objects_to_backup` with `unknown_objects`
  and creates nothing, so fix the names and call again. `get_deployment_run` reports the backup
  progress in `record_backup`.
- **"Back up the records of these objects"** (outside a deployment) — `run_record_backup(org_id,
  objects)` runs every record backup the org already has for each object (CSV and smart); an object
  without one gets a new manual CSV backup that never runs on a schedule. At most 10 backups per
  call, running ones included and CSV and smart counted separately: `too_many_backups` starts
  nothing, so retry with fewer objects. An object whose backup is already running is not started
  again (`already_running: true`). Follow the returned `run_ids` with
  `get_record_backup(org_id, run_ids, wait_seconds)` (up to 50) while `status` is `"running"`;
  `"done"` and `"failed"` are final, and a run that stays running for hours may be stuck — tell
  the user to check it under Record Backups in mtdt.
- **"What was deployed to this org?"** — `get_org_deploy_log(org_id)` lists the deploys and
  validations of the last 30 days (up to a year with `from` / `to`), made from mtdt or outside it,
  newest first, 20 per page (`next_offset` for more). Each row says when, who, the outcome and the
  components (the first 20, `components_total` for all); a run from mtdt also has `deployment_id`
  and `run_id` for `get_deployment` / `get_deployment_run`. `view: "components"` counts per metadata
  type how often each component was deployed (`component_type`, `component_name` to look one up,
  `group: "month"` for a breakdown by month), but only for deploys run from mtdt: look up a
  component deployed outside mtdt in the runs view.
- **"Who changed Setup in this org, and was it a deploy?"** — `get_org_setup_changes(org_id)` reads
  the Setup Audit Trail that mtdt org monitoring collected: the last 7 days by default (at most
  92), newest first, each change with `deploy` (null when no deploy ran at that time).
  `made_by: "manual"` keeps the changes made by hand outside any deploy; `sections`, `actor_id` and
  `include_automation: false` narrow further. Pass `next_cursor` with the same arguments for more:
  a filtered page can be empty while `next_cursor` is set. The first page has `overview` with the
  busiest Setup sections and people. Read `collection` and `hint` before saying nothing changed:
  the trail is collected only after it is turned on in the org's Monitoring page in mtdt, and only
  from `coverage.enabled_at` on.

## Guardrails

- **Production / `is_important` targets:** always validate first; never `test_option:
  "NoTestRun"` (Salesforce rejects it on prod anyway); if mtdt forces `request_approval`, tell
  the user an approver must act — do not try to bypass.
- **Important targets need the user's yes for each deploy:** `execute_deployment` or `execute_quick_deployment` to an org marked
  important in mtdt answers `confirmation_required` (its dry run shows `confirmation_required: true`)
  and creates nothing. Ask the user to confirm deploying to that org, then call again with
  `confirm_important_target: true` — only after they said yes, never on your own. The same holds
  for a request for approval; validations are not asked.
- **Coverage:** Salesforce requires ≥75% coverage on the components you deploy. A class with no
  covering test will fail validation with a `codeCoverageWarning` even if it compiles. Save the
  class **together with its test class** using `update_deployment` (`add_components`), then validate and run
  that test (`test_option: "specific"`). A validation that ends failed with every component
  deployed and no failed tests failed on coverage: read `code_coverage_warnings` in
  `get_deployment_run`. With `test_option: "local"` Salesforce also requires a 75% average across
  the whole target org, which the package cannot fix; validate again with `"specific"` and the
  package's test classes.
- **Rollback safety:** for risky deploys pass `backup: true` on `execute_deployment` — it
  snapshots the target pre-deploy so the run can be rolled back from the mtdt UI. Quick deploy attempts a metadata rollback backup from the persisted validation artifacts.
