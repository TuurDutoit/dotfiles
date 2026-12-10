---
name: "pr"
description: "Create a draft PR, babysit CI until green, let Tuur review, then mark ready for review and post in Slack; merging a PR also triggers deploy monitoring and staging/prod QA via monitor-deploy."
---

# PR

This skill creates a draft pull request, runs **`/dc-babysit-pr`** to monitor and
fix CI until all checks pass, and asks Tuur to review before marking the PR
ready for review and posting it in Slack.

Every PR body this skill creates — in both modes — follows the **Pull Request
Descriptions** rules in **`/git-github-workflow`**; they override
**`/dc-create-pr`'s** drafting defaults.

## Modes

The default mode opens a **draft** PR so CI can pass and Tuur can review it
first. Treat a standalone `draft` argument (for example, `/pr draft`) as an
alias for this default. Only use the ready-for-review mode when the user
explicitly passes `ready` (for example, `/pr ready`) or explicitly asks to skip
their pre-review and post to Slack immediately. Do not pass the mode word to
ticket-ID resolution.

### Default: draft for Tuur's review

1. Run **`/dc-create-pr`** with the draft override, passing through any
   remaining `$ARGUMENTS`, with these explicit overrides to that skill's
   defaults:
   - Create a **draft** PR.
   - Do not ask the user to confirm the title, body, or draft state.
   - Do **not** move Jira tickets to **In Review** and do **not** post a Slack
     review request yet.
2. Run **`/dc-babysit-pr`** once the PR exists and wait until all CI checks pass
   (fixing any failures).
3. Evaluate PR comments (see **PR comments** below).
4. Share the draft PR URL and CI status with Tuur and ask him to review. Stop
   here — do not mark the PR ready for review or post in Slack until Tuur has
   reviewed and tells you it is ready.

### Explicit ready: `/pr ready`

Only when Tuur explicitly asks to open the PR ready for review and post to Slack
immediately:

1. Run **`/dc-create-pr`**, passing through any remaining `$ARGUMENTS`, with
   these explicit overrides to that skill's defaults:
   - Create a non-draft PR, ready for review.
   - Do not ask the user to confirm the title, body, Jira transition, or Slack
     notification.
   - Move every linked Jira ticket to **In Review** after the PR is created.
   - Post the review request to Slack after the PR is created. Use the
     repository's configured PR-review channel; otherwise use
     **`/dc-team-lx-ask-for-pr-review`** to post in `#lx-tickets`.
2. Run **`/dc-babysit-pr`** once the PR exists.

## PR comments

After opening a PR, evaluate if anything in the diff is worth calling out with a GitHub comment.
Only comment about things where it may not be obvious _why_ it show up in the diff;
comments about the code itself should be in the code already.

Good use cases of PR comments:

- pointing out that a auto-generated schema was updated due to API changes in another service.
- explaining why a package was added (why it's needed in the project, and why this package was chosen over alternatives).

## Promoting a Draft PR

When the user says that a draft PR is ready (for example, “the PR is ready” or
“mark it ready to review”), do this without asking for confirmation:

1. Mark the existing PR ready for review with `gh pr ready`.
2. Move every linked Jira ticket to **In Review**.
3. Post the review request to Slack, using the repository's configured channel
   or **`/dc-team-lx-ask-for-pr-review`** as the fallback.

If the PR is already ready for review, do not repeat the GitHub state change;
still complete any requested or missing Jira/Slack handoff actions.

## Merging a PR

When the user asks you to merge a PR, merge it, then run **`/monitor-deploy`**
for that PR: watch the deploy through to production and QA the change on
staging and production before reporting back.

## Handoff Rules

- Jira-transition and Slack-notification failures must not block returning the
  PR URL or completing the ready-for-review transition; warn the user instead.
- Use the Jira ticket IDs already resolved from the PR title, branch, or
  conversation. Ask only if no ticket can be identified.
