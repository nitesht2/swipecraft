# Swipecraft

A self-hosted, in-browser editor for social media image carousels (TikTok, Instagram, Threads, LinkedIn), with optional AI copywriting and one-click PNG, ZIP and PDF export.

![Stack](https://img.shields.io/badge/stack-Next.js%2015%20%2B%20React%2019-black)
![Runtime](https://img.shields.io/badge/runtime-Bun-E5683C)
![License](https://img.shields.io/badge/license-MIT-green)

## Why it exists

Making a 7-slide carousel by hand in a design tool is slow, and most carousel generators are hosted SaaS that want an account and keep your drafts. Swipecraft runs on your own machine: no accounts, no database. Projects live in your browser's localStorage, and exports render straight from the DOM. AI is optional. Without any API key the editor and every export still work.

It started as a fork of [itchernetski/threads-carousel-claude-skill](https://github.com/itchernetski/threads-carousel-claude-skill) (MIT) and was extended into a full editor. See [Credits](#credits).

## Features

**Editing**
- Project sidebar: create, rename, duplicate, delete and mark carousels as posted. Autosaved to localStorage.
- Tabbed editor (Content, Style, Layout) with a per-slide edit panel for text, title, highlight and handle.
- Add, delete, duplicate and reorder slides. 12 slide types: hook, body, cta, quote, stats, list, checklist, process, comparison, image, emoji, number.
- Drag a slide's text block to any position on the canvas, or reset it.
- Per-slide font scale and alignment, plus a global font-size slider (0.5x to 2.0x).

**Style and layout**
- 6 formats: TikTok 9:16, Threads/Instagram 4:5, Instagram square, LinkedIn square, Story 9:16, Wide 16:9.
- 5 font pairings, 12 surfaces (including Catppuccin Mocha/Latte, Rose Pine and Nord, adapted from their MIT palettes), 11 accent colors, 8 background patterns.
- Safe-zone overlay showing where TikTok, Instagram Reels and YouTube Shorts UI covers the slide. It is never included in exports.

**Export**
- Single slide to PNG, whole carousel to a date-stamped ZIP, or to a PDF.
- "All Formats" renders the same carousel at 9:16, 4:5 and 1:1 into one ZIP.

**AI (optional, needs a key)**
- Generate 7 slides from a topic through OpenRouter (default model `x-ai/grok-4.3`) or Anthropic (`claude-sonnet-4-6`).
- A/B hook generator: three hook variants (confession, contrarian, open loop) to swap onto slide 1.
- Per-slide image generation with OpenAI `gpt-image-1`.
- Three built-in brand voices (Short-form, Professional, Builder), overridable from a local JSON file.

**Workflow**
- Stats panel: log views, saves and comments per carousel, ranked by save rate.
- Schedule to social through a local [Postiz](https://postiz.com) install (off by default).
- A zero-dependency MCP server so an AI assistant can send finished carousels into the app's Import list.
- Installable as a PWA (web manifest plus service worker). Below 900px the sidebar becomes a drawer.
- CLI scripts for generating slides, adding images and bundling exports from the terminal.

## How it fits together

```mermaid
flowchart LR
    UI["Browser editor<br/>CarouselApp.tsx<br/>(projects in localStorage)"] -->|html-to-image, jsPDF, JSZip| OUT["PNG / ZIP / PDF"]
    UI -->|topic + voice + optional user key| GEN["/api/generate<br/>/api/hooks"]
    UI -->|prompt| IMG["/api/image"]
    GEN --> LLM["OpenRouter or Anthropic"]
    IMG --> OAI["OpenAI Images"]
    UI -->|rendered PNGs| POST["/api/post<br/>(ENABLE_POSTIZ only)"] --> PZ["postiz CLI"]
    MCP["mcp/swipecraft-mcp.mjs<br/>(stdio)"] -->|JSON files| INBOX[("~/.swipecraft/inbox")]
    INBOX --> IN["/api/inbox<br/>(ENABLE_MCP_INBOX only)"] --> UI
```

API keys are resolved server-side per request: a key the user pasted into the in-app Keys panel wins, then `.env.local`, unless `BYOK_ONLY=1`, which ignores server keys entirely.

## Tech stack

| Layer | Tech |
|---|---|
| App | Next.js 15 (App Router), React 19, TypeScript |
| Styling | Tailwind CSS 4 plus inline styles in the editor |
| Rendering and export | html-to-image (PNG), jsPDF (PDF), JSZip (ZIP) |
| AI text | OpenRouter or Anthropic Messages API, plain `fetch` |
| AI images | OpenAI Images API (`gpt-image-1`) |
| Runtime | Bun (scripts use Bun; the app also builds and runs under Node) |
| Extras | Postiz CLI for scheduling, MCP (JSON-RPC over stdio) |

## Quick start

Requires [Bun](https://bun.sh). No keys are needed for the editor or exports.

```bash
git clone https://github.com/nitesht2/swipecraft.git
cd swipecraft
bun install
bun dev --port 3333
# open http://localhost:3333
```

Production build:

```bash
bun run build
bun run start -p 3333
```

To turn on AI features, copy the example env file and fill in only what you need, then restart the server:

```bash
cp .env.example .env.local
```

You can also skip `.env.local` and paste keys into the **Keys** panel in the app. Those stay in the browser's localStorage and are sent with each AI request, never stored on the server.

### What needs a key

| Action | Needs |
|---|---|
| Editing, styling, all exports, Stats panel | Nothing |
| Generate slides, A/B hooks | `OPENROUTER_API_KEY` or `ANTHROPIC_API_KEY` |
| Per-slide AI image | `OPENAI_API_KEY` |
| Schedule | `ENABLE_POSTIZ=1`, `POSTIZ_API_KEY`, the `postiz` CLI and a connected channel |
| `bun run new` (CLI generator) | `ANTHROPIC_API_KEY` in the shell environment |

## Configuration

All variables are optional. See [`.env.example`](./.env.example) for comments on each.

| Variable | Purpose |
|---|---|
| `OPENROUTER_API_KEY` | AI text via OpenRouter (tried first) |
| `OPENROUTER_MODEL` | OpenRouter model id, default `x-ai/grok-4.3` |
| `ANTHROPIC_API_KEY` | AI text via Anthropic (fallback) |
| `OPENAI_API_KEY` | Per-slide image generation |
| `BYOK_ONLY` | Ignore server keys; every request must carry the caller's own key |
| `ENABLE_POSTIZ` | Enables `/api/post`. Local only |
| `POSTIZ_API_KEY` | Postiz API key |
| `POSTIZ_BIN` | Path to the `postiz` binary if not on PATH |
| `ENABLE_MCP_INBOX` | Enables `/api/inbox`. Local only |
| `SWIPECRAFT_INBOX` | Inbox directory, default `~/.swipecraft/inbox` |
| `SWIPECRAFT_VOICES` | Path to a JSON file overriding the built-in voices |
| `NEXT_PUBLIC_BRAND_NAME` | Brand name |
| `NEXT_PUBLIC_BRAND_HANDLE` | Handle shown in the footer and on CTA slides |
| `NEXT_PUBLIC_BRAND_TAGLINE` | One-line tagline in the footer |
| `NEXT_PUBLIC_BRAND_LOGO` | Optional logo path under `public/` |
| `NEXT_PUBLIC_BRAND_SHOW_FOOTER` | Show the footer, default on |
| `NEXT_PUBLIC_BRAND_SHOW_PAGE_NUMBERS` | Show page numbers, default off |

`NEXT_PUBLIC_*` values are inlined into the client bundle at build time, so never put secrets in them. Unset brand values fall back to neutral placeholders.

### Brand voices

Pick a voice next to the Generate button, or pass `--voice=builder` to the CLI. Every voice shares the same craft rules (banned buzzwords and hedges, banned constructions, and a rule against inventing statistics). To use your own voice without committing it, point `SWIPECRAFT_VOICES` at a JSON file:

```json
{
  "shortform":    { "handle": "@yourhandle", "guide": "Who is speaking, to whom, in what register." },
  "professional": { "handle": "Your Page",   "guide": "..." },
  "builder":      { "handle": "@yourhandle", "guide": "..." }
}
```

Only `handle` and `guide` are read, server-side. A missing or malformed file logs a warning and falls back to the built-in voices.

## Hosting it for other people

- Set `BYOK_ONLY=1`. Otherwise every visitor's AI calls are billed to your keys.
- Leave `ENABLE_POSTIZ` and `ENABLE_MCP_INBOX` unset. `/api/post` publishes to your own connected social accounts and `/api/inbox` reads a directory on the host. Both return 403 by default.
- There is no per-user rate limiting. Put the app behind your host's limits or a proxy.
- With BYOK, visitors' keys pass through your server on the way to the provider, so they are trusting your instance.

## MCP server

`mcp/swipecraft-mcp.mjs` is a dependency-free MCP server (JSON-RPC over stdio) with two tools: `swipecraft_create_carousel` and `swipecraft_list_pending`. It writes carousels as JSON into the inbox directory. With `ENABLE_MCP_INBOX=1` set for the app, they show up in the sidebar's import list. Register it in your MCP client as a stdio server running `node /path/to/swipecraft/mcp/swipecraft-mcp.mjs`.

## Scripts

```bash
bun dev                     # dev server (add --port 3333 to pick a port)
bun run build               # production build
bun run start               # serve the production build
bun run new "topic"         # write 7 AI slides into src/slides.ts (Anthropic key required)
bun run new "topic" --voice=builder
bun run img <path> [name]   # copy an image into public/images/ with a safe filename
bun run pack <name>         # bundle per-slide PNG exports from ~/Downloads into a folder and zip
python3 scripts/make-icons.py   # regenerate PWA icons (needs Pillow; uses a macOS system font)
```

`bun run pack` looks in `~/Downloads` for per-slide exports named like `01-hook.png` from the last 30 seconds, moves them into `~/Downloads/<name>/`, zips the folder and reveals it in Finder. It uses `zip` and `open -R`, so it is macOS only. The in-app Export ZIP button does the same job without the script.

`src/slides.ts` holds the starter carousel and the default font, surface, accent, background and format that a new project loads with. The sample slide copy there is placeholder content.

## Project structure

```
swipecraft/
├── src/
│   ├── app/
│   │   ├── CarouselApp.tsx        # the editor: toolbar, slides, panels, export
│   │   ├── ServiceWorkerRegistrar.tsx
│   │   ├── layout.tsx             # root layout and font loading
│   │   ├── manifest.ts            # PWA web manifest
│   │   ├── page.tsx
│   │   └── api/
│   │       ├── generate/route.ts  # 7-slide generation
│   │       ├── hooks/route.ts     # A/B hook variants
│   │       ├── image/route.ts     # gpt-image-1 slide images
│   │       ├── inbox/route.ts     # MCP inbox (opt-in)
│   │       └── post/route.ts      # Postiz scheduling (opt-in)
│   ├── lib/
│   │   ├── keys.ts                # server-side key resolution, BYOK_ONLY
│   │   ├── userKeys.ts            # browser-side key storage
│   │   ├── voices.ts              # built-in voices and prompts
│   │   ├── voicesServer.ts        # SWIPECRAFT_VOICES override loader
│   │   ├── presets.ts             # fonts, surfaces, accents, formats
│   │   └── types.ts
│   ├── brand.ts                   # footer and handle, read from NEXT_PUBLIC_BRAND_*
│   └── slides.ts                  # starter carousel and style defaults
├── mcp/swipecraft-mcp.mjs         # MCP server
├── scripts/                       # new-carousel, add-image, pack, make-icons
├── public/                        # icons, service worker, sample images
├── .env.example
└── LICENSE
```

## Status and limits

- No automated tests or linter config. The project is checked with `tsc` and `next build`.
- Fonts are loaded with `next/font/google`, which downloads them at build time, so the first build needs network access.
- Analytics in the Stats panel are entered by hand. Nothing is pulled from the platforms.

## Credits

- Original rendering engine: [itchernetski/threads-carousel-claude-skill](https://github.com/itchernetski/threads-carousel-claude-skill) (MIT). The slide-rendering core, preset system and html-to-image export pipeline come from that project.
- AI generate UX inspiration: [FranciscoMoretti/carousel-generator](https://github.com/FranciscoMoretti/carousel-generator)
- Design rules: [pbakaus/impeccable](https://github.com/pbakaus/impeccable)
- Illustration style reference: [helloianneo/ian-xiaohei-illustrations](https://github.com/helloianneo/ian-xiaohei-illustrations)

## License

MIT, see [`LICENSE`](./LICENSE). Swipecraft is a derivative work of threads-carousel-claude-skill by Ilya Chernetskiy, and that copyright notice is kept in `LICENSE` alongside this project's, as MIT requires.

Built by Nitesh Thapa ([@nitesht2](https://github.com/nitesht2)).
