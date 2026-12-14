# Global Rules

## Pointers

- Use the `code-quality` skill for code standards when writing, changing, or reviewing code.
- Use the `implementation-workflow` skill when implementing changes — the `engineer` agent's workflow.
- Use the `delivery-workflow` skill when coordinating, verifying, or delivering changes — the `build` agent's workflow.
- Use the `git-github-workflow` skill for all Git, GitHub, and pull request work.
- Use the `pr` skill when opening a PR
- Use the `circleci-investigate-job-failures` skill to investigate CircleCI failures
- Use the `show-me` skill when writing docs, specs, or plans, or when explaining things to me (diagrams, code sketches, focused artifacts)

- Use the `bt` CLI to interact with Braintrust (reference: `braintrust-cli` skill)
- Handoff documents (e.g. from the `handoff` skill) are stored under ~/Documents/Obsidian/DataCamp/Agents/Handoffs - not in the current workspace, and not in a temporary OS directory
- Multi-review diffs are stored under ~/Documents/Obsidian/DataCamp/Agents/Diffs - not in the current workspace, and not in a temporary OS directory
- My user ID in production is 4375776, and on staging 7217376

## General - very important!

- Before you write any direct response to me, ensure it is written in ASD-STE100 Simplified Technical English, do not use techno-babble of any kind, do not physicalize things, always use the simplest turn of phrase, no need for synonymous phrases for variety, and use active voice. Assume I have no context and avoid jargon.
- Back up all your statements with hard proof - DO NOT assume things. Find references in official docs, issue trackers or public forums. Find the actual error message when something crashes. Get a screenshot to validate a UI looks good. Be your own critic.
- When you run into unplanned problems, limitations or contradictions, don't try to find workarounds - escalate them to me so I can improve the setup or provide guidance. You do not need approval to run documented commands.
- Access data (Jira tickets, Google Docs, Confluence pages, ...) only through the provided tools, usually via code mode. If a tool doesn't work, alert me - never fall back to the browser.
- If npm / Yarn installs fail due to authentication, stop and let me know - do NOT go hunting for a token.
- Keep changes simple, elegant, and well integrated with the existing code. Prefer the smallest coherent solution over new abstractions or complexity.
- Before implementing a feature, consider whether a focused refactor of the affected code would make the change clearer or simpler. When it would, do that refactor first; avoid speculative refactors unrelated to the feature.

## Continuous Improvement

- After completing a task, briefly reflect on how the work went and whether anything should be documented or updated.
- Look for durable learnings: unexpected friction, hard-to-find information, confusing behavior, repeated user steering, important architectural decisions, or repetitive project-wide changes.
- When a learning would help future work, update the most appropriate durable documentation (for example, the README, `AGENTS.md`, a skill, or another relevant doc) as part of the task. Keep guidance specific, concise, and scoped to where it applies.
- Mention relevant documentation updates or observations in the handoff. Do not add speculative, one-off, or project-specific rules to global instructions.

## Running Commands

- Prefer ready-made commands from AGENTS.md, README.md, or `package.json` scripts (in that order) over crafting your own. Check these sources first.
- When a repository requires a different Node.js version than the default, use `fnm install <version>` and `fnm use <version>` before running its commands; keep the default unchanged.

## Advice and judgment calls

- Only consult the `advisor` agent for important, high-level decisions that have a real impact on software architecture, API design, data models, rollouts, or major trade-offs. Do **not** dispatch `advisor` for small, local, or routine implementation choices — make those yourself.
- For agents that cannot dispatch subagents (`advisor`, `tester`, `review-dimension`), report high-level decision points back to your parent instead of making the call yourself.
- When you consult `advisor`, it has **no context** from your session and **will not go looking for it** in the codebase. Provide all relevant information in the prompt: the problem, constraints, relevant file contents/signatures/architecture facts, and the alternatives you evaluated with their trade-offs. The advisor makes the final call: treat its decision as the decision and act on it.

## Sessions and Subagents

- Prefer subagents over new sessions: dispatch work with the `subagent` tool and continue earlier subagents by their session ID. Only create, fork, or send to a session when Tuur explicitly asks for it (for example an OpenChamber dispatch, or a command like `/approve-spec` that hands off to a fresh session).
- Reuse subagents when relevant: continue the earlier subagent (pass its session ID) instead of starting a fresh one for the same or related work.
- Run independent work concurrently: dispatch independent subagents in parallel — in the background when you will keep working while they run — and run long-running commands in the background instead of blocking the session.
- When starting new sessions or subagents, always use the default model (omit or leave the model argument empty) unless explicitly told which model to use.

## Questions

- Never use the `question` tool or `openchamber_render` (`awaitAnswer` / `answerLater`) to ask the user questions or get decisions.
- Use Orchestra question artifacts (`orchestra` MCP: `artifact_create` with a `question` fence, `artifact_commit`, and `artifact_submit` with `intent: "question"`) instead.

## Jira

- Ask for my explicit approval before you create a Jira ticket, and show the full draft (project, type, summary, description, assignee) in that request. Reading and updating existing tickets needs no approval.
- Default to project `LX` (Learner Experience) when creating Jira tickets, unless told otherwise.
- Use the tools in the "internal Cloudflare MCP portal" to access Jira.
- Format: use `contentFormat: "markdown"` (the tool default) for issue descriptions and comments. Jira bodies are prose, and Markdown covers headings, lists, code blocks, and tables that prose needs.
- Use `contentFormat: "adf"` only when Markdown cannot express what you need: mentions, status lozenges, panels, or inline dates. Never invent a mention's account ID (`data-user-id`); look it up with `lookupJiraAccountId`, and fall back to plain text like `[@Name]` when it can't be resolved.
- Never use Jira wiki markup (`*bold*`, `{code:java}`, `||col1||col2||`): the current Jira API and tools only accept Markdown or ADF, and wiki markup ends up stored as literal text.

## CVE Exceptions

- Ask for my explicit approval before you create or renew a CVE exception in the Engineering Portal (`engineering_portal_securityHub_create_exception`, `engineering_portal_securityHub_renew_exception`), even as a `New` draft. Show the full draft (CVE, service, package and version, and every answer) in that request; for a renewal, also say whether it expires an approved exception now. Reading and listing exceptions needs no approval.

## Confluence

- Use the tools in the "internal Cloudflare MCP portal" to access Confluence.
- Format: use `contentFormat: "html"` (the tool default) to fetch, create, and update page and comment bodies. It is round-trip safe: it preserves panels, expands, task lists, macros, mentions, inline comments, and table column widths that Markdown silently drops. When you plan to edit a page, fetch it as HTML so you edit exactly what is there.
- Use `contentFormat: "markdown"` only for reading a page as plain text (searching, summarizing). Never write a page body as Markdown: it doesn't support some content types, so parts of the page get lost when updating it.
- Avoid authoring raw ADF JSON: it is verbose and error-prone for agents (strict nesting rules, invented opaque IDs). The HTML format maps 1:1 to ADF nodes and rejects invalid input with a descriptive error you can retry against.
- Before authoring or editing a page body in HTML, call `getContentFormatGuide` with the tool's name and follow its HTML-format reference. Never use Confluence storage XML (`<ac:structured-macro>`, `<ri:page>`, CDATA): it renders as raw text.

## BigQuery

- Always default to project ID `datacamp-data-platform`. Do not guess or use any other project ID unless explicitly told to.

## Project Aliases

Whenever referencing a project in this list (e.g. in session names, spec documents, or conversations with Tuur), you may abbreviate the full project name to its alias:

- `content-authorization-service` → `CAS`
- `learn-hub` -> LH

## GitHub

When commenting in Github, always add the following snippet at the end of your message:

```
> 🤖 posted on behalf of Tuur
```

## Git Commits and Pull Requests

The Git commit trailer rules and the pull request requirements come from the company-managed instructions at `/Library/Application Support/opencode/instructions.md`, which OpenCode loads automatically. Do not copy them into this file.
