# Prototype Scope

> What we're building in the technical prototype. Everything else is future scope.

---

## Goal

Prove that the core loop works:

> **User chats in a domain thread → agent creates a persistent artifact with a stable URL → artifact updates automatically via cron → user can share the URL and see live data**

That's it. If that works end-to-end, the prototype is a success.

---

## In Scope

### Domains
- 🛍️ **Shopping** — 2 artifact types: `PriceTracker`, `ItemSearchDashboard`
- ✈️ **Travel** — 2 artifact types: `TripDashboard`, `FlightTracker`

### Core Features
- [ ] Web dashboard with domain nav (Shopping, Travel)
- [ ] Thread view with chat interface (streaming text)
- [ ] Artifact creation from chat — agent generates component, persists to stable URL
- [ ] Artifact card rendered inline in thread
- [ ] Artifact standalone view at `/a/{id}`
- [ ] Shareable URL (copy link)
- [ ] Artifact refresh via cron (at least 1 artifact type)
- [ ] Agent refresh from stored context (no user re-prompting)
- [ ] Basic auth (email + password, no OAuth for prototype)

### OpenClaw Integration
- [ ] OpenClaw as agent backend
- [ ] Shopping skill (price fetch via MCP)
- [ ] Travel skill (flight search via MCP)
- [ ] Cross-session memory (preferences persist across threads)

---

## Out of Scope (Prototype)

| Feature | Why deferred |
|---------|-------------|
| Mobile app | App Store browser restrictions; validate web first |
| Voice I/O | Adds complexity; not core to artifact thesis |
| Skill recorder | Valuable but separate product surface |
| BYOM (bring your own model) | Use Anthropic for prototype simplicity |
| OAuth / social login | Not needed to prove core loop |
| More than 2 domains | Validate pattern with 2 before expanding |
| Collaboration / multi-user | Single user for prototype |
| Embedding / iFrame artifacts | Post-validation feature |
| Browser extension | Separate distribution problem |
| Native mobile app | Post-web validation |

---

## Success Criteria

The prototype is successful if:

1. A non-technical user can open the web dashboard, type a shopping request, and get a live artifact with a shareable URL — in under 2 minutes
2. That artifact updates automatically (price changes within 4h without user action)
3. A travel request produces a trip dashboard with real flight data
4. The artifact URL works when shared to someone not logged in (public artifacts)
5. Chat + artifact rendering don't break each other (streaming isolation works)

---

## Prototype Timeline (estimate)

```mermaid
gantt
    title OpenShell Technical Prototype
    dateFormat  YYYY-MM-DD
    section Foundation
    Repo + infra setup          :done, 2026-03-22, 1d
    Architecture docs           :done, 2026-03-22, 1d
    section Core
    OpenShell API (Bun + Hono)  :2026-03-23, 3d
    Dashboard + thread UI       :2026-03-23, 4d
    OpenClaw integration        :2026-03-24, 3d
    section Artifacts
    Artifact store + URLs       :2026-03-26, 2d
    Component renderer          :2026-03-26, 3d
    Shopping skill + MCP        :2026-03-27, 3d
    section Cron + Refresh
    Scheduler (BullMQ)          :2026-03-28, 2d
    Refresh worker              :2026-03-29, 2d
    section Travel
    Travel skill + MCP          :2026-03-30, 3d
    TripDashboard component     :2026-03-31, 2d
    section Polish
    Auth + sharing              :2026-04-01, 2d
    End-to-end test + fixes     :2026-04-02, 2d
    Demo-ready                  :milestone, 2026-04-04, 0d
```

---

## Build Order (dependency-safe)

1. **OpenShell API** — Bun + Hono, basic REST + WebSocket
2. **Artifact store** — Postgres schema, URL generation
3. **Dashboard UI** — Next.js, domain nav, thread list
4. **Chat + streaming** — AI SDK, text streaming to thread (no gen-UI yet)
5. **OpenClaw integration** — wire agent calls to OpenClaw API
6. **Shopping skill** — price fetch MCP, `PriceTracker` component
7. **Artifact rendering** — component props → React component in thread + standalone
8. **Cron scheduler** — BullMQ, refresh workers for `PriceTracker`
9. **Travel skill** — flight search MCP, `TripDashboard` component
10. **Auth + sharing** — email/password, public artifact URLs

Each step is independently testable. Don't skip ahead.
