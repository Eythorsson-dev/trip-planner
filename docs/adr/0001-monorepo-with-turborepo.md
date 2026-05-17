# ADR-0001: Turborepo Monorepo with One App per Platform

## Status
Accepted

## Context
The trip planner has three distinct runtime targets: a Node.js backend API, a Next.js web frontend (desktop planning view), and a React Native mobile app (capture + daily calendar). These platforms share a meaningful amount of TypeScript logic — data types, Zod validation schemas, TanStack Query hooks, and pure business logic — but have entirely different UI layers.

The options considered were:
- **Single-package repo** — simple, but no code sharing between platforms; types and logic must be duplicated
- **Turborepo monorepo** — shared packages with per-platform apps; build caching; Metro symlink configuration required for React Native
- **NX monorepo** — more features (module boundary enforcement, generators), higher setup complexity, premature for a small team

## Decision
Use a Turborepo monorepo with pnpm workspaces. Structure:

```
trip-planner/
├── packages/
│   ├── core/      # @trip/core — types, Zod schemas, pure business logic
│   └── hooks/     # @trip/hooks — TanStack Query hooks (Next.js + React Native)
├── apps/
│   ├── api/       # Node.js + tRPC backend
│   ├── web/       # Next.js desktop frontend
│   └── mobile/    # React Native + Expo mobile app
```

React Native's Metro bundler does not follow symlinks by default. Use `@rnx-kit/metro-resolver-symlinks` in `metro.config.js` to resolve workspace packages correctly.

## Consequences
- Types, schemas, and hooks are defined once and consumed by all three platforms without duplication
- UI components are NOT shared — each platform has its own component layer appropriate for that runtime
- Metro configuration requires an extra plugin; must be re-verified after major Expo SDK upgrades
- NX can be adopted later if module boundary enforcement becomes necessary as the codebase grows
