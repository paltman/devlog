# The rule

This block goes in the agent's always-on instructions (Claude Code: `~/.claude/CLAUDE.md` for every project, or a project's `CLAUDE.md` for just one). It is what makes the log a byproduct of work instead of a chore: the agent runs the action itself, unprompted, at the moments the rule names.

Replace `{{LOG_PARENT_ID}}` and `{{ACTION_NAME}}` (the slash command or skill name, e.g. `/devlog`).

---

## Engineering Dev Log

- **Location**: Daily pages titled `YYYY-MM-DD` under the log's parent page (ID `{{LOG_PARENT_ID}}`) — use the Notion tools (`notion-fetch`, `notion-create-pages`, `notion-update-page`), or invoke `{{ACTION_NAME}}` which has full instructions
- **Format**: One page per day, appended to throughout the day. Do NOT add a top-level `# date` heading (the page title is the date). Start directly with `## Section` headings.
- **When**: **Always immediately after creating a PR** (this is mandatory, do not wait to be asked). Also after other significant work and at the end of every session.
- **Style**: When appending to an existing day's log, look back at earlier entries and take opportunities to rephrase, build on, and summarize rather than just appending blindly
- **Content**: What was built/fixed/investigated, architectural decisions, trade-offs, diagrams, PRs opened, bugs found

---

## Why each line is there

- **"Always immediately after creating a PR … mandatory"** — the load-bearing line. Soft phrasing ("consider updating the log") gets skipped under time pressure; this does not. In practice the agent opens the PR, then runs the action in the same turn.
- **"do not wait to be asked"** — the harness's autonomy defaults tend toward "offer, then wait". This overrides that for this one step.
- **Duplicating the format rules here** as well as in the action is deliberate: the agent sometimes writes the log directly with the Notion tools instead of invoking the action, and it should get the shape right either way.
- **Memory helps.** If your harness has persistent memory, one line there ("always update the dev log when creating a commit or PR — don't wait to be asked") reinforces the rule across sessions.
