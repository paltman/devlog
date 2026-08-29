# Notion backend

The primary backend. A single Notion page is the parent; each day is a child page titled `YYYY-MM-DD`.

## 1. Create the parent page

Make a page anywhere in your workspace — call it `Log`, `Dev Log`, whatever. Every daily entry will be created as a child of it, so the page itself becomes a chronological index.

## 2. Get its ID

Open the page and copy the URL. The ID is the 32-hex-character run at the end:

```
https://www.notion.so/Log-0123456789abcdef0123456789abcdef
                          ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
```

Either form works in the prompt — with dashes (`01234567-89ab-cdef-0123-456789abcdef`) or without. That value is `{{LOG_PARENT_ID}}`; the URL is `{{LOG_PARENT_URL}}`.

## 3. Connect the Notion MCP server

The action assumes three tools are available: `notion-fetch`, `notion-create-pages`, `notion-update-page`. Notion's hosted MCP server provides them.

In Claude Code:

```sh
claude mcp add --transport http notion https://mcp.notion.com/mcp
```

then complete the OAuth flow when prompted. Check Notion's current MCP documentation if the endpoint has moved. Other harnesses: add the same server through their MCP configuration; the tool names are the server's, not the harness's.

Make sure the integration has access to the parent page (Notion's connection dialog lets you pick pages; the parent and its children are what it needs).

## 4. Verify

Run the action once by hand (`/devlog` in Claude Code). It should fetch the parent, see no page for today, and create one. Open Notion and check:

- the new page is a child of the parent
- its title is exactly today's date
- the body starts with a `##` heading, not `# 2026-…`

Run it a second time in the same session. It should update the existing page rather than create a duplicate, and the second write should read like a continuation of the first.

## Behavior notes

- `notion-fetch` on the parent returns the child list with titles, so "does today exist" is one call.
- `notion-update-page` with `insert_content` at `end` is the append; `update_content` with search/replace is how the agent rewrites an earlier section when it has something to add to it.
- Notion's markdown is close to standard but has its own spec (`notion://docs/enhanced-markdown-spec` via the fetch tool). Inline code, bold, links, bullets, and `##` headings all round-trip fine, which is all the format needs.
