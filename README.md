# OpenShell

> The open-source AI shell that gives OpenClaw a face — with persistent domain artifacts, threaded conversations, and living dashboards.

**Status:** Technical prototype planning phase

## What is OpenShell?

OpenShell is a consumer-friendly layer on top of OpenClaw. Instead of configuring bots in Discord or spinning up VMs, users get a web dashboard with:

- **Domain threads** — dedicated spaces for Shopping, Travel, and other life domains
- **Persistent artifacts** — living UI components (dashboards, trip planners, wishlists) that update over time via cron/agent triggers
- **Shareable URLs** — every artifact has a stable URL, connected to the agent that created it
- **Conversational entry point** — chat to create and update artifacts; artifacts are the output that persists

The core insight: **the artifact is the thing**, not the conversation. Chat is input. Artifacts are the persistent value.

## Docs

| Document | Description |
|----------|-------------|
| [Architecture](./docs/architecture.md) | System architecture and component diagram |
| [Artifact Model](./docs/artifact-model.md) | How artifacts are created, stored, updated, and scheduled |
| [Domain Model](./docs/domain-model.md) | Domain → artifact hierarchy (Shopping, Travel) |
| [Prototype Scope](./docs/prototype-scope.md) | What we're building in the technical prototype |
| [Tech Stack](./docs/tech-stack.md) | Technology choices and rationale |
| [Open Questions](./docs/open-questions.md) | Risks, unknowns, and decisions needed |

## Core Principles

1. **Artifacts over chat** — Conversations are ephemeral; artifacts are permanent, scheduled, and shareable
2. **OpenClaw underneath** — All agent power comes from OpenClaw; OpenShell is a UI and orchestration layer
3. **Persistent by default** — Every generated component saves to a stable URL and stays connected to the agent
4. **Consumer-accessible** — No Discord, no VM, no technical setup required
5. **Self-learning** — Artifacts improve over time via agent memory and skill recording

## Prototype Domains (v0)

- 🛍️ **Shopping** — Item search dashboards, price trackers, wishlists
- ✈️ **Travel** — Trip dashboards, itineraries, price alerts
