# OpenShell — System Architecture

## Overview

OpenShell is a **thin web layer on top of OpenClaw**. The agent runtime, skills, memory, and tool execution all live in OpenClaw. OpenShell provides:

- A consumer-accessible web dashboard (no Discord, no VM)
- Domain-threaded conversation UI
- Artifact rendering and persistence
- Cron scheduling for artifact updates
- Shareable artifact URLs

---

## High-Level System Diagram

```mermaid
graph TB
    subgraph Client["Client (Browser / Mobile Web)"]
        Dashboard["🏠 Dashboard\n(Domain overview)"]
        Thread["💬 Domain Thread\n(Chat + Artifacts)"]
        ArtifactView["📊 Artifact View\n(Shareable URL)"]
    end

    subgraph OpenShell["OpenShell Backend"]
        API["REST / WebSocket API"]
        ArtifactStore["Artifact Store\n(Postgres + URLs)"]
        Scheduler["Cron Scheduler\n(Artifact refresh jobs)"]
        ComponentRenderer["Component Renderer\n(OpenComponents runtime)"]
    end

    subgraph OpenClaw["OpenClaw (Agent Runtime)"]
        AgentCore["Agent Core\n(Claude / local model)"]
        Skills["Skills\n(Shopping, Travel, etc.)"]
        Memory["Persistent Memory\n(cross-domain, cross-session)"]
        MCP["MCP Tool Servers\n(web, search, retailer APIs)"]
    end

    subgraph External["External Services"]
        ModelProvider["Model Providers\n(Anthropic, OpenAI, local)"]
        RetailerAPIs["Retailer APIs\n(Amazon, etc.)"]
        TravelAPIs["Travel APIs\n(flights, hotels)"]
        Storage["File Storage\n(S3 / local)"]
    end

    Dashboard -->|"select domain"| Thread
    Thread -->|"open artifact"| ArtifactView
    Thread <-->|"WebSocket stream"| API
    ArtifactView <-->|"fetch / update"| API

    API <-->|"agent requests"| AgentCore
    API <-->|"read/write"| ArtifactStore
    Scheduler -->|"trigger refresh"| AgentCore
    Scheduler -->|"reads schedule"| ArtifactStore
    AgentCore -->|"render component"| ComponentRenderer
    ComponentRenderer -->|"persist"| ArtifactStore

    AgentCore <--> Skills
    AgentCore <--> Memory
    AgentCore <--> MCP
    Skills <--> MCP
    MCP <--> RetailerAPIs
    MCP <--> TravelAPIs
    AgentCore <--> ModelProvider
    ArtifactStore <--> Storage
```

---

## Request Flow: Creating an Artifact

```mermaid
sequenceDiagram
    actor User
    participant Thread as Domain Thread (UI)
    participant API as OpenShell API
    participant Agent as OpenClaw Agent
    participant Renderer as Component Renderer
    participant Store as Artifact Store

    User->>Thread: "Track the price of these 3 Nike shoes"
    Thread->>API: POST /threads/{domain}/messages
    API->>Agent: forward message + domain context
    Agent->>Agent: invoke Shopping skill
    Agent->>Agent: fetch prices via MCP tools
    Agent->>Renderer: render ShoppingDashboard component
    Renderer->>Store: persist artifact + assign URL
    Store-->>API: artifact_id + artifact_url
    API-->>Thread: stream response + artifact card
    Thread-->>User: chat response + embedded artifact
    Note over Store: Artifact now lives at<br/>openshell.ai/a/{artifact_id}<br/>Connected to agent, schedulable
```

---

## Artifact Refresh Flow (Cron)

```mermaid
sequenceDiagram
    participant Scheduler as Cron Scheduler
    participant Store as Artifact Store
    participant Agent as OpenClaw Agent
    participant MCP as MCP Tools
    participant Store2 as Artifact Store

    Scheduler->>Store: fetch artifacts due for refresh
    Store-->>Scheduler: [artifact_1, artifact_2, ...]
    loop For each artifact
        Scheduler->>Agent: trigger refresh(artifact_id, context)
        Agent->>MCP: re-run underlying data fetch
        MCP-->>Agent: fresh data
        Agent->>Store2: update artifact component + timestamp
        Store2-->>Scheduler: updated artifact_url (stable)
    end
    Note over Store2: Same URL, updated content.<br/>Users see live data without re-asking.
```

---

## Navigation Architecture

```mermaid
graph LR
    Home["🏠 Dashboard\n/dashboard"]
    Shopping["🛍️ Shopping\n/shopping"]
    Travel["✈️ Travel\n/travel"]
    SThread["💬 Shopping Thread\n/shopping/thread/{id}"]
    TThread["💬 Travel Thread\n/travel/thread/{id}"]
    Artifact["📊 Artifact\n/a/{artifact_id}"]

    Home --> Shopping
    Home --> Travel
    Shopping --> SThread
    Travel --> TThread
    SThread -->|"create/view"| Artifact
    TThread -->|"create/view"| Artifact
    Artifact -->|"back to thread"| SThread
    Artifact -->|"share"| Artifact
```

---

## Component Layers

| Layer | Responsibility | Technology |
|-------|---------------|------------|
| **Web UI** | Dashboard, threads, artifact rendering | Next.js + React |
| **Streaming** | Real-time chat + component streaming | AI SDK (Vercel) |
| **API** | REST endpoints, WebSocket relay | Bun + Hono |
| **Artifact Store** | Persist components, URLs, schedules | Postgres (Railway) |
| **Scheduler** | Cron-based artifact refresh | BullMQ or node-cron |
| **Agent Runtime** | LLM calls, skill execution, memory | OpenClaw |
| **Component Runtime** | Render gen-UI components | OpenComponents |
| **Tool Servers** | Domain APIs (retail, travel, search) | MCP servers |

---

## Key Design Decisions

### 1. Artifacts are first-class entities
Artifacts are not chat messages. They are stored separately with their own IDs, URLs, update schedules, and agent bindings. A thread can reference many artifacts; an artifact can be referenced from multiple threads or shared standalone.

### 2. Stable artifact URLs
Every artifact gets a permanent URL at creation time (`/a/{ulid}`). The URL never changes, but the content updates. This enables bookmarking, sharing, and embedding.

### 3. Agent binding
Each artifact stores a reference to the OpenClaw skill and context that created it. The scheduler uses this binding to trigger refreshes without user input.

### 4. Streaming isolation
Chat streaming and component streaming are handled separately. The AI SDK streams text tokens to the chat UI; component renders are POSTed to the artifact store and returned as artifact cards — not inline streamed. This avoids the known breakage when mixing chat + gen-UI streams.

### 5. OpenClaw as backend
OpenShell does not implement an agent. It calls OpenClaw's API. This means all OpenClaw capabilities (skills, memory, MCP tools, model switching) are available without reimplementation.
