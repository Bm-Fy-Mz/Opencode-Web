## Opencode web interface — LLM Wiki Personal Knowledge Base

A local-first web chat interface that puts an AI assistant (powered by [opencode](https://opencode.ai)) directly on top of your personal Markdown wiki. Ask questions, run deep research, ingest new sources, and generate reports/slide decks — all grounded in your own knowledge base, with source citations, and with **zero third-party dependencies** (Python stdlib only, no build step, no database).

### Introduction

This codebase provides a self-hosted web application that turns a personal Markdown knowledge base into an interactive, citation-grade AI assistant. It offers a browser chat UI (single-page app) backed by a lightweight HTTP/SSE proxy that bridges the browser and an [opencode](https://opencode.ai) server — the app itself performs no model calls; all reasoning, tool use, and session state are handled by opencode against the wiki directory. Core functions include live-streamed chat with thinking/tool-call rendering, wiki search and deep research, source ingestion (PDF/DOCX/PPTX/XLSX/MD upload with server-side text extraction), one-click quick actions, artifact generation (PDF reports, PPTX decks, optional Gmail delivery via skills), persistent sessions that survive reloads, per-tab event fan-out, branding placeholders, and optional HTTP Basic Auth. The deployment stack is deliberately minimal: a single Python ≥ 3.8 process built only on the standard library (`server.py`) serving a framework-free vanilla HTML/CSS/JS front end, an opencode server as the agent runtime with any OpenAI-compatible LLM provider behind it, opencode's SQLite for conversation history, and a `config.json`/`.env` pair for configuration — so the whole system deploys with one folder and `./run.sh`, runs entirely on your machine or LAN, and has no build step, container, or external database requirement.

Through the web interface you work directly with opencode's own capabilities — everything the CLI can do is driven from the browser:

- **Model selection** — pick any provider/model loaded in opencode from the in-app model picker (`/api/models`); the chosen model applies per chat and shows on each reply.
- **Agent selection** — switch between opencode's primary agents (`build`, `plan`, or custom agents) via the agent picker (`/api/agents`).
- **Context awareness** — a live context-window pill shows tokens used vs. the model's limit per session, with warn/critical coloring as you approach the cap.
- **Persistent sessions & history** — chats are real opencode sessions; reload the page and the full conversation (thinking, tool calls, attachments) is restored from opencode's session store (`/api/history`).
- **Streaming reasoning & tool calling** — thinking blocks and every tool call (built-ins like `read`, `grep`, `glob`, `write`, `bash`, `task`) stream live with inputs/outputs; thinking and tool-call rendering can be toggled, and a Stop button aborts a run mid-flight (`/api/abort`).
- **Skill calling** — installed opencode skills (`pptx`, `pdf-creator`, `table-creator`, `mermaid`, `gmail-email-sender`, …) are invoked by name in a prompt or one-click from the quick-action tiles; their scripts run under opencode's permission system.
- **Subagents** — the `task` tool delegates work to specialized subagents; their launches and results render as collapsible blocks.
- **Internet/web search** — when the wiki can't answer, the agent falls back to the `webfetch` tool to research the public web, citing fetched URLs alongside wiki sources.
- **File attachments** — uploads (PDF/DOCX/PPTX/XLSX/MD/images) are extracted server-side and injected into the session as opencode file parts.
- **MCP tools** — any MCP servers configured in opencode (e.g. web search, email) become available to the agent exactly as in the CLI.

### Why

A personal knowledge base is only useful if you can *ask it questions*. This app turns a folder of interlinked Markdown notes (a "SecondBrain" wiki) into a conversational, cited, research-grade assistant — self-hosted, private, and trivial to move between machines.

### What you get

- **Chat UI over your wiki** — live-streamed thinking, tool calls, and Markdown answers; sessions are real opencode sessions that survive page reloads.
- **Citation-grade answers** — the agent reads `wiki/index.md`, greps the vault, follows `[[wikilinks]]`, and answers with clickable `(source: page.md)` citations that open a page preview drawer.
- **Quick actions** — search the wiki, deep research, ingest a new source, build a PowerPoint, draw a Mermaid diagram — one click from the composer.
- **File attachments** — upload PDF/DOCX/PPTX/XLSX/MD; text is extracted server-side and passed to the agent as file parts.
- **Artifact generation** — PDF reports, PPTX decks, and optional Gmail delivery via opencode skills; artifacts land in an `output/` folder and appear as download links.
- **Portable & branded** — one folder, one `config.json`, logo/slogan placeholders, optional HTTP Basic Auth.

### Architecture

The app is a thin **proxy + renderer** — all agent work is done by opencode; the app never touches model APIs itself.


![Opencode Web Interface](opencode-web.png)

##
![Architecture workflow](Opencode-mcp-architecture.png)


The numbered request flow:

1. **Browser → app** — HTTP JSON REST: chat, upload, history, settings.
2. **App → browser** — SSE `/api/events`, filtered per browser tab (`client_id → session_id` fan-out via Registry + EventBus).
3. **App → opencode** — REST `/session` + `/prompt_async` with `directory=wiki_dir`, so one opencode server can be shared across projects.
4. **opencode → LLM provider** — inference and tool-call decisions over any OpenAI-compatible API.
5. **opencode executes tools** — built-ins (`read`, `grep`, `glob`, `write`, `bash`, `skill`, `task`) against the wiki repo and `uploads/`/`output/`, plus optional MCP servers (web search, email).
6. **opencode → app** — `/event` SSE (message-part deltas, reasoning, tool blocks) rendered live by the SPA.

Key invariants: the browser never contacts opencode directly (no CORS, opencode stays on loopback, one auth gate fronts UI+API); the app is stateless (conversation history lives in opencode's SQLite); a single stdlib-only process handles everything.

### Quick start

```bash
cd llm-wiki-web
cp config.example.json config.json   # set wiki_dir to your wiki repo
./run.sh                             # loads .env, starts server.py
# open http://localhost:8080
```

Requirements: Python ≥ 3.8, `opencode` installed and authenticated (`opencode providers`), and a wiki repo containing `wiki/`. The app auto-starts `opencode serve` in the wiki directory (or connects to an existing server via `opencode_url`).

## Repository layout

```
llm-wiki-web/          the application (server.py + web/ SPA + branding + config)
opencode-mcp-architecture.md   component, protocol, and tool-calling architecture
opencode-web-deploy.md         design / deployment / operations guide
uploads/, reports/             sample uploads and generated artifacts
```

### Configuration

Everything is optional — sensible defaults apply. Key knobs in `config.json` (each overridable by env vars, `WIKI_UI_*` prefix): `wiki_dir`, `host`, `port`, `opencode_url`, `auto_start`, `model`, `agent`, `app_user`/`app_password`, `branding.*`, `system_prompt`. Secrets (e.g. `GMAIL_ADDRESS`, `GMAIL_APP_PASSWORD`) go in a private `.env` next to `server.py`. See [`llm-wiki-web/README.md`](llm-wiki-web/README.md) for the full table and [`opencode-mcp-architecture.md`](opencode-mcp-architecture.md) for the deep dive.

### Security notes

- Defaults bind to all interfaces for LAN use; set `"host": "127.0.0.1"` for local-only, or enable Basic Auth to expose it.
- Agent is prompted read-only against the wiki; opencode's own permission system is the final control.
- Artifacts and uploads are served only from their configured directories; no path traversal.
- Model credentials live only in opencode's config — never in the browser.

### License

MIT (add a LICENSE file to taste).

