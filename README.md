# devlog

An engineering dev log that your coding agent writes for you — one page per day, appended to at the moments that matter, most importantly **right after it opens a pull request**.

## Why

The agent that just opened a PR knows everything worth logging: what was tried, what was rejected and why, which trade-off was picked, what got deferred. Ask for a summary at the end of the day and most of that is gone. So the log write is not a task you remember to do; it is a mandatory step in the PR workflow, and the agent does it while the context is still hot.

Over a few weeks you get a searchable record of *why* the codebase looks the way it does, written by the thing that changed it.

## How it works

Three pieces:

| Piece | What it is | In this repo |
|---|---|---|
| **Action** | The prompt that writes an entry: find today's page, read what is already there, add a section that builds on it | [`PROMPT.md`](PROMPT.md) |
| **Rule** | An always-on instruction telling the agent *when* to run the action (after every PR, at session end) and *how* entries are shaped | [`RULES.md`](RULES.md) |
| **Backend** | Where the pages live. Notion via MCP is the primary; plain markdown files work too | [`docs/notion-setup.md`](docs/notion-setup.md), [`docs/other-backends.md`](docs/other-backends.md) |

The action and rule are plain text and work in any agent harness that can read/write your log backend. Harness-specific placement (which file goes where) lives under [`harnesses/`](harnesses/).

## The contract

Whatever backend you use, the log has this shape:

- A single **parent container** (a Notion page, a folder).
- One **child per day**, titled exactly `YYYY-MM-DD`.
- Each child's content starts directly with `## Section` headings, one per piece of work. No top-level date heading; the title is the date.
- Before appending, the agent **reads the existing entries** for the day and rephrases, builds on, or summarizes rather than tacking on a disconnected block.
- Sections link the PR (`[#1234](https://github.com/org/repo/pull/1234)`) and record decisions, trade-offs, bugs found, and anything deferred.

## Quick start (Claude Code)

See [`harnesses/claude-code/`](harnesses/claude-code/). Short version:

1. Set up a backend ([Notion](docs/notion-setup.md) or [files](docs/other-backends.md)).
2. Copy `harnesses/claude-code/commands/devlog.md` to `~/.claude/commands/devlog.md` and fill in the placeholders.
3. Paste `harnesses/claude-code/CLAUDE.md.snippet` into `~/.claude/CLAUDE.md`.

From then on `/devlog` writes an entry on demand, and the rule makes the agent run it on its own after each PR.

## What an entry looks like

A real (lightly scrubbed) section from a day's page:

> ## Plant codes: single source of truth across the stack
> **PR [#1494](https://github.com/org/repo/pull/1494)** — awaiting merge.
>
> Noticed `plantOptions` lists copied around the frontend and asked for the best way to de-duplicate. Survey found the real duplication was wider than option lists:
> - **Frontend**: `plant.ts` already had `basePlants`, but 5 views re-declared their own lists in three shapes, and the semantic check `code === 'BP' || code === 'NP'` appeared in 7+ files.
> - **Backend**: `Plant.kind` already encoded the grouping, yet resolvers hardcoded `["RP","SP","BP","NP"]`-style lists.
>
> **Decision** — DB `kind` owns semantics; the frontend registry owns presentation and mirrors `kind`. Did not make the DB the source for UI option lists (pseudo-values like "All Plants", short labels).
>
> **Gotcha surfaced**: model_bakery picks a *random* `kind` for `baker.make("Plant", code="RP")`. Harmless before, load-bearing now — 32 fixture lines got explicit `kind=`.
>
> **Tests**: full suites green, 2625 backend / 404 frontend.

The gotcha paragraph is the point. Nobody writes that down at 6pm.

## Repo layout

```
PROMPT.md                         the action, harness-neutral, with {{PLACEHOLDERS}}
RULES.md                          the always-on rule block
docs/notion-setup.md              primary backend
docs/other-backends.md            markdown-files variant, and how to add another
harnesses/claude-code/            where the pieces go in Claude Code
```

## Adding a harness

Make a folder under `harnesses/` with a README that says where the action and rule go and how the harness reaches the backend. Keep `PROMPT.md` and `RULES.md` as the source of truth; harness copies should differ only in placement and front-matter.

## License

MIT.
