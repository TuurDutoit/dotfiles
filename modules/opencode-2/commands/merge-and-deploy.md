---
description: "Hand an approved PR to a fresh build session: it merges the PR, monitors the deploy, and runs the spec's QA plan on staging and prod."
---

You are handing off an approved PR for merge, deploy monitoring, and QA.
Follow these steps in order.

## 1. Resolve the PR

Resolve the PR in this order:

1. The PR URL or number Tuur passed as `$ARGUMENTS`.
2. `gh pr view` in this checkout — the PR open for the current branch
   (this session's PR when invoked from the build session that delivered
   it).

If no PR resolves, ask Tuur.

## 2. Verify the PR is ready

`gh pr view <pr> --json state,reviewDecision,mergeable,mergeStateStatus,headRefName`:

- `state` is `OPEN`. (Already `MERGED`? Note it and continue — the build
  session then skips straight to deploy monitoring.)
- `reviewDecision` is `APPROVED`. This command is only invoked once the
  PR is approved; if not, stop and tell Tuur.
- `mergeable` is `MERGEABLE`. If `mergeStateStatus` is `BLOCKED` (usually
  pending or failing required checks), stop and tell Tuur — CI fixes
  belong to the implementation session.

Hold the head branch name for the handoff prompt.

## 3. Resolve the spec

Resolve the path to the change's `spec.md` in this order:

1. The path Tuur passed as `$ARGUMENTS`.
2. The `spec.md` this session implemented or reviewed.
3. The most recently created `spec.md` in the repo, following the
   artifact-location conventions of the `spec` skill.

If it stays ambiguous, ask Tuur. A missing spec is not fatal: pass no
spec path, and the build session will ask for a QA plan — the
`monitor-deploy` skill forbids writing one on the fly. Tuur answers that
request when the session is his; a lead relays it for its child, as step 6
describes.

## 4. Resolve this session's ID and role

The ID of this session is in the `$OPENCODE_SESSION_ID` shell variable: run
`echo $OPENCODE_SESSION_ID` and keep the value. If it is empty, stop and
tell Tuur.

Then call the openchamber tool (`session.list` with `leads: true`): it
returns every lead session, across projects, each marked `lead: true`. If
this session's ID is in that list, this session is a lead. Otherwise it is
not.

## 5. Create the build session

Create a **new** `build` session with the `openchamber` tool
(`session.create`), passing `agent: "build"`, in the checkout directory of
the repo the PR belongs to — this session's directory when invoked from
the engineer session. Leave the model unset. When this session is a lead,
pass `ownWork: true` and leave `returnResult` at its default — the tool then
returns every turn's answer to you — so the deploy session is a child of
this one and you own the work. (No other command passes `ownWork`; they
create Tuur's sessions.) Otherwise pass no `ownWork`: the session is
Tuur's. Title the session `<project_slug> - deploy - <short task name>`,
resolving `<project_slug>` from the git remote as the `spec` skill does.
Replace `<original session ID>` with the value from step 4. Use exactly
this prompt:

> Merge PR `<PR URL>` (branch `<head branch>`) — it is approved and
> mergeable. If it is already merged, skip the merge. After the merge,
> load the `monitor-deploy` skill and follow it end to end: the CircleCI
> workflow, the version tag, the Concourse pipeline, staging QA, prod QA,
> and the Jira ticket lifecycle. The QA plan for staging and prod lives
> in the spec doc at `<absolute path to spec.md>` — pass it to the
> `tester` subagent verbatim, exactly as the skill requires.
>
> The implementation was done in session `<original session ID>`. If you
> need context, a decision, or code knowledge from it, use the openchamber
> tool: `session.send` to that session ID, then `session.messages` with
> `wait` and `lastAssistant` to read the reply.

When this session is a lead, the deploy session cannot ask Tuur itself:
replace the prompt's last paragraph with this one:

> You are a child session of a lead, and you cannot ask Tuur yourself. When
> the `monitor-deploy` skill or `/close-ticket` tells you to ask the user —
> for a QA plan, credentials, the ticket key, a go-ahead, or the final
> approval — end your turn with that question, after the report the skill
> requires. The answer comes back to you as a new message. If you need
> context or a decision about the implementation, ask me the same way.

The merge, deploy monitoring, and QA happen only in that new `build`
session — never in this session, and never through a subagent or Task
dispatch. (The build session itself dispatches the `tester` subagent for
QA, as the skill directs.)

## 6. Report

Tell Tuur: the PR's verified state, and the build session's title.

If the session is Tuur's, it runs on its own — he follows it in OpenChamber;
do not monitor it from here.

If it is your child, keep the session ID that `session.create` returns and
do not poll it: every answer it ends a turn with comes back to you as a
message. Pass on its failures and its final report, and relay the questions
Tuur must answer himself — the QA plan, credentials, the ticket key,
proceed or investigate after a staging failure, the go-ahead on a manual
promote (with the alert about other people's commits riding along), whether
this PR completes the ticket, and the `/close-ticket` approval. Ask him in
this session with the child's whole message, then send his answer back with
`session.send`. Answer questions about context or code yourself, and do not
pass on progress turns such as "still waiting on Concourse".
