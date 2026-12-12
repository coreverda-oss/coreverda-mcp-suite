# Benchmark results

Raw JSON output from each product's `npm run bench` on 12 Dec 2026 (Node 24, linux-x64). The harness ships inside each paid ZIP so buyers can reproduce the numbers on their own machine.

- [`context-diet-mcp.results.json`](context-diet-mcp.results.json): tokenizer o200k_base (js-tiktoken). 4 servers / 86 tools, including the official `@modelcontextprotocol/server-filesystem` and `server-memory`.
- [`local-memory-mcp.results.json`](local-memory-mcp.results.json): 500 and 5,000 memories, top-5 recall.
- [`local-scrape-pdf-mcp.results.json`](local-scrape-pdf-mcp.results.json): token counts are estimates (bytes/4).

Results depend on your servers, data and machine.
