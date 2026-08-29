# Claude Code

Where the pieces go.

| Piece | Path | Scope |
|---|---|---|
| Action (`/devlog`) | `~/.claude/commands/devlog.md` | every project |
| | `.claude/commands/devlog.md` in a repo | that project only |
| Rule | the block in `~/.claude/CLAUDE.md` | every project |
| | the block in a repo's `CLAUDE.md` | that project only |
| Backend | Notion MCP server via `claude mcp add` | see [`../../docs/notion-setup.md`](../../docs/notion-setup.md) |

User-level (`~/.claude/…`) is the usual choice: the log is about your day, not one repo.

## Install

```sh
# 1. the action
cp harnesses/claude-code/commands/devlog.md ~/.claude/commands/devlog.md

# 2. the rule
cat harnesses/claude-code/CLAUDE.md.snippet >> ~/.claude/CLAUDE.md

# 3. the backend
claude mcp add --transport http notion https://mcp.notion.com/mcp
```

Then open both copied files and replace `{{LOG_PARENT_ID}}`, `{{LOG_PARENT_URL}}`, and `{{GITHUB_REPO}}`.

## How it fires

- Type `/devlog` to write an entry on demand.
- After the agent opens a PR with `gh pr create`, the rule in `CLAUDE.md` makes it invoke `/devlog` itself in the same turn. You will see it as a `Skill` call in the transcript.
- The same rule fires it at the end of a session with significant work.

## Optional: memory

Claude Code's auto-memory (`~/.claude/projects/<project>/memory/MEMORY.md`) is per-project. A line like

```
- **Always update the dev log when creating a commit or PR** — don't wait to be asked
```

in a project's memory index reinforces the rule; the agent recalls it at the start of every session in that repo.

## Files here

- `commands/devlog.md` — the action, copy of `PROMPT.md` with the explanatory header removed
- `CLAUDE.md.snippet` — the rule, copy of `RULES.md` with the explanatory header removed
