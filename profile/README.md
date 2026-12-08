<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="logo-dark.png">
    <img src="logo-light.png" alt="mcpgrader" width="360">
  </picture>
</p>

<p align="center"><b>Report cards for MCP servers.</b><br>
One offline binary that grades any MCP server A–F on spec conformance, tool quality, security and token cost, in your terminal and in CI.</p>

```bash
npx mcpgrader -- npx -y @modelcontextprotocol/server-everything
```

| | |
|---|---|
| 🧰 **[mcpgrader](https://github.com/mcpgrader/mcpgrader)** | The CLI, GitHub Action and agent skill |
| 🏆 **[leaderboard](https://mcpgrader.github.io/leaderboard/)** | Report cards for popular MCP servers, re-checked daily ([demo](https://mcpgrader.github.io/leaderboard/), [source](https://github.com/mcpgrader/leaderboard)) |
| 🍺 **[homebrew-tap](https://github.com/mcpgrader/homebrew-tap)** | `brew install mcpgrader/tap/mcpgrader` |

Install with `npm`, `cargo`, `brew` or a one-line script. See the [installation guide](https://github.com/mcpgrader/mcpgrader/blob/main/docs/installation.md).
