---
name: serena-work-context
description: Load and maintain Serena workspace, project, and task context around non-trivial planning, research, implementation, debugging, migration, and pull-request work. Use before substantive work when a connected Serena workspace may contain the intent, decisions, dependencies, or status for the request; identify the relevant project and task without guessing, brief the agent from linked context, and record meaningful outcomes afterward.
---

# Serena Work Context

Build an execution briefing from Serena before substantive work, then keep the
same record current with additive, visible writeback. Serena is the source of
intent and organizational context; the live repository and connected systems
remain the source of implementation reality.

## Boundary

Apply this workflow before editing files, mutating external systems, or making
implementation decisions for non-trivial work. Read-only local discovery is
allowed when it helps identify the correct Serena record.

Do not force the workflow onto trivial, self-contained questions. Do not create
a Serena task merely to satisfy this workflow. Context-receipt enforcement is
outside this version.

## 1. Establish the workspace

1. Call `get_current_user` to verify the connection and inspect
   `workspace.accessible_workspaces`.
2. Treat the response as private routing metadata. Do not repeat or persist raw
   user, session, OAuth client, scope, workspace, or organization identifiers,
   and do not narrate the full workspace inventory unless the user explicitly
   asks. Mention only the human-readable workspace relevant to the work.
3. Treat `workspace.current_workspace_id` as a human UI navigation preference,
   not agent authority. Never change it to perform an operation.
4. Infer the intended workspace from explicit user direction or authoritative
   task/project context. The current workspace is contextual evidence only; if
   it is the only signal and multiple workspaces remain plausible, present the
   accessible candidates and ask rather than guessing.
5. Pass `workspace_id` on every workspace-only list/create call. When a tool
   accepts `project_id`, `task_id`, or `parent_task_id`, that resource may derive
   scope; if you also pass `workspace_id`, they must match. Hosted OAuth calls
   with neither explicit nor resource-derived scope fail closed.
6. If the intended workspace differs from the current UI workspace, continue
   with its explicit id. Do not ask the user to switch their UI workspace.
7. If Serena is unavailable or unauthenticated, continue only when the request
   is sufficiently self-contained and state briefly that Serena context was not
   loaded.

## 2. Resolve the work

Prefer deterministic bindings in this order:

1. **Task UUID:** call `get_task` directly.
2. **Display reference:** call `resolve_task` with the reference, such as
   `PRSN-486`, passing the intended accessible workspace id as `workspace_id`;
   then call `get_task` with the returned UUID.
3. **External URL:** call `list_tasks` with the exact `external_url` and the
   intended `workspace_id`, such as a pull-request URL.
4. **Prose task description:** call `search` with `type: "task"`. Inspect a
   small relevant result set. If multiple records remain plausible, present the
   candidates and ask; never silently choose one.
5. **Project-only work:** call `list_projects` with `workspace_id` and the
   explicit project name. Match by returned ID or unambiguous name; ask when
   multiple projects remain plausible.

Use task data as the authoritative project binding. A resolved task's
`project_id` and `lists` projection identify its project. Treat
`project_id: null` as a valid unprojected task, not an error. Do not independently
infer a different project from directory names or keywords.

If no task or project can be identified and the request is otherwise clear,
proceed without a binding and say so in the briefing. Do not invent one.

## 3. Load relevant context

For a bound task, call `get_task` with all applicable linked sections:

```json
{
  "include": [
    "subtasks",
    "notes",
    "linked_tasks",
    "external_links",
    "comments"
  ]
}
```

Then expand selectively:

- Read task-linked notes with `get_note`. Request `format: "outline"` first;
  fetch only relevant sections when the note is large. Fetch the full note when
  it is small or has no useful headings.
- For project-level context, use `list_notes` with the authoritative
  `project_id` and relevant search terms. Do not load every project note.
- Follow linked tasks when they can change scope, sequencing, authorization, or
  acceptance criteria.
- Read comments for recent decisions and blockers. Remember that a truncated
  oldest-first comment result may omit recent comments; report this limitation
  instead of treating it as complete.
- Follow external links with the appropriate connected tool when they are
  material to the request.
- Load goals only when the user or resolved Serena context names one (including
  references such as `[G1]`), or Serena exposes a relevant direct link. Do not
  fan out across every goal to manufacture context.

Stop when the context answers what the work is, why it matters, what constrains
it, and what completion means. More context is not automatically better.

## 4. Brief before acting

Give a concise briefing with:

- workspace;
- project name and objective, or `No project`;
- task display ID, title, and status, or `No task`;
- desired outcome and acceptance criteria;
- prior decisions and relevant knowledge;
- dependencies, blockers, and linked work;
- material external resources;
- conflicts or freshness concerns between Serena and live implementation state.

Do not turn the briefing into a dump of tool results. Cite human-readable task
display IDs and project names rather than raw UUIDs.

## 5. Execute against both sources of truth

Use Serena for intent, decisions, and organizational state. Verify code,
branches, pull requests, deployments, and other operational facts from their
live systems before acting. Surface conflicts and use the user's direction or
the live implementation state to resolve them; never silently overwrite one
source with the other.

## 6. Write back meaningful outcomes

Write back only for substantive work with a bound task. Skip writeback for
read-only questions, abandoned attempts, or sessions that discovered no durable
new information.

Record concise decisions, blockers, validation results, pull-request URLs, and
user-visible outcomes in a task-linked activity note or task comment. Reuse the
same activity note during a session and append to it rather than creating
duplicates.

Use the existing task detail to find a prior activity note and external links.
Append with `append_to_note`, or create one task-linked note with `create_note`
when none exists. Use `create_comment` only when a milestone belongs in the task
conversation. Add a new pull-request or delivery URL with `link_task` using
`target_type: "external"` only after checking the included external links.

Do not change status merely because context was loaded. When the user requests
a transition, or a clear development lifecycle event and applicable Serena
configuration authorize it, call `update_task` for a non-terminal status or
`complete_task` for `done`. Use the task UUID in the `id` field and preserve the
wire statuses `to_do`, `in_progress`, `in_review`, and `done`.

Apply these trust rules:

1. Never overwrite a non-empty task description.
2. Never write to an ambiguously resolved task or project.
3. Read the current task before changing status; skip idempotent status writes.
4. Link an external URL only after checking that it is not already linked.
5. Do not delete Serena resources unless the user explicitly asks.
6. Report every Serena write, including status changes, notes, comments, and
   links.
7. If writeback fails, preserve the user's completed work and report the Serena
   sync failure separately.
