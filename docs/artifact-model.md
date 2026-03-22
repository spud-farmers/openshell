# Artifact Model

> Artifacts are the core value unit of OpenShell. They are persistent, schedulable, shareable UI components connected to the agent that created them.

---

## What is an Artifact?

An artifact is a **living dashboard component** — not a chat message, not a static page. It has:

- A **stable URL** that never changes, even as content updates
- A **connected agent** (the OpenClaw skill that created and maintains it)
- An **update schedule** (cron expression or trigger-based)
- **Versioned history** (every refresh creates a snapshot)
- **Domain context** (which domain thread it belongs to)

---

## Artifact Lifecycle

```mermaid
stateDiagram-v2
    [*] --> Creating: User requests in thread
    Creating --> Active: Agent renders + persists component
    Active --> Refreshing: Cron trigger OR user request
    Refreshing --> Active: Fresh data rendered
    Active --> Archived: User dismisses / domain thread closed
    Archived --> Active: User restores
    Active --> Shared: User copies share URL
    Shared --> Active: (still updatable)
```

---

## Data Schema

```mermaid
erDiagram
    ARTIFACT {
        string id PK "ULID"
        string url UK "stable public URL"
        string domain "shopping | travel | ..."
        string thread_id FK
        string skill_id "OpenClaw skill that owns this"
        string component_type "ShoppingDashboard | TripDashboard | ..."
        json component_props "current rendered props"
        json agent_context "skill context for refresh"
        string cron_schedule "e.g. 0 * * * * (hourly)"
        timestamp last_refreshed_at
        timestamp next_refresh_at
        timestamp created_at
        boolean is_shared
        string version "current version id"
    }

    ARTIFACT_VERSION {
        string id PK
        string artifact_id FK
        json component_props "snapshot of props at this version"
        timestamp created_at
        string refresh_trigger "cron | user | agent"
    }

    DOMAIN_THREAD {
        string id PK
        string domain
        string title
        timestamp created_at
        timestamp last_active_at
    }

    ARTIFACT ||--o{ ARTIFACT_VERSION : "has versions"
    DOMAIN_THREAD ||--o{ ARTIFACT : "contains"
```

---

## Component Types (Prototype)

### Shopping Domain

| Component | Description | Refresh Schedule |
|-----------|-------------|------------------|
| `ItemSearchDashboard` | Live search results for a query | On-demand |
| `PriceTracker` | Price history + current price for tracked items | Every 4h |
| `Wishlist` | Curated list with availability + price alerts | Every 1h |
| `DealAlert` | Active deals matching user preferences | Every 2h |

### Travel Domain

| Component | Description | Refresh Schedule |
|-----------|-------------|------------------|
| `TripDashboard` | Full trip overview (flights, hotels, activities) | Daily |
| `FlightTracker` | Price history + alerts for a route | Every 6h |
| `ItineraryView` | Day-by-day trip plan, editable | On-demand |
| `PriceAlert` | Threshold alerts for flights/hotels | Every 4h |

---

## Artifact URL Structure

```
https://openshell.ai/a/{artifact_id}

Examples:
  https://openshell.ai/a/01HZ4K9Y7PBFJ3X5QR6NMDWCVE  ← ShoppingDashboard
  https://openshell.ai/a/01HZ5M2A8QCGK4Y6PS7ONEVDWF  ← TripDashboard
```

- ULIDs used for IDs (sortable, collision-resistant)
- URL is assigned at creation and **never changes**
- Public by default, can be restricted to authenticated users
- Embed-ready (iFrame + web component variants planned)

---

## Agent Binding

Each artifact stores the OpenClaw context needed to refresh it:

```json
{
  "skill_id": "shopping/price-tracker",
  "skill_version": "1.2.0",
  "agent_context": {
    "items": [
      { "name": "Nike Air Force 1", "url": "https://...", "target_price": 80 },
      { "name": "Adidas Ultraboost 22", "asin": "B09...", "target_price": 120 }
    ],
    "user_preferences": {
      "size": "10.5",
      "currency": "USD"
    }
  }
}
```

The scheduler passes this context back to OpenClaw at refresh time. No user input required.

---

## Cron Scheduling

```mermaid
graph LR
    ArtifactStore["Artifact Store\n(next_refresh_at indexed)"]
    Scheduler["Scheduler\n(polls every minute)"]
    Queue["Refresh Queue\n(BullMQ)"]
    Worker["Refresh Worker"]
    Agent["OpenClaw Agent"]
    Store2["Artifact Store\n(write updated props)"]

    Scheduler -->|"SELECT where next_refresh_at <= NOW()"| ArtifactStore
    ArtifactStore -->|"due artifacts"| Scheduler
    Scheduler -->|"enqueue"| Queue
    Queue -->|"job"| Worker
    Worker -->|"refresh(artifact_id, context)"| Agent
    Agent -->|"new component_props"| Worker
    Worker -->|"UPDATE + new version"| Store2
```

Key rules:
- Schedules are stored per-artifact, not globally
- Users can override frequency ("check every 30 minutes")
- Refreshes are idempotent — same URL, new version snapshot
- Failed refreshes retry with backoff, never break the URL

---

## Self-Learning Loop

Artifacts improve over time by feeding back into agent memory:

```mermaid
graph TD
    Artifact["Artifact Refreshes"]
    Memory["OpenClaw Memory\n(cross-session)"]
    Skills["Skills\n(improve over time)"]
    Future["Future Artifacts\n(smarter, more personalized)"]

    Artifact -->|"price drop detected → log preference signal"| Memory
    Artifact -->|"user edits itinerary → log preference"| Memory
    Memory -->|"inform skill behavior"| Skills
    Skills -->|"better defaults, fewer questions"| Future
```

This is the self-learning flywheel: every artifact interaction teaches the agent something about the user's preferences.
