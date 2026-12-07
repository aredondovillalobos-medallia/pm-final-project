# Competitive Analysis & Journey Map

Update (Module 3): the friction narrowed from reassignment lag to compliance logging because Snapshot 2 showed compliance as the largest measured leak (14.6 vs 3.0 min); the dispatch-lag friction below is kept as the discovery record and parked as B6 in Later.

> **Module 2 · Lab 2 · ★ Deliverable 2.** Builds on `ai-synthesis.md` and `problem-hook.md`.

## Responses

- **Role, who are you solving for?:** Fleet dispatcher at a mid-size 3PL who coordinates routes and driver status in real time.
- **Goal, what is this user ultimately trying to achieve?:** Keep every driver on the right route, with a live and trustworthy view of every stop.
- **Friction, the main barrier (moment of misery) stopping them:** Reassigns a route, but the driver doesn't see it for 8–15 minutes, and the board shows stale status, so the dispatcher can't trust the system.
- **External tools the user is forced to use:** A WhatsApp group that the dispatcher treats as "the real system" (UXR-02). Drivers also text or call the dispatcher instead of using the app (UXR-01, UXR-03).
- **The process, the 3–5 manual steps they take:**
  1. Reassign the route in RouteLogic.
  2. Post the change in the WhatsApp group, because the driver app takes 8–15 minutes to show it (BUG-2044, UXR-02).
  3. Check the dashboard for driver status, which lags 20–60 minutes and shows delivered stops as "in progress" (BUG-2072, UXR-09).
  4. Take driver updates by text or call and track them outside the board (UXR-01, UXR-03).
- **Core frustration, where the process feels most "broken":** A reassigned route does not reach the driver for 8–15 minutes, so the driver keeps driving the wrong way while the dashboard still shows stale status.
- **The evidence, a quote or behavior from the research:** "We keep a WhatsApp group as the real system." (UXR-02, fleet dispatcher, mid-size 3PL). BUG-2044 (Critical): reassignments take 8–15 minutes to propagate, with no push notification on route change. UXR-09: "I can't trust the board."
- **Journey map, a shareable link or the map file you committed:** [https://aredondovillalobos-medallia.github.io/pm-final-project/02-discovery/journey-map.html](https://aredondovillalobos-medallia.github.io/pm-final-project/02-discovery/journey-map.html), the future-state journey for the fleet dispatcher persona.
