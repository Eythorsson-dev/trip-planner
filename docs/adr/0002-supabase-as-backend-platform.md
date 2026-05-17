# ADR-0002: Supabase as the Backend Platform

## Status
Accepted

## Context
The app requires PostgreSQL with PostGIS (spatial queries for location hierarchy matching), authentication (Google, Apple, email magic link), and file storage (resource thumbnails, user images). These could be assembled from separate services or provided by a single platform.

The options evaluated:

| Option | PostGIS | Auth | Storage | Cost at idle |
|---|---|---|---|---|
| **Supabase** | Yes (built-in) | Yes (built-in) | Yes (built-in) | $0 (free tier) → $25/mo (Pro) |
| Railway | Yes (self-install) | No | No | ~$10–15/mo |
| Neon + Vercel | Unverified | No | No | $0 (cold starts) |
| Fly.io | Yes (self-install) | No | Yes (Tigris) | ~$5–10/mo |
| Coolify + Hetzner | Yes | No | Yes (MinIO) | ~€5/mo |

A future option — Coolify + Hetzner (~€5/month flat) — was identified as compelling at scale but requires VPS management and manual backup configuration, which is inappropriate for an early-stage MVP.

## Decision
Use Supabase as the primary backend platform:
- **Database:** PostgreSQL with PostGIS extension (enabled by default on Supabase)
- **Auth:** Supabase Auth with Google OAuth, Apple Sign In, and email magic link. No passwords.
- **File storage:** Supabase Storage for resource thumbnails and user-uploaded images
- **Tier:** Free tier during development. Upgrade to Pro ($25/month) when the app has real users or the free tier's inactivity-pause behaviour becomes a problem

Apple Sign In is mandatory whenever any third-party OAuth provider is offered (App Store Review Guidelines §4.8).

## Consequences
- All three backend concerns (database, auth, storage) are managed by one platform — operational simplicity for a small team
- Free tier pauses the project after one week of inactivity; the first request after a pause takes 20–30 seconds. Acceptable during development, not acceptable in production — upgrade to Pro at that point
- Supabase Auth user IDs become embedded in the database schema; migrating to a different auth provider later is a meaningful effort
- Coolify + Hetzner should be re-evaluated when the team is ready to trade operational simplicity for cost savings at scale (see TODO.md)
