# PixelDojo MCP

[![PixelDojo MCP server](https://glama.ai/mcp/servers/blovett80/pixeldojo-mcp/badges/score.svg)](https://glama.ai/mcp/servers/blovett80/pixeldojo-mcp)

Make AI images, videos, music, ads and short films from any AI assistant. One connection gives Claude, Cursor, VS Code, Windsurf, ChatGPT and every other [MCP](https://modelcontextprotocol.io) client access to 31 hosted tools and studios for product ads, short films, music videos and consistent characters.

- Hosted server: `https://pixeldojo.ai/mcp` (streamable HTTP, browser sign-in, no API key needed)
- Local server: `npx -y @pixeldojo/mcp` (stdio, uses your API key)
- Setup guides for every client: https://pixeldojo.ai/skills
- [Pixel Dojo MCP on Glama](https://glama.ai/mcp/servers/blovett80/pixeldojo-mcp)

## What you can ask for

- "Make a cinematic product photo of my sneaker on wet asphalt at night."
- "Turn this product page into a UGC video ad: <url>"
- "Translate this ad into Spanish and keep the layout."
- "Keep this character consistent across six shots."
- "Plan a 30-second noir short film about a lost key and show me the cost."
- "Make a music video for this song with rap visuals."

PixelDojo picks a model from its catalog (Flux, Seedream, Seedance, Veo, Kling, WAN, Nano Banana, GPT Image, Seed Audio and more), renders it, and returns download links.

## Connect in 30 seconds

**Claude Code**

```bash
claude mcp add --transport http pixeldojo https://pixeldojo.ai/mcp
```

**Claude Desktop and claude.ai:** add a custom connector with the URL `https://pixeldojo.ai/mcp` and approve in your browser.

**Cursor** (`.cursor/mcp.json`)

```json
{ "mcpServers": { "pixeldojo": { "url": "https://pixeldojo.ai/mcp" } } }
```

**VS Code** (`.vscode/mcp.json`)

```json
{ "servers": { "pixeldojo": { "type": "http", "url": "https://pixeldojo.ai/mcp" } } }
```

**Windsurf** (`mcp_config.json`)

```json
{ "mcpServers": { "pixeldojo": { "serverUrl": "https://pixeldojo.ai/mcp" } } }
```

**Local (stdio) with an API key.** Create a key at https://pixeldojo.ai/api-platform/api-keys, then:

```json
{
  "mcpServers": {
    "pixeldojo": {
      "command": "npx",
      "args": ["-y", "@pixeldojo/mcp"],
      "env": { "PIXELDOJO_API_KEY": "pd_your_api_key_here" }
    }
  }
}
```

The hosted server also accepts `Authorization: Bearer pd_...`.

## Tools

| Tool | What it does |
|---|---|
| `pixeldojo_generate` | Any prompt to an image or video. Defaults to Seedream for stills; pass any model id for video and more. |
| `pixeldojo_edit` | Change existing images with a text instruction, multi-image capable. |
| `pixeldojo_character` | Consistent characters across shots from reference images. |
| `pixeldojo_storyboard` | One video shot from a scene brief. |
| `pixeldojo_upscale` | Enhance an image up to 16x or a video up to 4K. |
| `pixeldojo_caption` | Burn animated word-by-word captions onto a video with speech. |
| `pixeldojo_overlay` | Add offer or end card overlays to finished videos. |
| `pixeldojo_audio` | Generate music, speech or sound effects from a prompt. |
| `pixeldojo_effects` | List 283 one-click effects: AI Hug, Earth Zoom, photo styles and more. |
| `pixeldojo_effect` | Run one-click effects on your photos. |
| `pixeldojo_library` | Search your saved media and recent generations. |
| `pixeldojo_save` | Save a generated asset to My Media library permanently. |
| `pixeldojo_save_character` | Save a character or element to Character Studio library. |
| `pixeldojo_build_character` | Build an original AI character or influencer from traits. |
| `pixeldojo_perform` | Make a saved character dance or do a trend as a share-ready video. |
| `pixeldojo_save_workflow`, `pixeldojo_run_workflow`, `pixeldojo_list_workflows` | Save a multi-step chain once, run it by name anywhere. |
| `pixeldojo_status` | Check a long-running job by `jobId`. |
| `pixeldojo_from_url` | Extract product profile from a product page URL. Free. |
| `pixeldojo_upload` | Upload local file to 24-hour temporary URL (stdio only). |
| `pixeldojo_ad` | Marketing Studio: turn a product into a rendered video ad with voiceover. |
| `pixeldojo_brand_kit` | Brand kit from website: logo, colors, fonts, voice, tagline and selling points. |
| `pixeldojo_marketing` | Image ads, motion graphics and templates beyond video ads. |
| `pixeldojo_campaign`, `pixeldojo_campaign_status` | Product launch package: hero image, lifestyle variants and optional video. |
| `pixeldojo_film` | Make film from your script or song: multi-shot films with dialogue and soundtrack. |
| `pixeldojo_video` | Change, animate or extend an existing video clip. |
| `pixeldojo_drama` | Make a short film or trailer from an idea with dialogue and music. |
| `pixeldojo_music_video` | Make music video for a song: filmed sections cut to your track. |
| `pixeldojo_clipper` | Clip long video into shorts: turn podcasts and streams into vertical clips. |
| `pixeldojo_editor` | Edit your footage: cut your own clips into one finished video. |

The hosted server exposes 31 of these (the local version adds `pixeldojo_upload`).

## How jobs work

Generation tools wait up to 30 seconds. Fast renders return straight away. Longer ones return a `jobId` and your agent follows up with `pixeldojo_status`. Generated asset URLs expire one hour after creation, so download anything you want to keep or use `pixeldojo_save` to keep them permanently. Finished films stay in your PixelDojo library.

## Credits and auth

Renders use the credits on your PixelDojo account (plans and credit packs: https://pixeldojo.ai/pricing). Failed jobs are refunded. Hosted auth is OAuth 2.0 with browser approval, or an API key. API keys are redacted from every log.

## Links

Docs: https://pixeldojo.ai/skills · API: https://pixeldojo.ai/api-platform · llms.txt: https://pixeldojo.ai/llms.txt · Support: support@pixeldojo.ai · Privacy: https://pixeldojo.ai/privacy-policy · Terms: https://pixeldojo.ai/terms

## Telemetry

Requests send `x-pixeldojo-source: mcp/<version>` and `x-pixeldojo-skill: <tool>` headers so PixelDojo can attribute traffic. Nothing is sent beyond the API call itself.

## License

MIT
