# stitch-mcp-proxy

MCP server for Google Stitch UI generation, powered by [@google/stitch-sdk](https://github.com/google-labs-code/stitch-sdk).

Generate UI screens from text prompts, edit designs, and manage projects — accessible as both CLI and MCP server.

## Quick Start

```bash
npx stitch-mcp-proxy
```

## Setup

1. Get your API key at [stitch.withgoogle.com](https://stitch.withgoogle.com/) → Settings → API
2. Set the environment variable:

```bash
export STITCH_API_KEY="your-api-key"
```

3. Add to your MCP config:

```json
{
  "mcpServers": {
    "stitch": {
      "command": "npx",
      "args": ["-y", "stitch-mcp-proxy"],
      "env": { "STITCH_API_KEY": "your-key" }
    }
  }
}
```

## Tech Stack

- **Runtime**: Bun
- **Language**: TypeScript (strict)
- **CLI + MCP**: incur
- **Validation**: Zod
- **Lint/Format**: Biome
- **Test**: Vitest

## License

[Apache-2.0](LICENSE)
