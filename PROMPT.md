# The action

This is the prompt that writes a log entry. It is harness-neutral: paste it into whatever your harness calls a saved prompt, slash command, or skill. Replace the `{{PLACEHOLDERS}}` before use.

| Placeholder | Meaning |
|---|---|
| `{{LOG_PARENT_ID}}` | ID of the parent container (Notion page ID, or a folder path for the files backend) |
| `{{LOG_PARENT_URL}}` | Human link to the parent, so the agent can echo it back |
| `{{GITHUB_REPO}}` | `org/repo`, used to build PR links |

---

Update the engineering dev log for today's date. Review the work done in this session (commits, PRs, investigations, decisions) and write a well-structured entry.

**Where**: Daily pages titled `YYYY-MM-DD` under the log's parent page (ID `{{LOG_PARENT_ID}}`, {{LOG_PARENT_URL}}). Use the Notion tools:

1. Fetch the parent page (`notion-fetch`) — its children are the daily pages — and check whether today's page already exists.
2. If it exists, fetch it and read the existing entries first; build on / rephrase / summarize rather than blindly appending, then update it with `notion-update-page`.
3. If not, create it with `notion-create-pages` (parent: the log's parent page), titled exactly `YYYY-MM-DD`.

**Format**: Start directly with `## Section` headings (one per topic/piece of work) — do NOT add a top-level date heading; the page title is the date. Markdown content: bullets for decisions/notes, bold for key facts, link PRs like `[#1234](https://github.com/{{GITHUB_REPO}}/pull/1234)`.

**Content**: What was built/fixed/investigated, architectural decisions, trade-offs, PRs opened, bugs found, diagram links.

---

## Notes on the wording

- "Read the existing entries first" is what keeps a day's page coherent when the agent writes to it four times. Without it you get four disconnected blocks.
- "Do NOT add a top-level date heading" exists because every model wants to start with `# 2026-08-28`. The page title already is the date.
- Naming the exact tools (`notion-fetch`, etc.) matters: it stops the agent from reaching for a web fetch or a shell command against the Notion API.
- For a files backend, swap the three numbered steps for the variant in [`docs/other-backends.md`](docs/other-backends.md).
