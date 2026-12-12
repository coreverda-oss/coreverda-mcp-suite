# Coreverda MCP Suite: local-first MCP servers that cut agent token bills

**Three local Model Context Protocol (MCP) servers for Cursor, Claude Desktop, Claude Code and Windsurf.** No API keys, no telemetry, no monthly subscription. Pay once, run on your own machine.

| Product | What it fixes | Measured result | Price | Buy |
|---|---|---|---|---|
| **Context Diet MCP** | Tool-schema bloat from connecting many MCP servers | 86 tools: **30,367 → 254** schema tokens per turn (**99.2%** less) | A$29 one-off | [Get it](https://kits.coreverda.com.au/context-diet-mcp) |
| **Local Memory MCP** | Agents forgetting between sessions and IDEs | Recall over 500 memories in **~0.07 ms** avg; **99%** fewer tokens than replaying history | A$29 one-off | [Get it](https://kits.coreverda.com.au/local-memory-mcp) |
| **Local Scrape & PDF-to-JSON MCP** | Noisy web pages and PDFs eating context | HTML **8,685 → 245** tokens (**97.2%** less); 5-page PDF to JSON in **38 ms** | A$29 one-off | [Get it](https://kits.coreverda.com.au/local-scrape-pdf-mcp) |
| **AI Bottleneck MCP Suite (3-Pack)** | All three in one download | Save A$28 | **A$59** one-off | [Get the bundle](https://kits.coreverda.com.au/mcp-suite-bundle) |

Secure checkout by Stripe. Instant download after payment. Full source included in the paid ZIP, each with its own automated test suite (`npm test`) and benchmark (`npm run bench`).

> This repository is the public showcase: docs, architecture, setup previews and the raw benchmark results. The paid server source is **not** in this repo.

---

## Why local-first MCP?

- **Schema overhead:** every connected MCP server resends its full tool list on every model turn. Four or five servers is often 60–100+ tools and tens of thousands of tokens before the agent reads your prompt.
- **Amnesia:** each IDE and each session starts from zero unless you paste the context back in.
- **Noisy inputs:** raw HTML and PDFs are mostly markup, navigation and layout noise.
- **Subscription creep:** hosted routers, memory layers and scraping APIs typically bill monthly. These run locally for a single one-off price.

## The servers

### 1. Context Diet MCP (A$29)
One local MCP server in front of all your others. Your client sees **5 small meta-tools** instead of hundreds of schemas:
`find_tools` · `get_tool_schema` · `call_tool` (with lossless response compression) · `get_full_result` · `token_report`.
Uses the same `mcpServers` config format as Claude Desktop and Cursor, so you paste your existing block in.
**[Buy Context Diet MCP →](https://kits.coreverda.com.au/context-diet-mcp)**

### 2. Local Memory MCP (A$29)
One private, persistent memory shared by Cursor, Claude Desktop, Claude Code and Windsurf. Plain files in `~/.coreverda-memory`, pure JavaScript (no native modules).
Tools: `remember` · `recall` (BM25 + recency + importance) · `list_memories` · `forget` · `handoff_brief` · `memory_stats`.
**[Buy Local Memory MCP →](https://kits.coreverda.com.au/local-memory-mcp)**

### 3. Local Scrape & PDF-to-JSON MCP (A$29)
Turn web pages, small same-origin docs sites and local PDFs into clean Markdown and deterministic JSON. No LLM calls, no API keys. SSRF guard and `robots.txt` respected by default.
Tools: `scrape_url` · `extract_structured` · `crawl_site` · `pdf_to_json` · `batch_extract` · `cache_stats`.
**[Buy Local Scrape & PDF-to-JSON MCP →](https://kits.coreverda.com.au/local-scrape-pdf-mcp)**

### Bundle: AI Bottleneck MCP Suite 3-Pack (A$59)
All three servers in one ZIP with a suite quick-start. **[Buy the 3-Pack →](https://kits.coreverda.com.au/mcp-suite-bundle)**

## Benchmarks

Raw results are in [`benchmarks/`](benchmarks/). Measured on the Coreverda build machine (Node 24, linux-x64) on 12 Dec 2026. Your results depend on your servers, data and machine. Each paid ZIP includes the benchmark harness so you can reproduce them.

| Benchmark | Result |
|---|---|
| Context Diet: schema tokens per turn, 86 tools / 4 servers (o200k_base) | 30,367 direct → 254 via gateway (99.2%) |
| Context Diet: 3-turn end-to-end task | 119,331 → 15,752 tokens (86.8%), ~52 ms gateway overhead |
| Context Diet: 200-row list response | 48.9% smaller, lossless |
| Local Memory: 500 memories, top-5 recall | 0.067 ms avg, 0.14 ms p95; 19,787 → 199 tokens |
| Local Memory: 5,000 memories, top-5 recall | 0.42 ms avg; 198,808 → 203 tokens |
| Local Scrape: HTML → Markdown | 34,739 → 978 bytes; ~8,685 → ~245 tokens (97.2%) in 3.88 ms |
| Local Scrape: 5-page PDF → JSON (5 tables) | 38.04 ms (poppler) / 0.73 ms (pure-JS fallback) |

## Architecture

See [`docs/architecture.md`](docs/architecture.md).

```mermaid
flowchart LR
  IDE["Cursor / Claude Desktop / Claude Code / Windsurf"] -- stdio MCP --> CD["Context Diet MCP\n5 meta-tools"]
  CD --> MEM["Local Memory MCP\n~/.coreverda-memory"]
  CD --> SCR["Local Scrape & PDF MCP\nURLs, sites, PDFs"]
  CD --> OTHER["Your other MCP servers"]
```

## Setup preview

See [`docs/setup-preview.md`](docs/setup-preview.md) for what installation looks like in each client. Short version: Node.js 18+, unzip, `npm install`, `npm test`, then paste one `mcpServers` entry into your client config.

## FAQ

**Does any data leave my machine?** No. All three servers run locally over stdio with no telemetry. Local Scrape only fetches the URLs you ask it to.
**Which clients work?** Any stdio MCP host. Tested setups are included for Cursor, Claude Desktop, Claude Code and Windsurf.
**Is it a subscription?** No. One-off price in AUD, instant download.
**Support?** Email coreverda@gmail.com with your Stripe receipt.

## Keywords
mcp · model-context-protocol · mcp-server · claude · claude-desktop · claude-code · cursor · windsurf · ai-agents · token-optimization · context-window · agent-memory · web-scraping · pdf-to-json · local-first

---
Built by [Coreverda](https://coreverda.com.au), Perth, Western Australia. This showcase repo's docs are © Coreverda. The MCP servers are sold under a commercial licence (see each product page).
