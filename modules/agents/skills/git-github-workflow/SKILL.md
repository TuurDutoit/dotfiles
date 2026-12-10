---
name: "git-github-workflow"
description: "Use when working with Git, GitHub, commits, branches, pull requests, review comments, or CI checks. Follow the required repository workflow and pull request description standards."
---

## Git & GitHub

- Use `gh` CLI for all GitHub operations (PRs, issues, checks, etc.).
- In Codex's non-interactive shell, `rtk` may only be available through the login-shell configuration. Invoke repository commands as `zsh -lic 'rtk ...'` rather than bypassing the wrapper.
- Write short commit messages using conventional commits (`feat:`, `fix:`, `chore:`, etc.).
- Never commit or push directly to `main` or `master` — always use feature branches (unless the user says differently, or the project has different rules)
- Default branch is `master` in most repos. Do not assume `main`.
- Always commit your work as you go — do not wait until the end. For larger changes, commit each logical step/phase separately. When following a plan, each step gets its own commit.
- Ensure all checks (linting, types, tests, etc.) pass before committing.
- Never commit `.env*` files (except `.env.sample`).
- Never commit secrets (API keys, tokens, passwords) anywhere — code, docs, tests, or examples.
- Never log secrets (env vars, auth headers, tokens, sensitive payloads).
- When posting PR review comments, always submit them as a review with inline comments (not individual comments), unless told otherwise. If category and severity are known, prefix each comment with e.g. **[Code Quality • Medium]**.
- After pushing to a branch with an open PR (or after creating one), keep an eye on CI checks until they finish. Prefer the `dc-babysit-pr` skill (or `pr` when creating a PR) over fire-and-forget pushes — surface failures and offer to fix them.
- Never post a newly created PR to Slack immediately: open it as a draft PR, make sure CI passes, ask Tuur to review it first, and only mark it ready for review and post in Slack once he confirms it is ready.
- When pushing changes to a branch that has an open PR, update the PR title and description to reflect the latest state of the changes. If there are existing review comments that have been addressed, reply to them noting they've been resolved.
- Never use `gh pr checks <num> --watch` — it blocks the session until CI completes. Watch checks in the background instead (e.g. via `Monitor`, or `gh pr checks` polling without `--watch`).

### Non-interactive rebases

- In terminals without a usable editor, run rebases with `GIT_EDITOR=true` to accept Git's existing commit messages: `GIT_EDITOR=true git rebase <upstream>`.
- When continuing after conflict resolution in such a terminal, use `GIT_EDITOR=true git rebase --continue`.
- For interactive rebases, prevent the todo-list editor from opening as well: `GIT_SEQUENCE_EDITOR=: GIT_EDITOR=true git rebase -i <upstream>`.

## Pull Request Descriptions

The description is written for reviewers, who see only the diff and the linked
ticket. Include only what they need to review and QA the change, and only
information derivable from the code or the linked Jira ticket — never from the
spec, the plan, or the working conversation: decisions made during
implementation ("D7 updated during implementation (Tuur's request)"), approach
changes agreed along the way, or references to documents reviewers cannot
open. If a decision changed the code, the diff already shows the result.

Stay within the repo's PR template if there is one. Otherwise, use this concise, reviewer-focused structure. It should help reviewers understand the intent, evaluate the implementation, and verify the result; avoid file-by-file changelogs and minor details.

```md
## Summary
What changed and why. In one or two sentences, describe the user experience change or problem being solved; avoid implementation details.

## Context
Relevant background from the linked ticket, or the problem being solved.

## Changes
Briefly describe the main implementation changes in one to three sentences or bullets. Give a high-level overview of the approach and any meaningful tradeoffs; do not list files or minor details.

Call out external-service impact here, including API changes, database schema changes, new environment variables, or dependencies. State when there is no such impact.

## QA plan
Skip type checks, linting, and unit tests — CI already runs and gates them. Give reviewers a short QA plan instead: one titled line per case, in the form `As <user>, <action> -> <expected result>`, covering positive, negative, and regression cases. For example:

- As a B2C user, open the learn-hub home page -> credits balance is shown in the header

## Screenshots or recordings
Required whenever the diff changes anything visible (UI, styling, layout, emails): attach a screenshot, or a screen recording for interactions or animations.

## Risks and rollout
Mention migrations, feature flags, backward compatibility, monitoring, or rollback considerations.

## Checklist:
- [ ] Documentation updated, if needed
- [ ] Analytics or monitoring added, if needed
- [ ] Breaking changes called out
- [ ] Reviewers have the necessary context
```
