# Polaris

Browser-based collaborative IDE with multi-model AI assistance. Real-time document sync via Convex reactive subscriptions; long-running AI inference via Inngest durable background jobs.

[![Next.js](https://img.shields.io/badge/Next.js-16-black?style=flat-square)](https://nextjs.org)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-3178c6?style=flat-square)](https://typescriptlang.org)
[![Convex](https://img.shields.io/badge/Convex-1.31-f97316?style=flat-square)](https://convex.dev)
[![Node.js](https://img.shields.io/badge/Node.js-22-339933?style=flat-square)](https://nodejs.org)
[![React](https://img.shields.io/badge/React-19-61dafb?style=flat-square)](https://react.dev)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4-38bdf8?style=flat-square)](https://tailwindcss.com)
[![Clean Architecture](https://img.shields.io/badge/Architecture-Clean_Architecture-0f172a?style=flat-square)](https://8thlight.com/insights/uncle-bob/2012/08/13/the-clean-architecture.html)
[![Domain Driven Design](https://img.shields.io/badge/Design-Domain_Driven_Design-7c3aed?style=flat-square)](https://domainlanguage.com/ddd/)
[![CQRS](https://img.shields.io/badge/Pattern-CQRS-2563eb?style=flat-square)](https://martinfowler.com/bliki/CQRS.html)
[![Event Driven](https://img.shields.io/badge/Architecture-Event_Driven-f59e0b?style=flat-square)](https://aws.amazon.com/event-driven-architecture/)
[![Hexagonal Architecture](https://img.shields.io/badge/Architecture-Hexagonal-9333ea?style=flat-square)](https://alistair.cockburn.us/hexagonal-architecture/)
[![SOLID Principles](https://img.shields.io/badge/Principles-SOLID-059669?style=flat-square)](https://en.wikipedia.org/wiki/SOLID)
[![Repository Pattern](https://img.shields.io/badge/Pattern-Repository_Pattern-1d4ed8?style=flat-square)](https://martinfowler.com/eaaCatalog/repository.html)
[![Dependency Injection](https://img.shields.io/badge/Pattern-Dependency_Injection-dc2626?style=flat-square)](https://martinfowler.com/articles/injection.html)
[![Observability](https://img.shields.io/badge/Observability-OpenTelemetry-000000?style=flat-square)](https://opentelemetry.io)
[![CI/CD](https://img.shields.io/badge/DevOps-CI%2FCD-0891b2?style=flat-square)](https://github.com/features/actions)
[![Docker](https://img.shields.io/badge/Docker-Containerized-2496ed?style=flat-square)](https://docker.com)
[![Turborepo](https://img.shields.io/badge/Monorepo-Turborepo-ef4444?style=flat-square)](https://turbo.build/repo)
[![ESLint](https://img.shields.io/badge/Linting-ESLint-4b32c3?style=flat-square)](https://eslint.org)
[![Prettier](https://img.shields.io/badge/Formatting-Prettier-f7b93e?style=flat-square)](https://prettier.io)
[![License: MIT](https://img.shields.io/badge/License-MIT-green?style=flat-square)](LICENSE)


---

## Contents

- [Architecture](#architecture)
- [Design Decisions](#design-decisions)
- [Prerequisites](#prerequisites)
- [Local Development](#local-development)
- [Configuration Reference](#configuration-reference)
- [Deployment](#deployment)
- [Security Model](#security-model)
- [Known Limitations](#known-limitations)
- [Project Structure](#project-structure)
- [Contributing](#contributing)
- [License](#license)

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
                    │  /api/suggestion       │ ← SSE streaming — Claude/Gemini
                    │  /api/quick-edit       │ ← ai-sdk streamed inline edit
                    │  /api/messages         │ ← fires Inngest event; returns 202
                    │  /api/github/*         │ ← fires Inngest event; returns 202
                    │  /api/inngest          │ ← Inngest webhook (GET/POST/PUT)
                    │  /api/health           │ ← container liveness probe
                    └────┬────────┬──────────┘
                         │        │
         ┌───────────────┘        └───────────────────────┐
         │                                                 │
 ┌───────▼──────────┐                         ┌───────────▼──────────┐
 │      Convex      │◄────── HTTP mutations ──│       Inngest         │
 │  (Real-time DB)  │                         │  (Background Jobs)    │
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

 Authentication:  Clerk JWT ── verified independently by Next.js middleware and Convex
 Observability:   Sentry ───── client + server + Edge runtimes + LLM telemetry
```

### Request flows

**Real-time editor sync** — CodeMirror dispatches a transaction on every keystroke. The change handler calls a Convex mutation, which persists the delta and immediately fans it out to all subscribers on that file via reactive query re-evaluation. Latency is bounded by the Convex WebSocket connection, not polling.

**AI conversation** — `POST /api/messages` validates the request, fires a `message/sent` Inngest event, and returns 202 immediately. The Inngest function executes outside the HTTP lifecycle: it calls the AI provider, streams tokens into Convex message documents as they arrive, and writes a terminal `status` field (`done` | `error`) on completion. The client reacts to Convex subscription updates — no polling, no long-held HTTP connection.

**Code suggestions** — `GET /api/suggestion` holds an SSE connection open for the duration of inference. There is no queue; the connection is terminated by the runtime on function timeout. This path is incompatible with edge function deployment without a persistent-connection workaround.

---

## Design Decisions

**Convex over PostgreSQL + a pub/sub layer** — Reactive queries eliminate the need for a separate WebSocket or pub/sub service. Any mutation automatically triggers re-evaluation of all dependent queries and pushes the new result to subscribers. Collaborative editing is a first-class primitive, not a bolt-on. Tradeoff: Convex is a managed cloud service; the database layer is not self-hostable, and the deployment model is independent of the Next.js application.

**Inngest for AI inference** — LLM inference at typical context lengths runs 20–60 seconds, exceeding the function timeout on all major edge and serverless runtimes. Inngest provides durable execution outside the HTTP lifecycle, retries on transient AI provider errors, and cancellation via event-driven step control (`message/cancel`). Streaming SSE directly is an alternative only under a persistent Node.js process and is incompatible with serverless deployment at this latency range.

**`output: standalone` Docker image** — Next.js standalone mode traces the exact files required by the production server and bundles them into `.next/standalone`. The resulting image has no `node_modules` and weighs approximately 50 MB. Tradeoff: `public/` and `.next/static/` must be copied explicitly in the Dockerfile; serving static assets from a CDN is preferable in production to avoid hitting the Node.js server for every asset request.

**COOP/COEP headers enforced globally** — `Cross-Origin-Opener-Policy: same-origin` and `Cross-Origin-Embedder-Policy: credentialless` are set on all responses. These are a hard requirement for `SharedArrayBuffer` access in the in-browser execution runtime. Consequence: any cross-origin resource that does not include `Cross-Origin-Resource-Policy: cross-origin` or appropriate CORS headers will be blocked by the browser. Audit all third-party embeds before introducing them.

---

## Prerequisites

**Docker path:**

- Docker Engine 24+ with Compose v2 (`docker compose`, not `docker-compose`)

**Local development path:**

- Node.js 20.9+, npm

**External services:**

| Service | Purpose | Docs |
|---------|---------|------|
| Clerk | Authentication, GitHub OAuth | [clerk.com/docs](https://clerk.com/docs) |
| Convex | Real-time database | [docs.convex.dev](https://docs.convex.dev) |
| Inngest | Durable background jobs | [inngest.com/docs](https://www.inngest.com/docs) |
| Anthropic | Claude — suggestions, quick-edit, conversation | [docs.anthropic.com](https://docs.anthropic.com) |
| Google AI | Gemini 2.0 Flash — free-tier alternative to Anthropic | [ai.google.dev](https://ai.google.dev) |
| Firecrawl | Web-scraping context for AI | [firecrawl.dev/docs](https://docs.firecrawl.dev) *(optional)* |
| Sentry | Error tracking, LLM telemetry | [docs.sentry.io](https://docs.sentry.io) *(optional)* |

At least one AI provider key is required (`ANTHROPIC_API_KEY` or `GOOGLE_GENERATIVE_AI_API_KEY`).

---

## Local Development

Three processes must run concurrently:

```bash
# Terminal 1 — Convex backend (watches convex/, hot-reloads schema)
npx convex dev

# Terminal 2 — Inngest local event bus (dashboard at http://localhost:8288)
npx inngest-cli@latest dev

# Terminal 3 — Next.js
npm run dev
```

| Process | URL |
|---------|-----|
| App | http://localhost:3000 |
| Inngest dashboard | http://localhost:8288 |

**Schema changes** — the schema is defined in [convex/schema.ts](convex/schema.ts). `npx convex dev` applies schema changes reactively with no migration files. Convex validates schema on every mutation and rejects writes that violate the current schema.

### Scripts

```bash
npm run dev     # Next.js dev server with hot reload
npm run build   # Production build; uploads Sentry source maps if SENTRY_AUTH_TOKEN is set
npm run start   # Production server — requires a completed build
npm run lint    # ESLint
```

---

## Configuration Reference

Copy `.env.example` to `.env` and populate all required variables.

Variables marked **build-time** are inlined at `npm run build` (`NEXT_PUBLIC_*` convention) or consumed by build tooling. Changing them requires a full image rebuild; they cannot be updated at runtime.

### Clerk

| Variable | Scope | Description |
|----------|-------|-------------|
| `NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY` | Build-time | Public key — safe to expose; required by the browser SDK |
| `CLERK_SECRET_KEY` | Runtime | Server-side secret — must not be exposed to the client |
| `CLERK_JWT_ISSUER_DOMAIN` | Runtime | Frontend API domain used by Convex to verify Clerk JWTs |

Source: Clerk Dashboard → API Keys.

### Convex

| Variable | Scope | Description |
|----------|-------|-------------|
| `NEXT_PUBLIC_CONVEX_URL` | Build-time | Deployment URL — required by the browser Convex client |
| `POLARIS_CONVEX_INTERNAL_KEY` | Runtime | Internal key for server-to-server Convex mutations from Inngest |

Source: Convex Dashboard → your deployment → Settings.

### AI Providers

| Variable | Scope | Description |
|----------|-------|-------------|
| `ANTHROPIC_API_KEY` | Runtime | Claude Sonnet — suggestions, quick-edit, conversation |
| `GOOGLE_GENERATIVE_AI_API_KEY` | Runtime | Gemini 2.0 Flash — free-tier alternative |

### Inngest

| Variable | Scope | Description |
|----------|-------|-------------|
| `INNGEST_EVENT_KEY` | Runtime | Authenticates event sends from the application to Inngest Cloud |
| `INNGEST_SIGNING_KEY` | Runtime | Verifies HMAC signatures on all webhook deliveries from Inngest |

Not required when running the Docker `dev` profile — the local Inngest dev server runs unauthenticated.

### Observability

| Variable | Scope | Description |
|----------|-------|-------------|
| `SENTRY_DSN` | Runtime | Routes captured errors to your Sentry project |
| `SENTRY_AUTH_TOKEN` | Build-time | Authenticates source map upload during build |
| `FIRECRAWL_API_KEY` | Runtime | Enables AI to retrieve live documentation as context |

---

## Deployment

### Docker (self-hosted)

Build-time vars must be present when the image is built. Runtime secrets are injected at container start and are never baked into image layers.

```bash
docker build \
  --build-arg NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY="$NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY" \
  --build-arg NEXT_PUBLIC_CONVEX_URL="$NEXT_PUBLIC_CONVEX_URL" \
  --build-arg SENTRY_AUTH_TOKEN="$SENTRY_AUTH_TOKEN" \
  -t polaris:latest .

docker run -p 3000:3000 --env-file .env.production polaris:latest
```

**Docker Compose:**

```bash
# Production (requires INNGEST_* keys in .env)
docker compose up --build

# Development profile — includes local Inngest dev server; INNGEST_* keys not required
docker compose --profile dev up --build
```

### Vercel

All environment variables must be set in Project → Settings → Environment Variables before deploying. Build-time vars must be present in the build environment — setting them as "Preview only" will cause production builds to fail.

```bash
vercel deploy --prod
```

After the first deploy, register the Inngest webhook: Inngest Cloud → your app → Apps → set the URL to `https://<your-domain>/api/inngest`.

### Convex Backend

The Convex backend is deployed independently from the Next.js application. Run this whenever `convex/` changes:

```bash
npx convex deploy
```

---

## Security Model

**Container isolation** — the production image runs as a dedicated `nextjs` system user (uid 1001) with no interactive shell and no write access outside `/app`. Base image: `node:20-alpine`.

**Secret isolation** — only `NEXT_PUBLIC_*` variables (browser-required by design) and `SENTRY_AUTH_TOKEN` (build tooling) are Docker build arguments. All other secrets are runtime-injected and are absent from every image layer.

**JWT verification** — Clerk issues a signed JWT on authentication. Next.js middleware validates the JWT on every request to protected routes. Convex independently re-validates the JWT on every mutation and query using the configured issuer domain — the database layer does not trust the application layer's session state.

**Inngest signature verification** — every webhook delivery from Inngest Cloud is HMAC-signed with `INNGEST_SIGNING_KEY`. The SDK verifies the signature before executing any function body. This check must not be disabled or bypassed in production.

**Cross-origin isolation** — `Cross-Origin-Opener-Policy: same-origin` and `Cross-Origin-Embedder-Policy: credentialless` are applied globally. Any cross-origin resource loaded without `Cross-Origin-Resource-Policy: cross-origin` or appropriate CORS headers will be blocked. This is a security boundary, not a misconfiguration — do not relax it without understanding the implications for `SharedArrayBuffer` isolation.

---

## Project Structure

```
polaris/
├── Dockerfile
├── docker-compose.yml
├── .env.example
│
├── convex/                        # Convex backend — deployed via `npx convex deploy`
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
    │   │   ├── suggestion/        # SSE streaming — code completions (Claude/Gemini)
    │   │   ├── quick-edit/        # Cmd+K inline edit via ai-sdk streamed response
    │   │   ├── messages/          # POST enqueues Inngest job; /cancel terminates it
    │   │   ├── github/            # GitHub import/export job triggers
    │   │   ├── inngest/           # Inngest webhook handler (GET/POST/PUT)
    │   │   └── health/            # Liveness probe → { status: "ok" }
    │   ├── projects/[projectId]/  # IDE route — editor, file tree, AI sidebar
    │   ├── layout.tsx             # Root layout — Clerk + Convex providers
    │   └── page.tsx               # Projects dashboard
    │
    ├── features/
    │   ├── conversations/
    │   │   └── inngest/           # message/sent and message/cancel Inngest handlers
    │   ├── editor/                # CodeMirror 6 extensions and keybindings
    │   ├── preview/               # WebContainer integration (stub — not yet implemented)
    │   └── projects/
    │       └── inngest/           # GitHub import/export Inngest handlers
    │
    ├── inngest/
    │   ├── client.ts              # Inngest client with Sentry middleware
    │   └── functions.ts           # Aggregated Inngest function registry
    │
    └── lib/
        ├── convex-client.ts       # HTTP client for Inngest → Convex server-to-server mutations
        └── firecrawl.ts           # Firecrawl client for AI web-scraping context
```

---

## Contributing

**Branch naming:** branch from `main`. Use conventional commit prefixes: `feat:`, `fix:`, `chore:`, `refactor:`, `docs:`.

**Before opening a PR:**

```bash
npm run lint    # must pass with zero errors
npx convex dev  # schema must apply cleanly; no TypeScript errors in convex/
```

**PR description must include:**

- The problem being solved and the solution chosen, including alternatives considered and why they were rejected
- Any new environment variables or external service dependencies
- Explicit callout of any changes to security-sensitive paths: auth middleware, JWT handling, Inngest signature verification, COOP/COEP headers, or Convex internal key usage

There is currently no automated test suite. Until one is in place, manual end-to-end verification against the full local dev stack (Convex + Inngest + Next.js) is required before merge.

---

## License

MIT

---

## Acknowledgments

Inspired by [Cursor](https://cursor.sh) and [Orchids](https://orchids.app). Built with [shadcn/ui](https://ui.shadcn.com) and [CodeMirror](https://codemirror.net).
