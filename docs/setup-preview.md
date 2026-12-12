# Setup preview

What installing a Coreverda MCP server looks like after purchase. Paths are placeholders; use absolute paths on your machine.

```bash
unzip <product>-v1.0.0.zip && cd <product>
npm install        # or: npm install --omit=dev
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

## Buy
- [Context Diet MCP, A$29](https://kits.coreverda.com.au/context-diet-mcp)
- [Local Memory MCP, A$29](https://kits.coreverda.com.au/local-memory-mcp)
- [Local Scrape & PDF-to-JSON MCP, A$29](https://kits.coreverda.com.au/local-scrape-pdf-mcp)
- [AI Bottleneck MCP Suite 3-Pack, A$59](https://kits.coreverda.com.au/mcp-suite-bundle)
