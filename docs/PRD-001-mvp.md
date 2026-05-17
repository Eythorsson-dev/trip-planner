# PRD-001: Trip Planner MVP

**Status:** Draft  
**Label:** needs-triage

---

## Problem Statement

When planning a trip, inspiration is scattered everywhere — YouTube videos, Instagram posts, blog articles, Google Maps links — found at random moments on a phone. There is no good way to capture these resources in the moment and connect them to a trip itinerary. Users either lose the resource entirely, save it to a generic bookmark app with no travel context, or screenshot it and forget about it.

When it comes time to actually plan the trip, users have no structured way to see what they've saved, place items on a map to understand the geography, or build a day-by-day itinerary that reflects the resources they've collected. Existing tools either focus on bookmarking (Pinterest, Instagram saves) with no planning functionality, or on itinerary building (TripIt, Google Travel) with no inspiration capture flow.

During the trip itself, users need a simple, reliable view of what's happening today — without needing to navigate a complex planning interface on a small screen.

---

## Solution

A trip planner that connects three moments in the travel lifecycle:

**Capture** — when inspiration strikes on a phone, the user shares a URL to the app in two taps. It lands in an Inbox immediately. No friction, no required decisions.

**Plan** — on desktop, the user builds a trip itinerary. Resources from the Inbox are placed onto a timeline with dates and times. A map shows where everything is relative to each other. The trip can exist without dates as a wishlist, and unlocks a day-by-day timeline view once dates are set.

**Travel** — on mobile, a daily calendar view shows everything relevant for today, in order.

---

## User Stories

### Authentication

1. As a new user, I want to sign in with my Google account, so that I can get started without creating a new password.
2. As a new user, I want to sign in with my Apple ID, so that I can use the app without sharing my email address.
3. As a new user, I want to sign in with a magic link sent to my email, so that I have an option that doesn't require a social account.
4. As a returning user, I want to remain signed in across app restarts, so that I don't have to authenticate every time I open the app.
5. As a user, I want to sign out of the app, so that I can remove my data from a shared device.

### Resource Capture (Mobile)

6. As a mobile user, I want to share a URL from any app to the trip planner via the iOS share sheet, so that I can save travel inspiration in the moment without switching apps.
7. As a mobile user, I want the shared URL to be saved instantly without any required input, so that the capture flow never interrupts what I was doing.
8. As a mobile user, I want to optionally assign a Trip or location to the shared resource before dismissing the share sheet, so that I can tag it in context when I remember which trip it belongs to.
9. As a mobile user, I want the share sheet to remember my most recently used Trip, so that assigning a resource to an active trip requires only one tap.
10. As a mobile user, I want to see a confirmation that the resource was saved, so that I know the capture succeeded before I return to what I was doing.
11. As a mobile user, I want the resource's title and thumbnail to be automatically extracted from the URL, so that I can recognise it later without remembering the raw link.
12. As a mobile user sharing a Google Maps link, I want the location to be automatically extracted from the URL, so that the resource is geotagged without any manual input.

### Inbox

13. As a user, I want to see all my unprocessed Resources in an Inbox, so that I have a clear queue of things to act on.
14. As a user, I want to see the title, thumbnail, and URL of each Resource in the Inbox, so that I can recognise what I saved.
15. As a user, I want to open the original URL from a Resource, so that I can revisit the source content.
16. As a user, I want to tag a Resource with a location from the Inbox, so that it is discoverable when planning trips to that destination.
17. As a user, I want to link a Resource to a Trip from the Inbox, so that I can associate inspiration with an active trip.
18. As a user, I want to delete a Resource from the Inbox, so that I can discard things that are no longer relevant.
19. As a user, I want to see which Resources have already been linked to a Trip, so that I can tell what has been processed.

### Resources

20. As a user, I want to tag a Resource with a country, city, address, or precise location, so that it is associated with the right level of geographic detail.
21. As a user, I want the system to automatically resolve a precise location or address to its parent city and country, so that I don't have to tag multiple levels manually.
22. As a user, I want to update the location on a Resource, so that I can correct an automatic extraction or improve the precision.
23. As a user, I want a Resource's location to apply everywhere it is used, so that updating it once updates all associated Itinerary Items.
24. As a user, I want to see all my saved Resources in a searchable list, so that I can find things I've saved in the past.
25. As a user, I want to filter Resources by location, so that I can browse everything I've saved for a particular destination.

### Trips

26. As a user, I want to create a Trip with just a name, so that I can start organising inspiration before I've committed to dates.
27. As a user, I want to add start and end dates to a Trip, so that I can unlock the day-by-day timeline and daily calendar views.
28. As a user, I want to see all my Trips in a list, so that I can navigate between them.
29. As a user, I want to rename a Trip, so that I can keep its name accurate as plans evolve.
30. As a user, I want to delete a Trip, so that I can remove abandoned plans.
31. As a user, I want a Trip without dates to show a map and list view, so that I can explore and organise resources without a timeline.
32. As a user, I want a Trip with dates to show a day-by-day timeline, so that I can see my itinerary in chronological order.

### Itinerary Items

33. As a user, I want to add a Resource from my saved collection to a Trip as an Itinerary Item, so that I can move from inspiration to plan.
34. As a user, I want to set a date and time on an Itinerary Item, so that it appears in the correct position on the timeline.
35. As a user, I want to set an end time on an Itinerary Item, so that I can represent stays, rentals, and multi-hour activities as blocks rather than single points.
36. As a user, I want spanning Itinerary Items (e.g. a hotel stay) to appear on every day they cover in the timeline, so that I always know where I'm staying.
37. As a user, I want to add personal notes to an Itinerary Item, so that I can store context specific to this trip (confirmation numbers, reminders, booking details).
38. As a user, I want to edit an Itinerary Item's time, notes, and dates, so that I can update plans as they change.
39. As a user, I want to remove an Itinerary Item from a Trip, so that I can drop things that are no longer part of the plan without deleting the underlying Resource.
40. As a user, I want to see Itinerary Items sorted chronologically in the timeline, so that I can read the plan in order.
41. As a user, I want Itinerary Items without a scheduled time to appear in an "Unscheduled" section of the Trip, so that I can see what still needs to be placed on the timeline.

### Map View

42. As a user, I want to see all Itinerary Items for a Trip displayed as pins on a map, so that I can understand the geography of my plan.
43. As a user, I want to tap a pin on the map to see the Itinerary Item's details, so that I can get context without leaving the map.
44. As a user, I want the map to show spanning items (e.g. a hotel) pinned at their location for all days they cover, so that I always know where I'm based.
45. As a user, I want to see a global map of all my saved Resources, so that I can explore what I've collected across all destinations.

### Desktop Timeline View

46. As a desktop user, I want to see a day-by-day timeline of my Trip, so that I can plan each day in sequence.
47. As a desktop user, I want to see the map and timeline simultaneously, so that I can understand both the schedule and the geography at once.
48. As a desktop user, I want to add a Resource to the timeline by selecting it and assigning a date and time, so that the planning flow stays within the trip view.
49. As a desktop user, I want to see which days have no Itinerary Items, so that I can identify gaps in the plan.

### Mobile Daily Calendar View

50. As a mobile user during travel, I want to see all Itinerary Items for today in chronological order, so that I know what's happening without navigating the full planning view.
51. As a mobile user, I want to see spanning items (e.g. hotel stays) on every day they are active, so that I always know where I'm sleeping tonight.
52. As a mobile user, I want to tap an Itinerary Item in the daily view to see its full details and open the source Resource URL, so that I can access booking confirmations and directions.
53. As a mobile user, I want to navigate to yesterday and tomorrow from the daily view, so that I can look ahead or review the previous day.
54. As a mobile user, I want the daily view to work without a network connection, so that I can access my itinerary in areas with poor connectivity.

---

## Implementation Decisions

### Modules

**`packages/core` — shared TypeScript, no platform dependencies**

- **Location logic** — `matchesCity()`, `buildHierarchy()`, `granularityOf()`. Pure functions for matching resources to locations across granularity levels. Encapsulates the rule that a city-level tag implicitly matches all precisely-located resources within that city.
- **Itinerary logic** — `isActiveOnDate()`, `getDuration()`, `getItemsForDate()`. Pure functions for computing which Itinerary Items are active on a given date, handling spanning events correctly.
- **Zod schemas** — `CreateResourceSchema`, `CreateTripSchema`, `CreateItineraryItemSchema`, `UpdateItemSchema`. Shared between API (server-side validation) and both client apps (form validation). Single source of truth for input shapes.
- **TypeScript types** — `Trip`, `Resource`, `ItineraryItem`, `Location`. Inferred from Zod schemas where possible.

**`packages/hooks` — TanStack Query hooks, no UI**

- `useInbox()` — resources with no location or trip association
- `useResources(filter?)` — all resources, optionally filtered by location
- `useTrips()` — all trips for the current user
- `useTrip(id)` — single trip with its itinerary items
- `useItineraryForDate(tripId, date)` — items active on a specific date, used by the daily calendar view
- `useSaveResource()`, `useCreateTrip()`, `useAddItineraryItem()`, `useUpdateItineraryItem()`, `useRemoveItineraryItem()` — mutation hooks

**`apps/api` — Node.js + tRPC**

- **Metadata extraction service** — receives a URL, fetches OG tags (`metascraper`), returns title, description, and thumbnail URL. Handles rate limiting and timeouts. Returns partial results gracefully.
- **Location resolution service** — receives a URL or address string, returns a fully resolved `Location` with all hierarchy levels populated. Handles Google Maps URL parsing (regex on path, redirect following for short URLs), geocoding API calls, and city/country denormalization. This is the deepest module in the backend — it encapsulates all the messiness of location extraction.
- **tRPC routers** — `resources`, `trips`, `itinerary`. Each router maps directly to domain operations. Auth middleware verifies the Supabase JWT on every request.

**`apps/mobile` — React Native + Expo bare workflow**

- **iOS Share Extension** (native Swift) — receives a shared URL from the OS share sheet, writes it to an App Group container. Shows a minimal UI: the extracted title (if available), a Trip selector (most recent trip as default), and a Save button. Does not launch the main app.
- **Share Extension bridge** (React Native) — reads from the App Group container on app foreground, creates the Resource via the API, clears the container.
- **Offline cache** — `expo-sqlite` stores trip and itinerary data locally. The daily calendar view reads from local cache when offline. Cache is refreshed on every app foreground event when the network is available.

**`apps/web` — Next.js**

- Planning view — map (react-map-gl) + timeline side by side. Itinerary items rendered as blocks on the timeline; pins on the map.
- Resource browser — searchable, filterable list of all saved resources with inline trip/location assignment.

### Schema (PostgreSQL + PostGIS)

**`resources`**
- `id`, `owner_id` (Supabase Auth user), `url`, `title`, `description`, `thumbnail_url`
- `country_code`, `country`, `region`, `city`, `address`, `lat`, `lng`
- `geom GEOMETRY(Point, 4326)` with GIST index
- `granularity` enum: `country | city | address | precise`
- `created_at`

**`trips`**
- `id`, `owner_id`, `name`, `starts_on`, `ends_on` (both nullable)
- `created_at`

**`itinerary_items`**
- `id`, `trip_id`, `resource_id`, `notes`
- `starts_at` (nullable — unscheduled items allowed), `ends_at` (nullable — point vs. span)
- `created_at`

### Auth
- Supabase Auth. Google OAuth + Apple Sign In + email magic link. No passwords.
- Apple Sign In is mandatory (App Store Review Guidelines §4.8).
- Sessions persist for 90 days of inactivity. Silent token refresh on app foreground.
- All tRPC procedures verify the Supabase JWT. Row-level security on Supabase tables ensures users can only read/write their own data.

### API Layer
- tRPC with `@trpc/server` adapter for Next.js and `@trpc/client` with `httpBatchLink` in React Native.
- All mutations go through tRPC. Supabase is accessed only from the API, never directly from the client.

### Location Extraction Priority
When a resource is created from a shared URL:
1. If the URL is a Google Maps link — extract lat/lng from URL path or query parameter
2. If OG metadata contains schema.org `GeoCoordinates` — use it
3. Otherwise — no auto-location; user tags manually from the Inbox

---

## Testing Decisions

Good tests verify external behaviour, not implementation details. A test should break if the contract of a module changes, but not if its internals are refactored.

**`packages/core/logic/location`** — highest priority for tests. The location matching rules (`matchesCity`, `buildHierarchy`) are pure functions with complex edge cases: city name collisions across countries, resources tagged at different granularity levels, resources with no location. These are the most valuable unit tests in the project.

**`packages/core/logic/itinerary`** — high priority. `isActiveOnDate` and `getItemsForDate` handle spanning events (hotel stays covering multiple days) and timezone-naive date comparisons. Edge cases: item starts and ends on the same day, item spans the trip boundary, unscheduled items. Pure functions, fast to test.

**`packages/core/schemas`** — medium priority. Verify that schemas accept valid inputs and reject invalid ones (missing required fields, wrong types, date range inversions). These tests document the API contract.

**`apps/api` location resolution service** — medium priority. Integration tests against a real geocoding API response fixture (not a live API call). Verify the fallback chain for missing `locality` fields, short URL redirect following, and Google Maps URL parsing for each URL format.

**`packages/hooks`** — low priority for v1. The hooks are thin wrappers over tRPC calls. Test the underlying logic in `packages/core` instead.

No tests for UI components in v1.

---

## Out of Scope

- **Suggestions panel** — surfacing saved Resources as candidates when planning a Trip. Deferred. (See TODO.md)
- **Collaboration and trip invites** — multiple users editing a Trip. `owner_id` is present in the schema from day one. (See TODO.md)
- **Push notifications** — daily itinerary digest. (See TODO.md)
- **Journal entries** — post-trip memory capture with text, photos, and video. (See TODO.md)
- **Typed Itinerary Item subtypes** — structured fields for Accommodation, Flight, Dining, etc. Generic notes field in v1.
- **Android** — iOS first. Android after iOS ships.
- **Offline writes** — read-only offline in v1. Capturing new resources while offline is not supported.
- **Resource recommendations from third-party APIs** — all resources are user-created, no algorithmic discovery.
- **Sharing a Trip publicly** — view-only link sharing is deferred with collaboration.

---

## Further Notes

- The iOS Share Extension is the highest-risk component in the architecture. It must be built at project initialisation — retrofitting App Group entitlements onto an existing provisioning profile is painful. Budget one week. Test after every major Expo SDK upgrade.
- Supabase free tier pauses projects after one week of inactivity (cold start ~20–30 seconds). This is acceptable during development. Upgrade to Supabase Pro ($25/month) before any real users join.
- PostGIS axis order gotcha: `ST_MakePoint(lng, lat)` — longitude first. This is the opposite of most geocoding API responses which return `(lat, lng)`. This is a perennial source of bugs.
- The `geom` column must be kept in sync with `lat`/`lng` via a database trigger or application-level write discipline. Never update one without the other.
- Trip collaboration (post-v1) is non-breaking to add: `owner_id` exists from day one, and a `trip_members` join table can be added without schema migration to existing trips.
