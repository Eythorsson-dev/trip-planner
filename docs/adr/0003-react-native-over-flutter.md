# ADR-0003: React Native + Expo over Flutter for the Mobile App

## Status
Accepted

## Context
The mobile app requires an iOS share extension (the primary capture flow), a map view, a daily calendar view, and read-only offline support. The developer has a TypeScript/React background with no prior mobile experience.

The options evaluated:

| Option | Share extension | TS ramp-up | Code sharing with web | Android path |
|---|---|---|---|---|
| **React Native + Expo** | Native Swift required | 2–4 weeks | High (same hooks, TanStack Query) | Included |
| Flutter | Native Swift required | 4–6 weeks (Dart) | None (different language) | Included, high fidelity |
| Native Swift | Native, trivial | 6–8 weeks | None | Full rewrite |
| Capacitor | Native Swift required | 1–2 weeks (but hits walls) | High (web) | Included |
| PWA | **Blocked** — iOS does not support Web Share Target API | — | — | — |

Key finding: **the iOS share extension requires native Swift regardless of framework.** Every option incurs this cost. The frameworks differ only in how the data is bridged back to the main app. This cost is constant at approximately 150 lines of Swift, written once.

Capacitor (which would have allowed Svelte on mobile) was ruled out: map performance in a WKWebView is below the bar for a map-centric consumer app, and the share extension bridge has more failure points.

The web frontend uses Next.js (React). Using React Native for mobile means the same component model, hooks, and TanStack Query patterns apply on both platforms — a `useTrip()` hook works identically in Next.js and React Native. This is a meaningful reduction in cognitive overhead compared to maintaining two separate reactive systems.

## Decision
Use React Native with Expo bare workflow for the mobile app.

- **Bare workflow from day one** — the iOS share extension requires a native Xcode target, which is incompatible with Expo managed workflow. Do not start in managed workflow and eject later.
- **Share extension:** Implemented as a native Swift target (~150 lines). Uses App Groups to pass the shared URL to the main app. Wired into Expo via a Config Plugin.
- **Maps:** `react-native-maps` on iOS uses MapKit natively — same tile quality and performance as a native app.
- **Offline:** `expo-sqlite` for local caching of trip data. Read-only in v1 — no offline writes required.
- **Builds:** Expo EAS Build for cloud-based iOS and Android builds.

## Consequences
- React hooks and TanStack Query patterns are shared between the Next.js web app (`packages/hooks`) and the mobile app — no duplication of the data-fetching layer
- The iOS share extension must be tested after every major Expo SDK upgrade — it is the highest-risk maintenance surface in the architecture
- Xcode is required for local iOS debugging and share extension development; EAS Build handles CI/CD
- Flutter's higher cross-platform fidelity on Android is deferred — acceptable since Android ships after iOS
- If the team later hires mobile specialists fluent in Swift, native iOS should be re-evaluated
