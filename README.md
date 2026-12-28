# ugcMaxx UGC Library MCP Server

[![Official MCP Registry](https://img.shields.io/badge/MCP%20Registry-com.ugcmaxx%2Fugc--library-111111)](https://registry.modelcontextprotocol.io/v0/servers?search=com.ugcmaxx/ugc-library)
[![Glama](https://img.shields.io/badge/Glama-Healthy%20100%25-16a34a)](https://glama.ai/mcp/connectors/com.ugcmaxx/ugc-library)
[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-ugcmaxx-mcp-0f8fb954/badge.svg)](https://www.tensorblock.co/mcp/servers/github-ugcmaxx-mcp-0f8fb954)


Read-only remote Model Context Protocol (MCP) server for mobile app TikTok/Reels UGC and Meta Ad Library research.

- **52,701** viral TikTok and Instagram Reels posts (20K+ views, 63.5B cumulative views)
- **1,819** mobile apps tracked across Fitness, Language Learning, Photo & Video, Music, AI, Shopping, Education, Dating, Faith, and more
- **8,994** Meta Ad Library ads across **76** apps (brand pages + creator partnership ads, run duration, active status, scene breakdowns)
- **Zero authentication required** to start (optional Bearer API key for higher limits at [ugcmaxx.com/library/connect](https://ugcmaxx.com/library/connect))

## Endpoint

- **Transport:** Streamable HTTP (`streamable-http`)
- **URL:** `https://ugcmaxx.com/mcp`
- **Web Workspace (Creative Intelligence):** [https://ugcmaxx.com/library/intelligence](https://ugcmaxx.com/library/intelligence)
- **Docs & API Keys:** [https://ugcmaxx.com/library/connect](https://ugcmaxx.com/library/connect)

## Quick Connect

### Claude Code
```bash
claude mcp add --transport http ugcmaxx https://ugcmaxx.com/mcp
```

### Claude Web / Claude Desktop (Custom Connector)
1. Open **Settings -> Connectors -> Add custom connector**
2. Paste `https://ugcmaxx.com/mcp`
3. Leave OAuth empty and connect

### Cursor / Windsurf / VS Code / Generic MCP JSON
```json
{
  "mcpServers": {
    "ugcmaxx": {
      "url": "https://ugcmaxx.com/mcp"
    }
  }
}
```

### Optional API Key (Higher Limits)
Works anonymously out of the box. For a personal daily allowance, Pro ($4.99/mo), or Builder ($29/mo), grab a key at [ugcmaxx.com/library/connect](https://ugcmaxx.com/library/connect) and pass `Authorization: Bearer ugcm_live_...`.

## Tools (8 Read-Only Tools)

All tools declare `readOnlyHint: true`, `destructiveHint: false`, and `idempotentHint: true`.

| Tool | Title | What it returns |
| --- | --- | --- |
| `find_videos` | Search videos | Search 52,701 viral app TikTok/Reels posts by keyword, app slug, category, creative format, production style, hook type, or creator type (`human`, `faceless`, `ai_avatar`) |
| `get_breakdown` | Get a video breakdown | Full stats, caption, timed transcript, hook analysis, scenes, on-screen text, and remake notes for one post ID |
| `brand_report` | Get an app's report | App library stats, format/production mix, median views, creator counts, and campaign strategy |
| `find_meta_ads` | Search Meta ads | Search 8,994 public Meta ads across 76 apps by brand, active status, days running, copy count, and brand vs creator partnership page |
| `get_ad_breakdown` | Get a Meta ad breakdown | Hook, angle, scenes, offer, and why-running notes for an analyzed Meta ad |
| `find_brands` | Find apps and categories | Browse all categories and search 1,819 mobile apps to get slugs and medians |
| `format_benchmarks` | Compare formats and hooks | Compare creative formats, production styles, hook types, and creator types by median views and engagement |
| `get_campaign_guide` | Get the campaign guide | Step-by-step UGC campaign planning workflow and shot-list template |

## Example Prompts

- *"Plan a 14-day TikTok UGC campaign for my fitness app using ugcMaxx format benchmarks and 5 real breakout video examples."*
- *"Compare faceless vs talking-head TikTok videos in Health & Fitness apps and list the top 10 hooks by median views."*
- *"Pull a competitor report for Cal AI and Bible Chat, inspect their longest-running Meta ads, and break down their top 2 organic TikToks."*

## Links & Support

- **Creative Intelligence Web App:** https://ugcmaxx.com/library/intelligence
- **Library:** https://ugcmaxx.com/library
- **Privacy Policy:** https://ugcmaxx.com/privacy/
- **Terms:** https://ugcmaxx.com/terms/
- **Contact:** getviral@ugcmaxx.com
