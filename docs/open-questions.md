# Open Questions & Risks

Decisions we need to make before or during the prototype build.

---

## 🔴 High Priority (blocking or high-risk)

### 1. OpenClaw API surface
**Question:** Does OpenClaw expose a clean REST/WebSocket API for external callers, or does OpenShell need to run as an OpenClaw skill/plugin?

**Why it matters:** If OpenClaw doesn't have an external API, OpenShell may need to be built as a fork or embedded skill rather than a separate service. This changes the entire architecture.

**Options:**
- A) OpenClaw exposes HTTP API → OpenShell is a separate web app (preferred)
- B) OpenShell runs as an OpenClaw skill with a web surface
- C) Fork OpenClaw, modify to expose API

**Decision needed from:** Jon / architecture review

---

### 2. Streaming isolation (chat + artifact)
**Question:** How do we prevent gen-UI component rendering from breaking the chat stream?

**Why it matters:** Meeting notes flagged this as currently broken. It's the core technical risk.

**Proposed solution:** 
- Stream chat text normally via AI SDK `streamText`
- Trigger artifact creation as a **separate agent call** that returns JSON
- Render artifact card as a non-streaming UI element
- Never mix chat tokens and component props in the same stream

**Risk:** This may feel less "magical" than fully-streamed gen-UI, but it's reliable.

**Needs:** Proof-of-concept before committing to this approach.

---

### 3. OpenClaw memory API
**Question:** Can OpenShell read/write OpenClaw memory programmatically to store artifact context and user preferences?

**Why it matters:** The self-learning loop requires writing back to agent memory after artifact interactions.

**Needs:** Confirm OpenClaw memory API is accessible externally.

---

## 🟡 Medium Priority (important but not immediately blocking)

### 4. MCP tool availability
**Question:** Which MCP servers exist or need to be built for Shopping and Travel?

| Tool needed | Exists? | Notes |
|-------------|---------|-------|
| Product search | Partial | OpenShop has some retailer adapters |
| Price history | No | CamelCamelCamel API or similar needed |
| Amazon product | Yes | From OpenShop MCP work |
| Flight search | No | Needs build (Amadeus API, Google Flights scrape) |
| Hotel search | No | Needs build (Booking.com API) |

**Risk:** If MCP tools don't exist, prototype needs to build them. This adds 1-2 weeks.

---

### 5. Artifact URL hosting
**Question:** Where do artifact standalone views live? Same Next.js app or separate subdomain?

**Options:**
- A) `openshell.ai/a/{id}` — same app, simpler
- B) `artifacts.openshell.ai/{id}` — separate subdomain, cleaner for embedding

**Recommendation:** Option A for prototype. Revisit for production.

---

### 6. Public vs. authenticated artifacts
**Question:** Are artifacts public by default (shareable without login) or private by default?

**Recommendation:** Public by default for prototype — simplest, and enables the sharing use case immediately. Add privacy controls post-validation.

---

### 7. Component registry
**Question:** Do we use OpenComponents as the component runtime, or build a simpler local registry for the prototype?

**Recommendation:** Local registry for prototype (component type → React component map). OpenComponents is the right long-term target but adds operational complexity.

---

## 🟢 Lower Priority (post-prototype)

### 8. BYOM (Bring Your Own Model)
Users should eventually be able to bring their own API keys. Not needed for prototype — we control the model.

### 9. Mobile / App Store strategy
Meeting notes flagged Apple App Store browser policies as a major risk. Desktop web first, validate, then decide on mobile approach (PWA vs. native vs. skip).

### 10. Skill recorder
The "hidden value" feature from meeting notes — record browser sessions for skill creation. Powerful, but a separate product surface. Post-prototype.

### 11. Multi-user / collaboration
Single user for prototype. Shared artifacts (read-only via URL) are enough to prove the sharing thesis.

---

## Decision Log

| Date | Decision | Rationale |
|------|----------|-----------|
| 2026-03-22 | Prototype scope: 2 domains (Shopping + Travel) | Validate pattern before expanding |
| 2026-03-22 | Artifacts are first-class entities, not chat messages | Core thesis — ephemeral chat vs. persistent artifacts |
| 2026-03-22 | Streaming: separate chat and artifact creation calls | Avoids known breakage with mixed streams |
| 2026-03-22 | OpenComponents deferred to post-prototype | Local component registry is simpler and sufficient |
| 2026-03-22 | Public artifacts by default | Enables sharing use case immediately |
