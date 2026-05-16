# Polaris

A browser-based AI-powered IDE with real-time collaborative editing, built with Next.js 16, Convex, and Anthropic Claude.

[![YouTube Tutorial](https://img.shields.io/badge/YouTube-Watch%20Tutorial-red?style=for-the-badge&logo=youtube)](https://youtu.be/Xf9rHPNBMyQ)
[![Next.js](https://img.shields.io/badge/Next.js-16-black?style=flat-square)](https://nextjs.org)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-3178c6?style=flat-square)](https://typescriptlang.org)
[![Convex](https://img.shields.io/badge/Convex-1.31-f97316?style=flat-square)](https://convex.dev)
[![License: MIT](https://img.shields.io/badge/License-MIT-green?style=flat-square)](LICENSE)

> **Part 1 of 2** of the [Code with Antonio](https://codewithantonio.com) tutorial series. Part 2 adds the AI agent with file-writing tools, WebContainer in-browser execution, and full GitHub integration.

---

## Contents

- [Overview](#overview)
- [Architecture](#architecture)
- [Prerequisites](#prerequisites)
- [Quick Start — Docker](#quick-start--docker)
- [Environment Variables](#environment-variables)
- [Local Development](#local-development)
- [Project Structure](#project-structure)
- [Deployment](#deployment)
- [Security Notes](#security-notes)
- [Contributing](#contributing)
- [Tutorial Chapters](#tutorial-chapters)
- [Sponsors](#sponsors)

---

## Overview

Polaris is a full-stack, cloud-hosted IDE inspired by Cursor. Users manage projects, edit code with a full-featured editor, and interact with an AI assistant that understands project context.

**Implemented (Part 1):**

| Feature | Details |
|---------|---------|
| Real-time collaborative editing | Convex reactive queries — no polling, instant cross-client sync |
| AI code suggestions | Ghost-text completions streamed from Claude or Gemini |
| Inline quick-edit (Cmd+K) | Select code + natural language instruction → streamed replacement |
| AI conversation assistant | Durable background processing via Inngest with message history |
| File system management | Full tree with create/rename/delete, tab navigation, auto-save |
| GitHub OAuth | Clerk-managed sign-in with GitHub |
| Syntax highlighting | JS/TS, CSS, HTML, JSON, Markdown, Python via CodeMirror 6 |
| Error tracking | Sentry with LLM telemetry and console capture |

**Planned (Part 2):**
WebContainer in-browser Node.js execution, terminal, AI agent that writes files, GitHub import/export, AI project generation from a prompt.

---

## Architecture

```
┌──────────────────────────────────────────────────────────────────┐
│                            Browser                               │
│    CodeMirror 6 ──── React 19 / shadcn/ui ──── xterm.js (WIP)   │
└───────────────────────────────┬──────────────────────────────────┘
                                │ HTTPS
                    ┌───────────▼───────────┐
                    │      Next.js App       │
                    │  (App Router / Node)   │
                    │                        │
                    │  /api/suggestion       │ ← streaming Claude/Gemini
                    │  /api/quick-edit       │ ← ai-sdk streamed edit
                    │  /api/messages         │ ← fires Inngest event
                    │  /api/github/*         │ ← fires Inngest event
                    │  /api/inngest          │ ← Inngest webhook (GET/POST/PUT)
                    │  /api/health           │ ← container liveness probe
                    └────┬────────┬──────────┘
                         │        │
         ┌───────────────┘        └───────────────────────┐
         │                                                 │
 ┌───────▼──────────┐                         ┌───────────▼──────────┐
 │      Convex      │                         │       Inngest         │
 │  (Real-time DB)  │◄────── HTTP mutations ──│  (Background Jobs)    │
 │                  │                         │                       │
 │  projects        │                         │  message/sent         │
 │  files           │                         │  message/cancel       │
 │  conversations   │                         │  import/github-repo   │
 │  messages        │                         │  export/github-repo   │
 └──────────────────┘                         └────┬────────────┬─────┘
                                                   │            │
                                        ┌──────────▼──┐  ┌──────▼──────┐
                                        │  Claude /   │  │   GitHub    │
                                        │  Gemini AI  │  │     API     │
                                        └─────────────┘  └─────────────┘

 Authentication:  Clerk JWT ── verified by both Next.js middleware and Convex
 Observability:   Sentry ───── client bundle + server + Edge + LLM telemetry
```

**Key design decisions:**

- **Convex over a traditional database** — Reactive queries push updates to all subscribers the moment data changes. This is the entire foundation of real-time collaborative editing without any manual websocket or polling logic.
- **Inngest for AI conversations** — Claude inference can take 20–60 seconds. HTTP routes time out. Inngest runs the job durably outside the request lifecycle, persists intermediate state to Convex, and retries on failure.
- **`output: standalone`** — Next.js standalone mode produces a self-contained `server.js` bundle. The Docker runner image contains no `node_modules` and weighs ~50 MB.
- **COOP/COEP headers** — Required for WebContainer (Part 2) to access `SharedArrayBuffer`. `Cross-Origin-Opener-Policy: same-origin` and `Cross-Origin-Embedder-Policy: credentialless` are set globally. Verify any third-party embeds are not broken by these constraints before adding them.

---

## Prerequisites

**For Docker setup:**
- Docker 24+ and Docker Compose v2

**For local development:**
- Node.js 20.9+
- npm

**External services — create accounts before starting:**

| Service | Purpose | Free tier |
|---------|---------|:---------:|
| [Clerk](https://cwa.run/clerk) | Auth + GitHub OAuth | ✅ |
| [Convex](https://cwa.run/convex) | Real-time database | ✅ |
| [Inngest](https://cwa.run/inngest) | Background jobs | ✅ |
| [Anthropic](https://console.anthropic.com) | Claude — suggestions + chat | ❌ (paid) |
| [Google AI Studio](https://aistudio.google.com) | Gemini — free alternative | ✅ |
| [Firecrawl](https://cwa.run/firecrawl) | AI web-scraping context | ✅ (optional) |
| [Sentry](https://cwa.run/sentry) | Error tracking + LLM monitoring | ✅ (optional) |

At least one AI provider (Anthropic or Google) is required.

---

## Quick Start — Docker

### 1. Clone and configure

```bash
git clone https://github.com/code-with-antonio/polaris.git
cd polaris
cp .env.example .env
```

Edit `.env` — see [Environment Variables](#environment-variables) for the full reference.

### 2. Start the app

```bash
docker compose up --build
```

The app is available at `http://localhost:3000`.

> `NEXT_PUBLIC_*` variables are inlined into the client bundle at **build time**. If you change `NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY` or `NEXT_PUBLIC_CONVEX_URL`, you must rebuild the image with `docker compose up --build`.

### 3. Start with Inngest dev server (local development)

The `dev` profile adds a local Inngest event bus with a UI dashboard:

```bash
docker compose --profile dev up --build
```

| Service | URL |
|---------|-----|
| Polaris app | http://localhost:3000 |
| Inngest dashboard | http://localhost:8288 |

In this mode, `INNGEST_EVENT_KEY` and `INNGEST_SIGNING_KEY` are not required — the local dev server runs unauthenticated.

---

## Environment Variables

Create `.env` from `.env.example`. Variables marked **build-time** must be present when the Docker image is built and cannot be changed at runtime without rebuilding.

### Clerk

| Variable | Scope | Description |
|----------|-------|-------------|
| `NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY` | **Build-time** | Public key — inlined into client bundle |
| `CLERK_SECRET_KEY` | Runtime | Server-side secret — never exposed to browser |
| `CLERK_JWT_ISSUER_DOMAIN` | Runtime | Your Clerk Frontend API domain — used by Convex to verify JWTs |

Get these from **Clerk Dashboard → API Keys**.

### Convex

| Variable | Scope | Description |
|----------|-------|-------------|
| `NEXT_PUBLIC_CONVEX_URL` | **Build-time** | Deployment URL — inlined into client bundle |
| `POLARIS_CONVEX_INTERNAL_KEY` | Runtime | Internal key for Inngest → Convex server-to-server mutations |

Get these from **Convex Dashboard → your deployment → Settings**.

### AI Providers

| Variable | Scope | Description |
|----------|-------|-------------|
| `ANTHROPIC_API_KEY` | Runtime | Claude Sonnet 4 — code suggestions, quick-edit, AI chat |
| `GOOGLE_GENERATIVE_AI_API_KEY` | Runtime | Gemini 2.0 Flash — free-tier alternative |

### Inngest

| Variable | Scope | Description |
|----------|-------|-------------|
| `INNGEST_EVENT_KEY` | Runtime | Authenticates event sends from the app to Inngest Cloud |
| `INNGEST_SIGNING_KEY` | Runtime | Verifies webhook payloads originate from Inngest |

Not required when using the Docker `dev` profile (local Inngest dev server).

### Observability (optional)

| Variable | Scope | Description |
|----------|-------|-------------|
| `SENTRY_DSN` | Runtime | Routes errors to your Sentry project |
| `SENTRY_AUTH_TOKEN` | **Build-time** | Uploads source maps for readable stack traces |
| `FIRECRAWL_API_KEY` | Runtime | Enables AI to scrape docs and web pages for context |

---

## Local Development

Three processes must run concurrently:

```bash
# 1. Convex dev backend — watches convex/ and hot-reloads schema
npx convex dev

# 2. Inngest dev server — local event bus + dashboard at :8288
npx inngest-cli@latest dev

# 3. Next.js dev server
npm run dev
```

App: `http://localhost:3000` — Inngest dashboard: `http://localhost:8288`

### Schema changes

The database schema is defined in [convex/schema.ts](convex/schema.ts). `npx convex dev` watches it and applies changes reactively — no migration files, no downtime. Convex validates schema on every mutation.

### Available scripts

```bash
npm run dev     # Next.js dev server with hot reload
npm run build   # Production build (also uploads Sentry source maps if SENTRY_AUTH_TOKEN is set)
npm run start   # Start production server (run build first)
npm run lint    # ESLint
```

---

## Project Structure

```
polaris/
├── Dockerfile
├── docker-compose.yml
├── .env.example
│
├── convex/                        # Convex backend — deployed independently via `npx convex deploy`
│   ├── schema.ts                  # Database schema: projects, files, conversations, messages
│   ├── auth.config.ts             # Clerk JWT issuer config for Convex auth verification
│   ├── auth.ts                    # Auth helper utilities
│   ├── projects.ts                # Project queries and mutations
│   ├── files.ts                   # File system queries and mutations
│   └── conversations.ts           # Conversation and message queries/mutations
│
└── src/
    ├── app/
    │   ├── api/
    │   │   ├── suggestion/        # Streaming code suggestion endpoint (Claude/Gemini)
    │   │   ├── quick-edit/        # Cmd+K inline edit — ai-sdk streamed response
    │   │   ├── messages/          # POST triggers Inngest job; /cancel cancels it
    │   │   ├── github/            # Import and export GitHub repository jobs
    │   │   ├── inngest/           # Inngest webhook handler (GET/POST/PUT)
    │   │   └── health/            # Liveness probe — returns { status: "ok" }
    │   ├── projects/[projectId]/  # IDE page — editor, file tree, AI conversation sidebar
    │   ├── layout.tsx             # Root layout with Clerk + Convex providers
    │   └── page.tsx               # Projects dashboard (home)
    │
    ├── features/
    │   ├── conversations/
    │   │   └── inngest/           # message/sent and message/cancel Inngest function handlers
    │   ├── editor/                # CodeMirror 6 setup, extensions, keybindings
    │   ├── preview/               # WebContainer integration (Part 2 — stub only)
    │   └── projects/
    │       └── inngest/           # GitHub import/export Inngest function handlers
    │
    ├── inngest/
    │   ├── client.ts              # Inngest client with Sentry middleware
    │   └── functions.ts           # Aggregated export of all registered Inngest functions
    │
    └── lib/
        ├── convex-client.ts       # HTTP client for server-to-server Convex mutations (used by Inngest)
        └── firecrawl.ts           # Firecrawl client for AI web-scraping context
```

---

## Deployment

### Docker (self-hosted)

Pass build-time vars as `--build-arg`, runtime vars via an env file:

```bash
docker build \
  --build-arg NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY="$NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY" \
  --build-arg NEXT_PUBLIC_CONVEX_URL="$NEXT_PUBLIC_CONVEX_URL" \
  --build-arg SENTRY_AUTH_TOKEN="$SENTRY_AUTH_TOKEN" \
  -t polaris:latest .

docker run -p 3000:3000 --env-file .env.production polaris:latest
```

### Vercel (recommended)

Set all environment variables in the Vercel dashboard (Project → Settings → Environment Variables), then:

```bash
vercel deploy --prod
```

After the first deploy, configure your **Inngest Cloud webhook URL** to `https://your-app.vercel.app/api/inngest` in Inngest Cloud → your app → Apps.

### Convex backend

The Convex backend is deployed independently of Next.js. Run this any time you change `convex/`:

```bash
npx convex deploy
```

This pushes your schema and functions to your Convex cloud deployment and applies any schema changes.

---

## Security Notes

- **Non-root container** — The Docker image runs as a dedicated `nextjs` system user (uid 1001) with no shell access and no write permissions outside `/app`.
- **Secrets never baked into the image** — Only `NEXT_PUBLIC_*` vars (by design) and `SENTRY_AUTH_TOKEN` (build tooling) are build args. All other secrets are injected at runtime via `--env-file` or your orchestrator's secret store.
- **COOP/COEP headers** — Required globally for WebContainer's `SharedArrayBuffer` usage (Part 2). These headers enforce strict cross-origin isolation and will block cross-origin iframes and resources that don't opt in. Audit any third-party embeds before adding them.
- **Inngest signature verification** — In production, `INNGEST_SIGNING_KEY` must be set. Inngest signs every webhook delivery; the SDK verifies the signature before executing any function.

---

## Contributing

1. Fork the repo and create a branch: `git checkout -b feat/your-feature`
2. Start the full local dev stack (see [Local Development](#local-development))
3. Lint before committing: `npm run lint`
4. Open a PR against `main`

There are no automated tests in this codebase. Manual verification against the complete dev stack (Convex + Inngest + Next.js) is required before merging.

---

## Tutorial Chapters

### Part 1 (this repo, Chapters 1–12)

| Phase | Chapter | Topic |
|-------|---------|-------|
| Foundation | 1 | Project setup, UI library, theming |
| Foundation | 2 | Clerk authentication and protected routes |
| Foundation | 3 | Convex database and real-time setup |
| Foundation | 4 | Inngest — background jobs and non-blocking UI |
| Foundation | 5 | Firecrawl — teaching AI with live documentation |
| Foundation | 6 | Sentry — error tracking and LLM monitoring |
| Foundation | 7 | Projects dashboard and landing page |
| Editor | 8 | IDE layout and resizable panes |
| Editor | 9 | File explorer — full implementation |
| Editor | 10 | Code editor and state management |
| AI | 11 | AI suggestions and quick-edit (Cmd+K) |
| AI | 12 | Conversation system |

### Part 2 (coming soon, Chapters 13–16)

| Chapter | Topic |
|---------|-------|
| 13 | AI Agent + tools (AgentKit, file write/read/delete) |
| 14 | WebContainer, terminal, and live preview |
| 15 | GitHub import and export |
| 16 | AI project generation from prompt + final polish |

---

## Sponsors

A huge thank you to the sponsors who made this tutorial possible.

| Sponsor | Category |
|---------|---------|
| [Clerk](https://cwa.run/clerk) | Authentication |
| [Convex](https://cwa.run/convex) | Real-time database |
| [Inngest](https://cwa.run/inngest) | Background jobs |
| [Firecrawl](https://cwa.run/firecrawl) | Web scraping |
| [Sentry](https://cwa.run/sentry) | Error tracking |
| [CodeRabbit](https://cwa.run/coderabbit) | AI code review |

---

## Acknowledgments

- [Cursor](https://cursor.sh) and [Orchids](https://orchids.app) — inspiration
- [shadcn/ui](https://ui.shadcn.com) — component library
- [CodeMirror](https://codemirror.net) — code editor

---

## License

MIT
