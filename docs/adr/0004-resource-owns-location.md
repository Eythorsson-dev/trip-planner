# ADR-0004: Location is Owned by the Resource, Not the Itinerary Item

## Status
Accepted

## Context
The app has two entities that relate to physical locations: a Resource (a saved link or piece of content) and an Itinerary Item (a trip-specific plan referencing that Resource). Both need to appear on the map and participate in location-based discovery.

The question was whether location should live on the Resource, the Itinerary Item, or both.

**Option A — location on the Itinerary Item only:** Each time a Resource is added to a trip, the user sets the location for that specific usage. The Resource itself has no location. Clean per-usage precision, but the same place must be re-entered every time the Resource is used across multiple trips. Resources cannot be discovered by location before they are placed in a trip.

**Option B — location on the Resource only:** The Resource owns the location. All Itinerary Items that reference it inherit it automatically. A Resource tagged "Shibuya Crossing, Tokyo" pins at the same location in every trip it appears in.

**Option C — location on both:** The Resource has a default location; the Itinerary Item can override it. More flexible, but more complex — two sources of truth for the same concept.

## Decision
Location is owned by the Resource (Option B). Itinerary Items inherit location from their referenced Resource and do not have their own location field.

Location supports four granularity levels: Country, City, Address, Precise (lat/lng). When a precise location or address is saved, the system resolves the parent City and Country via geocoding and stores them as denormalized flat columns alongside the coordinates.

Storage schema on the Resource:
- `country_code`, `country`, `region`, `city`, `address` — denormalized for fast filtering
- `lat`, `lng` — coordinates
- `geom GEOMETRY(Point, 4326)` — PostGIS column with GIST index for proximity queries

## Consequences
- A Resource's location is entered once and reused across all trips — no re-entry
- Updating a Resource's location updates the map pins in every trip that uses it
- City-level tags implicitly cover all precisely-located Resources within that city — "show me everything tagged Tokyo" includes both city-level tags and precise pins within Tokyo's bounds
- If a user wants to record a hotel at a precise address while the source Resource is only tagged at city level, they must update the Resource's location — there is no per-trip location override in v1
- Google Maps URLs shared into the app should have their location extracted automatically at capture time (regex on the URL path, server-side redirect following for short URLs)
