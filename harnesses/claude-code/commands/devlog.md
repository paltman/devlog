Update the engineering dev log in Notion for today's date. Review the work done in this session (commits, PRs, investigations, decisions) and write a well-structured entry.

**Where**: Daily pages titled `YYYY-MM-DD` under the log's parent page (page ID `{{LOG_PARENT_ID}}`, {{LOG_PARENT_URL}}). Use the Notion MCP tools:

1. Fetch the parent page (`notion-fetch`) — its children are the daily pages — and check whether today's page already exists.
2. If it exists, fetch it and read the existing entries first; build on / rephrase / summarize rather than blindly appending, then update it with `notion-update-page`.
3. If not, create it with `notion-create-pages` (parent: the log's parent page), titled exactly `YYYY-MM-DD`.

**Format**: Start directly with `## Section` headings (one per topic/piece of work) — do NOT add a top-level date heading; the page title is the date. Markdown content: bullets for decisions/notes, bold for key facts, link PRs like `[#1234](https://github.com/{{GITHUB_REPO}}/pull/1234)`.

**Content**: What was built/fixed/investigated, architectural decisions, trade-offs, PRs opened, bugs found, diagram links.
