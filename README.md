# Coreverda MCP Suite: local tools for MCP workflows

**Three local Model Context Protocol (MCP) servers for tool discovery, project memory and structured extraction.** The paid ZIPs include source. Setup examples are provided for MCP clients; check your exact client, server versions and permissions before use.

> **Would you order the same print job twice?** [Take the free three-question handover challenge](docs/handover-challenge.md) and keep a five-line brief for your next AI session. No sign-up needed.

Prices, offers, licence scope and availability can change. Follow the product links and check the final checkout total.

| Product | What it addresses | Recorded fixture result | Current price | Product details |
|---|---|---|---|---|
| **Context Diet MCP** | Tool-schema bloat from connecting many MCP servers | 86 tools: **30,367 → 254** schema tokens per turn (**99.2%** less) | See product page | [Get it](https://coreverda.gumroad.com/l/context-diet-mcp) |
| **Local Memory MCP** | Agents forgetting between sessions and IDEs | Recall over 500 memories in **~0.07 ms** avg; **99%** fewer tokens than replaying history | See product page | [Get it](https://coreverda.gumroad.com/l/local-memory-mcp) |

The individual release links above are the current references for Context Diet and Local Memory. Check each release page for its price, licence and delivery terms. Source is included in the reviewed individual ZIPs, with test (`npm test`) and benchmark (`npm run bench`) commands.

Local Scrape and the 3-Pack remain historical references below. Their current releases and terms have not been reconciled; purchase is not recommended until their release owners complete that check.

> This repository is the public showcase: docs, architecture, setup previews and the raw benchmark results. The paid server source is **not** in this repo.

---

## Why local-first MCP?

- **Schema overhead:** loading large tool lists can add context. The impact depends on how your MCP client loads and caches schemas; compare the complete workflow, including discovery calls.
- **Amnesia:** each IDE and each session starts from zero unless you paste the context back in.
- **Noisy inputs:** raw HTML and PDFs are mostly markup, navigation and layout noise.
- **Subscription creep:** hosted routers, memory layers and scraping APIs typically bill monthly. These run locally for a single one-off price.

## The servers

### 1. Context Diet MCP
One local MCP server in front of all your others. Your client sees **5 small meta-tools** instead of hundreds of schemas:
`find_tools` · `get_tool_schema` · `call_tool` (with lossy text compaction) · `get_full_result` · `token_report`.

In the reviewed Context Diet v1.0.0 ZIP, compaction can remove nulls, empty values and array entries. `get_full_result` pages the retained, already-compacted text; it cannot recover removed values or original formatting. Call the original server directly when exact values matter.
Uses the same `mcpServers` config format as Claude Desktop and Cursor, so you paste your existing block in.
**[Buy Context Diet MCP →](https://coreverda.gumroad.com/l/context-diet-mcp)**

### 2. Local Memory MCP
Persistent project memory in plain local files under `~/.coreverda-memory`, with configuration examples for MCP clients. The store is not encrypted; keep backups and check access permissions.
Tools: `remember` · `recall` (BM25 + recency + importance) · `list_memories` · `forget` · `handoff_brief` · `memory_stats`.
**[Buy Local Memory MCP →](https://coreverda.gumroad.com/l/local-memory-mcp)**

### 3. Local Scrape & PDF-to-JSON MCP — historical reference
The recorded design converts web pages, small same-origin docs sites and local PDFs into Markdown and deterministic JSON, without LLM calls or API keys, with an SSRF guard and `robots.txt` handling.
Recorded tools: `scrape_url` · `extract_structured` · `crawl_site` · `pdf_to_json` · `batch_extract` · `cache_stats`.

### Historical release references

These destinations are retained for history. Their current release files, claims and terms remain unverified, and purchase is not recommended until their release owners reconcile them.

- [Local Scrape & PDF-to-JSON MCP — historical listing](https://kits.coreverda.com.au/local-scrape-pdf-mcp)
- [AI Bottleneck MCP Suite 3-Pack — historical listing](https://kits.coreverda.com.au/mcp-suite-bundle)

## Benchmarks

Raw results are in [`benchmarks/`](benchmarks/). These are recorded build-machine fixtures (Node 24, linux-x64, 12 Dec 2026), not a guarantee of token bills, latency or compatibility in another workflow. In particular, the response-size result uses lossy compaction. Rerun the relevant harness with representative data and inspect the returned values.

The historical `benchmarks/context-diet-mcp.results.json` file contains `responseCompression.lossless: true`. That label is superseded by the reviewed release's lossy-compaction notes. The raw fixture is retained for provenance.

| Benchmark | Result |
|---|---|
| Context Diet: schema tokens per turn, 86 tools / 4 servers (o200k_base) | 30,367 direct → 254 via gateway (99.2%) |
| Context Diet: 3-turn end-to-end task | 119,331 → 15,752 tokens (86.8%), ~52 ms gateway overhead |
| Context Diet: 200-row list response | 48.9% smaller in the recorded fixture; lossy compaction |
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

See [`docs/setup-preview.md`](docs/setup-preview.md) for configuration examples. The accompanying READ-FIRST notes for the reviewed individual Context Diet and Local Memory v1.0.0 archives specify Node.js 24+ for their archived dependency and test path. Use `npm ci`, then `npm test`. Check the exact requirements for other releases, including Local Scrape, separately.

## FAQ

**Does any data leave my machine?** The servers run locally over stdio, but your MCP client, model provider and connected tools may process or transmit returned information. Local Scrape also makes network requests. Review the complete workflow's configuration and permissions.
**Which clients work?** The ZIPs contain stdio configuration examples. These do not establish compatibility with every version of every client; check your intended combination using fictional data.
**What licence is included?** The reviewed individual Context Diet and Local Memory v1.0.0 downloads carry a personal licence for one individual on their own devices. Team rights, redistribution and third-party hosted services are not included. Read each ZIP's complete licence; check bundle terms separately.
**Is it a subscription?** These are one-off digital downloads. See each product page for current terms and delivery details.
**Support?** Email coreverda@gmail.com with your purchase receipt.

## Keywords
mcp · model-context-protocol · mcp-server · claude · claude-desktop · claude-code · cursor · windsurf · ai-agents · token-optimization · context-window · agent-memory · web-scraping · pdf-to-json · local-first

---
Built by [Coreverda](https://coreverda.com.au), Perth, Western Australia. This showcase repo's docs are © Coreverda. The MCP servers are sold under a commercial licence (see each product page).
