# Architecture

All three servers are standalone Node.js (18+) processes that speak MCP over stdio. They can run alone or behind Context Diet MCP.

```mermaid
flowchart TB
  subgraph Client["MCP client (Cursor, Claude Desktop, Claude Code, Windsurf)"]
    A[Agent / model turn]
  end
  A -- "sees 5 meta-tools (~254 tokens)" --> G[Context Diet MCP]
  G -- "tools/list paged at startup" --> S1[Local Memory MCP]
  G --> S2[Local Scrape & PDF-to-JSON MCP]
  G --> S3[Any other stdio MCP server]
  G -. "BM25-style index over tool names, descriptions, params" .-> I[(in-memory tool index)]
  S1 --> F[(~/.coreverda-memory/memories.jsonl\nappend-only log, auto-compacting)]
  S2 --> C[(local TTL cache)]
```

## Context Diet MCP
1. At startup connects to every configured server in parallel and pages through `tools/list`.
2. Builds a ranked keyword index (handles camelCase, snake_case, plurals).
3. The agent calls `find_tools` → `get_tool_schema` → `call_tool`; only the one schema it needs is loaded.
4. Responses are compressed losslessly (null/empty fields dropped, JSON minified); large results page through `get_full_result`.
5. `token_report` shows live per-server schema token counts and session savings. Failed servers are reported and the rest keep working.

## Local Memory MCP
- Every IDE runs its own server process pointing at the same store. Before each read, a process replays lines other processes appended, so a memory written in Cursor is visible in Claude Code straight away.
- Ranking = BM25 relevance + recency (30-day half-life) + importance (1–5). TTLs and duplicate merging built in.
- `handoff_brief` returns a compact Markdown brief inside a token budget for session start.

## Local Scrape & PDF-to-JSON MCP
- HTML pipeline strips script/style/nav/footer/aside/svg noise and emits Markdown, metadata, JSON-LD, tables and links.
- `extract_structured` uses selectors, labels, regex or JSON-LD for typed fields, with no LLM calls.
- PDFs use `pdftotext` (poppler) when installed, with a built-in pure-JS fallback.
- SSRF guard blocks localhost, private ranges and cloud metadata addresses by default; `crawl_site` respects `robots.txt`.
