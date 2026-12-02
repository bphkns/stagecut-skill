---
name: stagecut-launch-film
description: Build, edit, render, and share 25-33s beat-locked software launch films from a localhost app, staging URL, or logged-in product using Stagecut Remote MCP (https://mcp.stagecut.dev). Use when asked to create a product launch video, demo trailer, Product Hunt video, or release video from a coding agent.
---

# Stagecut Launch Film Skill

Use Stagecut's Remote MCP server (`https://mcp.stagecut.dev`, Streamable HTTP `2026-07-28`) to turn real product screens into a beat-locked launch trailer mastered to -14 LUFS (1080p/30fps or 4K/60fps) with optional AI voiceover and an opt-in hosted watch page (`https://watch.stagecut.dev/f/<slug>`).

## Setup (one-time)

1. Mint an API key and set daily/per-film spend limits at `https://app.stagecut.dev/agent`.
2. Connect MCP:
   - **Claude Code:** `claude mcp add --transport http stagecut https://mcp.stagecut.dev --header "Authorization: Bearer sc_live_YOUR_KEY"`
   - **Cursor:** add `https://mcp.stagecut.dev` with `Authorization: Bearer sc_live_YOUR_KEY` in `.cursor/mcp.json`.
   - **Codex:** add `[mcp_servers.stagecut]` with `url = "https://mcp.stagecut.dev"` and `bearer_token_env_var = "STAGECUT_API_KEY"` to `~/.codex/config.toml`.

## Execution Playbook

1. **Read the live server rules first:** fetch resource `skill://stagecut/launch-film/SKILL.md` from the Stagecut MCP server so your copy, bars, and framing match the exact rules enforced on write.
2. **Capture real UI:**
   - Public or authenticated URL: call `stagecut_capture_film` (captures retina screens + live Chromium UI motion clips; demo credentials are wiped right after capture).
   - Localhost app (`http://localhost:3000`): capture 3–6 clean `2560x1440` (16:9) or `1440x2560` (9:16) PNGs locally, call `stagecut_request_upload_urls`, and HTTP `PUT` each PNG (never paste base64 into chat).
3. **Direct the storyboard (0 credits):** call `stagecut_draft_storyboard` with a brief naming the product, target user, input → output promise, and 3–5 concrete features shown in the captured screens.
4. **Tune look & audio (0 credits):** call `stagecut_update_film` for `theme` (`obsidian`, `midnight`, `light`), `accentColor`, `musicMood` (`pulse`, `drive`, `minimal`), `bpm` (`116`, `124`, `132`), `tier` (`standard` 1 cr / `ultra` 2 cr), or `voiceover: true`.
5. **Render within budget:** call `stagecut_render_launch_film` (ask the user first unless they authorized autonomous spend; pass `approved: true` to debit credits and start). Poll `stagecut_get_task` until `completed`. Failed or QA-blocked renders auto-refund the credit.
6. **Need credits?** Call `stagecut_buy_credits` (autonomous USDC via x402, starting at $15 Single Film / 1 credit) or `stagecut_create_checkout` to send the user a Polar checkout link.
7. **Publish & share:** call `stagecut_share_film({ filmId, shared: true })` to mint a hosted `watch.stagecut.dev/f/<slug>` page with rich X/Slack/Product Hunt OG cards and an `<iframe>` embed, then hand back or post `shareUrl`.
