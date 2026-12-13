# Architecture

The three servers are standalone Node.js processes that speak MCP over stdio. They can run alone or behind Context Diet MCP. For the reviewed individual Context Diet and Local Memory v1.0.0 archives, the accompanying READ-FIRST notes specify Node.js 24+ for their archived dependency and test path. Check other releases' requirements separately.

```mermaid
flowchart TB
  subgraph Client["MCP client (Cursor, Claude Desktop, Claude Code, Windsurf)"]
    A[Agent / model turn]
  end
  A -- "sees 5 meta-tools" --> G[Context Diet MCP]
  G -- "tools/list paged at startup" --> S1[Local Memory MCP]
  G --> S2[Local Scrape & PDF-to-JSON MCP]
  G --> S3[Other configured stdio MCP servers]
  G -. "BM25-style index over tool names, descriptions, params" .-> I[(in-memory tool index)]
  S1 --> F[(~/.coreverda-memory/memories.jsonl\nappend-only log, auto-compacting)]
  S2 --> C[(local TTL cache)]
```

## Context Diet MCP
1. At startup connects to every configured server in parallel and pages through `tools/list`.
2. Builds a ranked keyword index (handles camelCase, snake_case, plurals).
3. The agent calls `find_tools` → `get_tool_schema` → `call_tool`; only the one schema it needs is loaded.
4. Text responses are compacted lossily: null/empty fields and array entries may be dropped, and JSON/whitespace may change. `get_full_result` pages the retained compacted text, not the original response. Use the original downstream server directly when exact values or positions matter.
5. `token_report` shows live per-server schema token counts and session savings. Failed servers are reported and the rest keep working.

## Local Memory MCP
- The store is plaintext, not an encrypted vault. Keep backups and review local access permissions.
- Every IDE runs its own server process pointing at the same store. Before each read, a process replays lines other processes appended, so a memory written in Cursor is visible in Claude Code straight away.
- Ranking = BM25 relevance + recency (30-day half-life) + importance (1–5). TTLs and duplicate merging built in.
- `handoff_brief` returns a compact Markdown brief inside a token budget for session start.

## Local Scrape & PDF-to-JSON MCP
- HTML pipeline strips script/style/nav/footer/aside/svg noise and emits Markdown, metadata, JSON-LD, tables and links.
- `extract_structured` uses selectors, labels, regex or JSON-LD for typed fields, with no LLM calls.
- PDFs use `pdftotext` (poppler) when installed, with a built-in pure-JS fallback.
- SSRF guard blocks localhost, private ranges and cloud metadata addresses by default; `crawl_site` respects `robots.txt`.

## Data boundaries
The stdio process runs locally. MCP clients, model providers and downstream tools may still process or transmit returned data; assess the complete workflow rather than treating local execution as a privacy guarantee.
