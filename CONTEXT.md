# Trip Planner — Domain Context

## Core Concepts

### Resource
A saved piece of content — a URL (YouTube video, Instagram post, blog, Google Maps link), photo, or note — that a user wants to reference when planning or travelling. A Resource has an independent lifecycle; it exists outside of any Trip and can be associated with multiple Trips.

**Location** is owned by the Resource, not by individual uses of it. Location has four granularity levels: Country, City, Address, Precise (lat/lng). When a precise location or address is saved, the system resolves the parent City and Country automatically via geocoding (denormalized flat columns). All Itinerary Items that reference a Resource inherit its location.

Resources without a location or Trip association live in the **Inbox**.

### Inbox
The holding area for Resources that have not yet been tagged with a location or linked to a Trip. All newly captured Resources land here by default. The Inbox represents unprocessed inspiration awaiting planning.

### Trip
An organisational layer that groups Itinerary Items for a specific travel intent. A Trip has a name and an optional date range (`starts_on`, `ends_on`).

- **Without dates:** the Trip behaves as a wishlist or planning board. Only the list view and map view are available.
- **With dates:** the day-by-day timeline view and calendar view are unlocked. Dates unlock functionality — they do not gate entry.

Trips do not own Resources. Resources are independent; a Resource can be referenced by multiple Trips simultaneously.

### Itinerary Item
A trip-specific plan that references a Resource and places it within a Trip. The Itinerary Item is where trip-specific context lives: when, how long, and personal notes. It inherits location from its referenced Resource.

- Has `starts_at` (required once scheduled) and optional `ends_at`
- A point event has no `ends_at` (e.g. dinner reservation)
- A spanning event has `ends_at` (e.g. hotel stay, car rental) — relevant every day within the span, not just on the start day
- Generic shape for v1: no enforced types (accommodation, flight, etc.) — type-specific fields deferred

---

## Capture Flow (Mobile)

The user shares a URL from their phone via the OS share sheet. The Resource is saved to the Inbox immediately — zero friction, no required input. A non-blocking bottom sheet offers the user the option to assign a Trip or geotag at that moment. If dismissed, the Resource stays in the Inbox for later processing.

Maximum 2 taps to complete the capture flow with assignment. Never launches the full app.

---

## Views

| View | Available when | Primary device |
|---|---|---|
| Inbox | Always | Mobile + Desktop |
| Map view | Always (per Trip or global) | Mobile + Desktop |
| List / board view | Always | Desktop |
| Timeline (day-by-day) | Trip has dates | Desktop |
| Calendar (daily) | Trip has dates | Mobile |

---

## Location Storage

Flat denormalized columns: `country_code`, `country`, `region`, `city`, `address`, plus `lat`/`lng` and a PostGIS `geom GEOMETRY(Point, 4326)` column with GIST index for proximity queries. City-level tags match all precisely-tagged Resources within that city via resolved hierarchy.

---

## Architecture

### Monorepo Structure (Turborepo + pnpm)

```
trip-planner/
├── packages/
│   ├── core/        # @trip/core — TypeScript types, Zod schemas, pure business logic
│   └── hooks/       # @trip/hooks — TanStack Query hooks shared across web and mobile
├── apps/
│   ├── api/         # Node.js + tRPC backend
│   ├── web/         # Next.js desktop planning view
│   └── mobile/      # React Native + Expo (iOS-first, Android later)
```

### Platform Decisions

| Platform | Technology | Notes |
|---|---|---|
| Backend API | Node.js + tRPC | Deployed on Supabase Edge Functions or separate host |
| Database | PostgreSQL + PostGIS | Supabase (free tier during development) |
| Auth | Supabase Auth | Google + Apple + email magic link; no passwords |
| File storage | Supabase Storage | Thumbnails, user-uploaded images |
| Web frontend | Next.js | Desktop planning view; deployed on Vercel (free) |
| Mobile | React Native + Expo (bare workflow) | iOS share extension requires native Swift (~150 lines) |

### What Lives in `packages/core`

- TypeScript types: `Trip`, `Resource`, `ItineraryItem`, `Location`, `Suggestion`
- Zod validation schemas (shared between API, web, and mobile)
- Pure business logic: `isActiveOnDate()`, `matchesCity()`, `rankSuggestions()`, `validateDateRange()`

### What Lives in `packages/hooks`

- TanStack Query hooks: `useTrip()`, `useResources()`, `useSuggestions()`, `useItinerary()`
- These work identically in Next.js (web) and React Native (mobile)

### Deferred Decisions

- **Coolify + Hetzner** as a cheaper self-hosted alternative to Supabase — revisit when the app has real users and the $25/month Supabase Pro tier becomes the upgrade path
- **Collaboration / trip invites** — post-v1; Trip has an `owner_id` field from day one to make this non-breaking
- **Push notifications** — post-v1
- **Journal entries** — post-v1
- **Typed Itinerary Item subtypes** (Accommodation, Flight, etc.) — post-v1
- **Android** — after iOS ships
