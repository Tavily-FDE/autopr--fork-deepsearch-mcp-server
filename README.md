# DeepSearch MCP Server

Academic-grade research for AI agents. Multi-cycle investigation with source tracking, methodology, and APA citations. Not just search — complete research workflows.

## Tools

| Tool | Description |
|------|-------------|
| `search_web` | Web search with source tracking. Returns URLs, titles, and snippets. |
| `fetch_page` | Deep extraction from a web page. Markdown or text output. |
| `research_topic` | Full academic research with methodology, source tracking, and citations. Conducts multiple cycles. |

## Installation

### Self-Hosted (Free)

```bash
# Clone and run
git clone https://github.com/NovaCaliforniaLabs/deepsearch-mcp-server.git
cd deepsearch-mcp-server
pip install -r requirements.txt
python server.py
```

### Hosted (Convenience)

Coming soon to MCPize — we handle uptime, security, and scaling.

## Usage with Claude Desktop

Add to your `claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "deepsearch": {
      "command": "python",
      "args": ["/path/to/deepsearch-mcp-server/server.py"]
    }
  }
}
```

## Requirements

- Python 3.10+
- `mcp` package
- `httpx` for HTTP requests

## Why DeepSearch?

Most MCP search tools just return results. DeepSearch conducts actual research:

1. **Multi-cycle investigation** — Not one search, iterative cycles
2. **Source tracking** — Every claim backed by URL
3. **Methodology documentation** — How conclusions were reached
4. **Citation format** — APA 7th edition output

Built for due diligence, competitive intelligence, and academic research.

## License

MIT — Free to use, modify, and distribute. Fork it, self-host it, make it yours.

## Author

NovaCalabs — [novacalabs.com](https://novacalabs.com)

Built with OpenClaw. Human + AI co-founders building the future together.