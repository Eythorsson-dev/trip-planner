# Backlog

Items captured during planning that are deferred or need further investigation.

---

## Hosting

### Consider Coolify + Hetzner as production hosting

**Context:** Currently using Supabase free tier for development. When the app has real users and the $25/month Supabase Pro upgrade becomes the natural next step, evaluate Coolify + Hetzner as an alternative.

**Why it's interesting:**
- Hetzner CX22 VPS costs ~€4/month (~$5) — flat, no usage-based billing surprises
- Coolify is an open-source self-hosted PaaS (like a private Railway) — GitHub push-to-deploy, SSL, database management via a web UI
- Full PostgreSQL + PostGIS control, no extension restrictions
- MinIO for self-hosted S3-compatible file storage (alternative to Supabase Storage)
- Total cost: ~$5/month regardless of traffic volume

**What to evaluate:**
- Whether the operational overhead (occasional VPS maintenance, manual backup config) is acceptable at that stage
- Whether Supabase Auth can be decoupled and kept separately, or whether a replacement is needed (e.g. Lucia, Better Auth)
- Deserves its own /grill-me session before committing

**Trigger:** When Supabase free tier becomes a bottleneck (inactivity pausing, storage limits) or when the team is ready to invest in infrastructure.

---

## Collaboration

### Trip invites and multi-user collaboration

**Context:** Trips are currently single-owner. The data model has an `owner_id` field from day one to make this non-breaking to add later.

**Scope when revisited:**
- Invite users to a Trip by email
- Collaborators can add Resources and Itinerary Items
- Role model: owner vs. collaborator (editor)
- Deserves its own /grill-me session — access control, conflict resolution, and real-time sync are all non-trivial

---

## Mobile

### Push notifications — daily itinerary digest

**Context:** A morning push notification summarising the day's itinerary ("Here's your day in Tokyo: hotel checkout at 11am, Tsukiji market at 9am") was discussed and deferred.

**Scope when revisited:**
- Daily digest notification triggered at a user-configurable time
- Only fires on days where the Trip has Itinerary Items
- Requires APNs setup and a notification scheduling service

---

## Features

### Suggestions panel

**Context:** When a Trip covers a location (e.g. Tokyo), the system surfaces Resources tagged with that location as candidates. The user accepts (promoting to an Itinerary Item) or dismisses each suggestion.

**Open question before building:** Does the Trip have an explicit list of destination locations, or is that derived from its Itinerary Items? If explicit, the suggestions panel works before any items are added. If derived, the panel is only useful once planning is underway.

**UX decisions already researched:** Scrollable list with "Add to trip" + secondary dismiss per item. Show 5 by default, progressive reveal to ~15. Soft-delete with undo toast. Always visible even when empty. Desktop: right collapsible sidebar. Mobile: bottom drawer with peek.

**Deserves its own /grill-me session** before building.

---

### Journal entries

**Context:** Post-trip (or during-trip) journaling — text, photos, videos capturing memories. Discussed and explicitly deferred until the core planning flow is shipped.

### Typed Itinerary Item subtypes

**Context:** v1 uses a generic Itinerary Item with free-form notes. Post-v1, consider structured subtypes: Accommodation (confirmation number, check-in/out), Flight (flight number, airports), Dining (reservation time, covers), Activity.

### Android support

**Context:** iOS-first. Android is deferred until after iOS ships.
