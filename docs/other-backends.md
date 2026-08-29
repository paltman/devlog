# Other backends

The contract in the README is backend-neutral: a parent container, one child per `YYYY-MM-DD`, `##` sections, read-before-append. Anything that can hold that works.

## Markdown files (Obsidian-style daily notes)

This is how the author ran it first, before moving to Notion. A folder of daily notes:

```
~/notes/05-Log/
  2026-08-27.md
  2026-08-28.md
```

No MCP server needed — the agent's ordinary file tools are enough. Swap the three numbered steps in `PROMPT.md` for:

> **Where**: Daily notes at `{{LOG_PARENT_ID}}/YYYY-MM-DD.md` (e.g. `~/notes/05-Log/2026-08-28.md`).
>
> 1. Check whether today's file exists.
> 2. If it exists, read it first; build on / rephrase / summarize rather than blindly appending, then edit it in place.
> 3. If not, create it. Do not add a `# date` heading — the filename is the date. Start directly with `## Section` headings.

And in `RULES.md`, replace the Notion tool names with "edit the file directly".

If the folder is an Obsidian vault, `[[wikilinks]]` to other notes work as expected, and the daily-notes plugin will show the agent's entries alongside your own.

Trade-offs versus Notion: files are faster and need no auth, but they are local to one machine unless you sync the vault, and the harness needs file access to the notes folder (in Claude Code that means the folder is outside the project, so expect a permission prompt the first time or add it to allowed paths).

## Adding another backend

Anything with these four operations qualifies:

1. list children of the parent (to find today's)
2. read a child
3. create a child with a title
4. append to / edit a child

Write a variant of the numbered steps in `PROMPT.md` naming the exact tools, and a matching `**Location**` line for `RULES.md`. Name the tools explicitly; vague instructions ("update the log in Confluence") send the agent looking for a REST API when an MCP tool was right there.
