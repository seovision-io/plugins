# SeoVision plugins

The SeoVision plugin for Claude Code: your site's audits, AI-search visibility, articles and backlinks from your SeoVision account, with three ready workflows. What the plugin does and connects to: [seovision/README.md](seovision/README.md).

## Claude Code

```bash
claude plugin marketplace add seovision-io/plugins
claude plugin install seovision@seovision
```

Inside a session, `/plugin install seovision --marketplace seovision-io/plugins` does both in one step. On first use, run `/mcp` and sign in to SeoVision in your browser.

## ChatGPT and Codex

SeoVision is in OpenAI's plugin directory: search for SeoVision in ChatGPT or in Codex's `/plugins`.

## Without the plugin

Any MCP client can connect to `https://app.seovision.io/api/directory/mcp` and sign in with OAuth. Setup for each assistant: https://seovision.io/mcp.

## Tool annotations

Every tool on `https://app.seovision.io/api/directory/mcp`, with its `readOnlyHint`, `destructiveHint` and `openWorldHint` and the reason for each: [ANNOTATIONS.md](ANNOTATIONS.md).

## Support

support@seovision.io
