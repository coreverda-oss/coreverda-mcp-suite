# Setup preview

Configuration examples for an individual Coreverda MCP server after purchase. Paths are placeholders; use absolute paths on your machine.

For the reviewed individual Context Diet and Local Memory v1.0.0 archives, the accompanying READ-FIRST notes specify Node.js 24+ for the archived dependency and test path. Check other releases' requirements separately. The two reviewed licences cover one individual on their own devices; verify your exact licence before use. Client examples are not a universal compatibility guarantee.

```bash
unzip <product>-v1.0.0.zip && cd <product>
npm ci             # install the included lockfile
npm test           # automated MCP stdio test suite
npm run bench      # optional: reproduce the published benchmarks
```

## Cursor (`~/.cursor/mcp.json`) / Windsurf (`~/.codeium/windsurf/mcp_config.json`) / Claude Desktop (`claude_desktop_config.json`)
```json
{
  "mcpServers": {
    "memory": { "command": "node", "args": ["/ABS/PATH/local-memory-mcp/src/server.mjs"] },
    "local-scrape-pdf": { "command": "node", "args": ["/ABS/PATH/local-scrape-pdf-mcp/src/server.mjs"] }
  }
}
```

## Claude Code
```bash
claude mcp add memory --scope user -- node /ABS/PATH/local-memory-mcp/src/server.mjs
```

## Running everything behind Context Diet MCP
Move your existing `mcpServers` block into `context-diet.config.json` (same format), then give your client a single entry:
```json
{ "mcpServers": { "context-diet": { "command": "node", "args": ["/ABS/PATH/context-diet-mcp/src/server.mjs", "--config", "/ABS/PATH/context-diet-mcp/context-diet.config.json"] } } }
```
Suggested rule for your agent: *"To use an external tool: call find_tools, then get_tool_schema, then call_tool."*

Context Diet v1.0.0 compacts text lossily. Paging returns retained compacted text and cannot restore removed values or original array positions. Use the original downstream server directly for exact-value workflows. MCP clients, model providers and downstream tools may transmit data; test with fictional inputs first.

## Product details

Follow these individual release pages for current pricing, licence scope and final checkout totals.

- [Context Diet MCP](https://coreverda.gumroad.com/l/context-diet-mcp)
- [Local Memory MCP](https://coreverda.gumroad.com/l/local-memory-mcp)

## Historical release references

The Local Scrape configuration above is retained as a historical example. The following destinations' current release files, claims and terms remain unverified; purchase is not recommended until their release owners reconcile them.

- [Local Scrape & PDF-to-JSON MCP — historical listing](https://kits.coreverda.com.au/local-scrape-pdf-mcp)
- [AI Bottleneck MCP Suite 3-Pack — historical listing](https://kits.coreverda.com.au/mcp-suite-bundle)
