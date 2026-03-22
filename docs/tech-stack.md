# Tech Stack

## Overview

```mermaid
graph TB
    subgraph Frontend["Frontend"]
        Next["Next.js 15\n(App Router)"]
        React["React 19\n(Server + Client components)"]
        AISDK["AI SDK (Vercel)\n(streaming)"]
        Tailwind["Tailwind CSS"]
    end

    subgraph Backend["OpenShell Backend"]
        Bun["Bun runtime"]
        Hono["Hono\n(REST + WebSocket API)"]
        BullMQ["BullMQ\n(job queue + scheduler)"]
        Redis["Redis\n(BullMQ backend)"]
    end

    subgraph Data["Data"]
        Postgres["Postgres\n(artifacts, threads, users)"]
        Drizzle["Drizzle ORM"]
        S3["S3 / R2\n(artifact snapshots)"]
    end

    subgraph Agent["Agent Layer"]
        OpenClaw["OpenClaw\n(agent runtime)"]
        MCP["MCP servers\n(shopping, travel tools)"]
        Claude["Anthropic Claude\n(prototype model)"]
    end

    subgraph Infra["Infrastructure"]
        Railway["Railway\n(Postgres, Redis, app deploy)"]
        Vercel["Vercel\n(Next.js frontend)"]
    end

    Next --> Hono
    Next --> AISDK
    Hono --> Drizzle
    Hono --> BullMQ
    Drizzle --> Postgres
    BullMQ --> Redis
    BullMQ --> OpenClaw
    Hono --> OpenClaw
    OpenClaw --> MCP
    OpenClaw --> Claude
    Postgres --> Railway
    Redis --> Railway
    Next --> Vercel
```

---

## Stack Decisions

### Frontend: Next.js 15 + AI SDK

**Why Next.js:** App Router gives us server components for fast artifact views and client components for interactive chat. Vercel AI SDK handles streaming without us building our own SSE layer.

**Why AI SDK:** Solves the streaming isolation problem. We use `streamText` for chat and a separate `generateObject` call for artifact creation — they don't share the same stream, so no interference.

### Backend: Bun + Hono

**Why Bun:** Consistent with the workspace standard (AGENTS.md). Fast, TypeScript-native, compatible with Node.

**Why Hono:** Lightweight, fast, Bun-compatible, great WebSocket support. We don't need the weight of Fastify or Express.

### Database: Postgres + Drizzle

**Why Postgres:** Artifacts need proper relational storage (versions, threads, schedules). SQLite works for local dev but Railway Postgres is the target.

**Why Drizzle:** Consistent with workspace standard. Type-safe, Bun-compatible, minimal overhead.

### Queue: BullMQ + Redis

**Why BullMQ:** Artifact refresh scheduling requires a proper job queue with:
- Delayed/scheduled jobs (cron-style)
- Retry with backoff
- Job visibility and monitoring
- Concurrency control

node-cron is too lightweight for production use. BullMQ is the right tool.

### Agent: OpenClaw

**Why OpenClaw:** It's the whole point. We don't build an agent — we build a UI layer on top of OpenClaw. All skill execution, memory, and tool use lives there.

### Model: Anthropic Claude (prototype)

**Why Anthropic for prototype:** Simplest integration, best quality for complex artifact generation. BYOM support is a post-prototype feature.

### Infrastructure: Railway + Vercel

**Why Railway:** Already in use for OpenShop. Postgres + Redis + deployment in one place.

**Why Vercel:** Next.js is best deployed on Vercel for edge functions + ISR for artifact views.

---

## Artifact Rendering: OpenComponents

[OpenComponents](https://opencomponents.github.io/) is the runtime for rendering gen-UI components as isolated, versioned, shareable components.

For the prototype, we may start with a simpler approach:
- Agent returns structured JSON (component type + props)
- Frontend renders a React component from a local registry
- This avoids the OpenComponents registry complexity in v0

OpenComponents is the target architecture for sharing and embedding, but is not required to prove the core loop.

---

## File Structure (planned)

```
openshell/
├── apps/
│   ├── web/                    # Next.js frontend
│   │   ├── app/
│   │   │   ├── dashboard/
│   │   │   ├── shopping/
│   │   │   ├── travel/
│   │   │   └── a/[id]/         # Artifact standalone view
│   │   └── components/
│   │       └── artifacts/      # Artifact React components
│   └── api/                    # Bun + Hono backend
│       ├── routes/
│       ├── workers/            # BullMQ refresh workers
│       └── lib/
│           └── openclaw/       # OpenClaw client
├── packages/
│   ├── db/                     # Drizzle schema + migrations
│   └── types/                  # Shared TypeScript types
└── docs/                       # This directory
```

---

## Environment Variables (prototype)

```env
# OpenClaw
OPENCLAW_API_URL=http://localhost:3000
OPENCLAW_API_KEY=...

# Database
DATABASE_URL=postgres://...

# Redis
REDIS_URL=redis://...

# Auth
JWT_SECRET=...

# Model (prototype)
ANTHROPIC_API_KEY=...

# Storage (optional for prototype)
S3_BUCKET=...
S3_REGION=...
```
