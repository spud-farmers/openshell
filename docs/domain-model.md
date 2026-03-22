# Domain Model

> OpenShell organizes everything into **domains** — life areas with their own threads, artifacts, skills, and memory.

---

## Domain Hierarchy

```mermaid
graph TD
    Shell["🐚 OpenShell\n(root)"]
    
    Shopping["🛍️ Shopping\nDomain"]
    Travel["✈️ Travel\nDomain"]
    More["... future domains\n(Finance, Health, etc.)"]

    SThreads["Shopping Threads"]
    TThreads["Travel Threads"]

    SA1["📊 Price Tracker\nArtifact"]
    SA2["📊 Wishlist\nArtifact"]
    SA3["📊 Item Search\nArtifact"]
    SA4["📊 Deal Alert\nArtifact"]

    TA1["📊 Trip Dashboard\nArtifact"]
    TA2["📊 Flight Tracker\nArtifact"]
    TA3["📊 Itinerary View\nArtifact"]
    TA4["📊 Price Alert\nArtifact"]

    Shell --> Shopping
    Shell --> Travel
    Shell --> More

    Shopping --> SThreads
    Travel --> TThreads

    SThreads --> SA1
    SThreads --> SA2
    SThreads --> SA3
    SThreads --> SA4

    TThreads --> TA1
    TThreads --> TA2
    TThreads --> TA3
    TThreads --> TA4
```

---

## Shopping Domain

### User Intent → Artifact Mapping

| What user says | Artifact created |
|----------------|-----------------|
| "Track price on these shoes" | `PriceTracker` — updates every 4h |
| "Find me a navy puffer under $150" | `ItemSearchDashboard` — refreshes on demand |
| "Save these items I like" | `Wishlist` — updates every 1h for availability |
| "Alert me when Nike has a sale" | `DealAlert` — checks every 2h |

### Shopping Skill Stack

```mermaid
graph LR
    ShoppingAgent["Shopping Agent\n(OpenClaw skill)"]
    
    RetailerMCP["Retailer MCP\n(Amazon, Target, etc.)"]
    SearchMCP["Search MCP\n(web + product search)"]
    PriceMCP["Price History MCP\n(CamelCamelCamel API)"]

    ShoppingAgent --> RetailerMCP
    ShoppingAgent --> SearchMCP
    ShoppingAgent --> PriceMCP
```

### Example: Price Tracker Artifact

```
User: "Track the price of these 3 Nike shoes for me"

Agent creates:
┌─────────────────────────────────────────────┐
│ 👟 Price Tracker                            │
│ openshell.ai/a/01HZ4K9Y7P...              │
├─────────────────────────────────────────────┤
│ Nike Air Force 1 '07        $89  ↓ from $110│
│ ████████████████░░░░ Price history (30d)    │
│                                             │
│ Nike Dunk Low Retro         $110  → stable  │
│ ████████████████████ Price history (30d)    │
│                                             │
│ Nike Air Max 90             $124  ↑ from $99│
│ ██████████████░░░░░░ Price history (30d)    │
│                                             │
│ 🔔 Alert when any drops below $85           │
│ ⏱ Last updated: 2 hours ago                │
└─────────────────────────────────────────────┘
```

---

## Travel Domain

### User Intent → Artifact Mapping

| What user says | Artifact created |
|----------------|-----------------|
| "Plan a trip to Tokyo in April" | `TripDashboard` — full overview, updates daily |
| "Track flights NYC → LAX" | `FlightTracker` — updates every 6h |
| "Build me an itinerary for Paris" | `ItineraryView` — on demand, user-editable |
| "Alert me if flights to Cancun drop below $300" | `PriceAlert` — checks every 4h |

### Travel Skill Stack

```mermaid
graph LR
    TravelAgent["Travel Agent\n(OpenClaw skill)"]
    
    FlightMCP["Flight MCP\n(Google Flights / Kayak API)"]
    HotelMCP["Hotel MCP\n(Booking.com API)"]
    SearchMCP["Search MCP\n(web + maps)"]
    CalMCP["Calendar MCP\n(user's calendar)"]

    TravelAgent --> FlightMCP
    TravelAgent --> HotelMCP
    TravelAgent --> SearchMCP
    TravelAgent --> CalMCP
```

### Example: Trip Dashboard Artifact

```
User: "Plan a 5-day Tokyo trip in April, ~$2500 budget"

Agent creates:
┌─────────────────────────────────────────────┐
│ ✈️ Tokyo Trip — April 10-15                 │
│ openshell.ai/a/01HZ5M2A8Q...              │
├─────────────────────────────────────────────┤
│ FLIGHTS          $780 round trip            │
│ JFK → NRT  Apr 10 · 14h · Delta            │
│ NRT → JFK  Apr 15 · 13h · Delta            │
│                                             │
│ HOTEL            $640 (4 nights)            │
│ Shinjuku Granbell Hotel ★★★★               │
│ Apr 10–14 · Shinjuku, walkable to metro    │
│                                             │
│ BUDGET           $2,500                    │
│ Flights + Hotel: $1,420 ████████░░  57%    │
│ Remaining:       $1,080                    │
│                                             │
│ ITINERARY                                   │
│ Day 1: Arrival, Shinjuku exploration        │
│ Day 2: Harajuku, Meiji Shrine, Shibuya      │
│ Day 3: Asakusa, Akihabara                   │
│ Day 4: Day trip — Nikko or Hakone          │
│ Day 5: Ginza, Tsukiji, departure           │
│                                             │
│ ⏱ Prices updated 3 hours ago              │
└─────────────────────────────────────────────┘
```

---

## Cross-Domain Memory

The agent maintains a single memory store across all domains. This enables:

- Shopping preferences (size, brands, budget) available to the travel domain ("pack light, you prefer minimal luggage")
- Travel destinations inform shopping ("you're going to Tokyo — want me to track prices on Japanese streetwear?")
- Budget awareness across domains ("you've allocated $2,500 to travel this month — shopping budget is tighter")

```mermaid
graph TD
    ShoppingThread["Shopping Thread"]
    TravelThread["Travel Thread"]
    Memory["🧠 Shared Memory\n(OpenClaw)"]
    
    ShoppingThread -->|"size 10.5, prefers Nike, budget $150/item"| Memory
    TravelThread -->|"Tokyo trip April, $2,500 budget"| Memory
    Memory -->|"informs"| ShoppingThread
    Memory -->|"informs"| TravelThread
```

---

## Domain Thread UX

Each domain has:
1. **A thread list** — conversations grouped by topic (e.g., "Tokyo Trip," "Sneaker Tracking")
2. **Artifact pins** — artifacts float to the top of the thread as cards
3. **A new thread CTA** — "What do you want to do?" → starts a new conversation

```
Shopping Dashboard
├── 📌 Price Tracker (3 items) — updated 2h ago
├── 📌 Wishlist (12 items) — updated 45m ago
│
├── Thread: "Track my Nike shoes"         ← active
├── Thread: "Find a navy puffer"
└── Thread: "Holiday gift ideas"
                           [+ New shopping task]
```
