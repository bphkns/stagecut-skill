# Stagecut Skill & Remote MCP Kit

[![Stagecut MCP connector](https://glama.ai/mcp/connectors/dev.stagecut/launch-film/badges/score.svg)](https://glama.ai/mcp/connectors/dev.stagecut/launch-film)

Build, edit, render, and share 25–33s beat-locked software launch films (1080p/30fps or 4K/60fps, −14 LUFS) directly from **Claude Code**, **Cursor**, **Codex**, **Windsurf**, **Gemini**, **ChatGPT**, or **GitHub Actions** using [Stagecut](https://stagecut.dev) Remote MCP (`https://mcp.stagecut.dev`).

- **No AI API keys needed** — storyboarding, live Chromium UI clips, vision QA, optional AI voiceover, and cloud rendering are included from **$15** (1 credit) or **$50** (5 credits).
- **OAuth 2.1 + spend caps** — connect with one-click OAuth 2.1 (PKCE `S256` + RFC 7591 DCR) or scoped Bearer tokens (`sc_live_...`) with daily/per-film credit caps.
- **13-point automated QA + auto-refund** — failed or QA-blocked renders never burn credits.
- **Opt-in hosted watch pages** — `https://watch.stagecut.dev/f/<slug>` with X/Slack/Product Hunt OG cards and `<iframe>` embed.

## Install the Agent Skill

```bash
npx skills add bphkns/stagecut-skill
```

## Connect Remote MCP (`https://mcp.stagecut.dev`)

1. Sign in and mint an API key (with daily/per-film spend limits) at [app.stagecut.dev/agent](https://app.stagecut.dev/agent).
2. Add the MCP server to your coding agent:

### Claude Code
```bash
claude mcp add --transport http stagecut https://mcp.stagecut.dev \
  --header "Authorization: Bearer sc_live_YOUR_KEY"
```

### Cursor (`.cursor/mcp.json`)
```json
{
  "mcpServers": {
    "stagecut": {
      "url": "https://mcp.stagecut.dev",
      "headers": {
        "Authorization": "Bearer sc_live_YOUR_KEY"
      }
    }
  }
}
```

### Codex (`~/.codex/config.toml`)
```toml
[mcp_servers.stagecut]
url = "https://mcp.stagecut.dev"
bearer_token_env_var = "STAGECUT_API_KEY"
```

## GitHub Action (Auto Launch Film on PR Label)

Copy [`github-action/launch-film.yml`](./github-action/launch-film.yml) into `.github/workflows/launch-film.yml`, set repository secret `STAGECUT_API_KEY`, and add label `launch-film` to any PR (or trigger manually via `workflow_dispatch`).

## Discovery Manifests

- Server Card: [`https://mcp.stagecut.dev/.well-known/mcp/server-card.json`](https://mcp.stagecut.dev/.well-known/mcp/server-card.json)
- `llms.txt`: [`https://stagecut.dev/llms.txt`](https://stagecut.dev/llms.txt) · [`https://stagecut.dev/llms-full.txt`](https://stagecut.dev/llms-full.txt)
- Official MCP Registry manifest: [`server.json`](./server.json)

## License

MIT
