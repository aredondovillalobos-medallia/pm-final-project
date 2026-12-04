# Roadmap, PRD & Prototype

> **Module 4 · ★ Deliverable 4.** Repo file `04-roadmap/roadmap-prd-prototype.md` — part of your submission.
> Do the lab in the **Module 4 · Exercise 1 Guide** (linked from the Module 4 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It becomes the **Roadmap, PRD & Prototype** slide of your Module 6 final deck. (Your Module 4 · Exercise 2 PRD sprint lands in `prd-and-prototype.md`.)

## Roadmap

**Scenario:** RouteLogic Velocity · **Initiative:** Velocity · **Persona:** fleet coordinator/dispatcher at a regional fleet or mid-size 3PL.
**Primary metric (M3):** average compliance-check time per coordinator, 14.6 min → ≤10.2 min (−30%).
**Guardrails:** Manager Compliance CSAT ≥3.9 · Coordinator Core Dispatch CSAT ≥4.1 · compliance error rate must not increase.
**Capacity this cycle:** 2 eng + 1 designer + 1 CS lead · 4-week pilot, 3 accounts.

### Scoring

Quadrant rule: Value 4–5 = high value; Effort 1–2 = low effort. High value + low effort = Quick Win; high value + high effort = Major Project; low value + low effort = Fill-In; low value + high effort = Time Sinker.
Bucket: **Core** = improves the existing product · **Adjacent** = extends it to a new use or channel · **Explore** = a new, unproven bet.

| ID | Feature | Value (1–5) | Effort (1–5) | Quadrant | Bucket | Lane | Rationale |
|---|---|---|---|---|---|---|---|
| B1a | One-Click Compliance Checklist, v1 (pilot) | 5 | 3 | Major Project | Core | Now | Attacks the 14.6-min compliance step (39% of the 29.8-min workflow gap); v1 scoped to what the 3 pilot accounts need to test the −30% target. |
| Q1 | Pre-pilot compliance baseline (**added by PM, not in backlog**) | 4 | 1 | Quick Win | Core | Now | Does not move the metric itself; makes the −30% target and the error-rate guardrail measurable against a baseline taken before the pilot starts. |
| B1 | One-Click Compliance Checklist, full rollout | 5 | 4 | Major Project | Core | Next | Scales v1 to all accounts only after the pilot shows ≤10.2 min with guardrails held. |
| B3 | Shift Handoff Wizard | 4 | 3 | Major Project | Core | Next | Handoff completion (31% → ≥38%) is the supporting metric; reuses compliance data, so it follows B1. |
| B6 | Driver Alert Notifications | 4 | 3 | Major Project | Adjacent | Later | Would end the WhatsApp workaround caused by 8–15 min reassignment lag (BUG-2044), but it is driver-app work the 2-eng team cannot staff this cycle. |
| B5 | Step Progress Indicator | 2 | 1 | Fill-In | Core | Later | Helps orientation but does not move compliance time; a distraction this quarter. |
| B7 | Contextual AI ETA Display | 2 | 2 | Fill-In | Core | Later | No link to compliance time, and adoption is low (11% in backlog; 23% in Snapshot 1, to reconcile). |
| B9 | Compliance Audit Trail Export | 3 | 2 | Fill-In | Adjacent | Later | Regulatory export with no research signal yet; does not change the compliance-time metric. |
| B2 | Smart Daily Report Auto-Fill | 3 | 4 | Time Sinker | Core | Cut | Reporting is manager-owned and off the coordinator metric; AI auto-fill is high effort for a gap the pilot does not target. |
| B4 | Mobile-First Coordinator Dashboard | 3 | 5 | Time Sinker | Adjacent | Cut | Mobile reach is unproven for the pilot and does not move compliance time; highest effort on the list. |
| B8 | Fleet Analytics Manager View | 2 | 4 | Time Sinker | Adjacent | Cut | Exec persona sits outside the coordinator anchor; high effort for no metric movement this cycle. |
| B10 | In-App Coordinator Training | 2 | 3 | Time Sinker | Core | Cut | Onboarding does not move compliance time; the CS lead can train the 3 pilot accounts directly. |

### Now

Capacity: one major project (first shippable version) plus one quick win.

- **B1a · One-Click Compliance Checklist, v1 (Major Project, Core).** Ships a checklist pre-filled from the dispatch record, with one-click confirm, for the 3 pilot accounts. Out of scope: audit export, mobile layout. **Done:** end of pilot week 4, when average compliance time is ≤10.2 min per coordinator, the error rate is not above baseline, and both CSAT guardrails hold.
- **Q1 · Pre-pilot compliance baseline (Quick Win, Core, added by PM).** Ships a report of per-coordinator compliance time and error rate for the 2 weeks before pilot start, for the 3 accounts. **Done:** CS lead signs off the baseline before pilot week 1.

### Next

- **B1 · One-Click Compliance Checklist, full rollout (Major Project, Core).** Scope: extend v1 to all accounts with admin configuration and error-rate monitoring, gated on pilot results.
- **B3 · Shift Handoff Wizard (Major Project, Core).** Scope: guided handoff that reuses the compliance checklist data, targeting handoff completion of ≥38%.

### Later

- **B6 · Driver Alert Notifications (Adjacent).** Outcome: route reassignments reach drivers in seconds, not 8–15 minutes, so dispatchers stop relaying changes through WhatsApp. *Request source:* BUG-2044 (Critical), UXR-02, UXR-09 ("I can't trust the board").
- **B5 · Step Progress Indicator (Fill-In).** Outcome: coordinators can see where they are in the dispatch workflow. *Request source:* no documented request; PM-originated from the workflow analysis in Snapshot 2.
- **B7 · Contextual AI ETA Display (Fill-In).** Outcome: predictive ETA is visible inline where coordinators already work. *Request source:* backlog item; low adoption needs reconciling before any investment (11% in backlog, 23% in Snapshot 1).
- **B9 · Compliance Audit Trail Export (Fill-In, Adjacent).** Outcome: audit requests are answered with a one-click PDF. *Request source:* no documented request; PM-originated, to be confirmed with the CS lead.

### Cut List

| ID | Feature | Reason |
|---|---|---|
| B2 | Smart Daily Report Auto-Fill | Time Sinker. Reporting is manager-owned, so it does not move the coordinator metric; AI auto-fill effort is high for a gap the pilot does not target. |
| B4 | Mobile-First Coordinator Dashboard | Time Sinker. Mobile reach is unproven for the pilot and does not move compliance time. |
| B8 | Fleet Analytics Manager View | Time Sinker. Exec persona sits outside the coordinator anchor; no metric movement this cycle. |
| B10 | In-App Coordinator Training | Time Sinker. Does not move compliance time; the CS lead covers training for the 3 pilot accounts. |

### Now lane mix (70 / 20 / 10)

- **Now lane, actual:** Core 100% (B1a, Q1) · Adjacent 0% · Explore 0%. **This does not match 70 / 20 / 10.** The Now lane is capped at one major project plus one quick win, and no backlog item scores Value 4–5 with Effort 1–2, so the Now lane cannot carry the mix.
- **Portfolio across all 12 scored rows, actual:** Core 8 (67%) · Adjacent 4 (33%) · Explore 0 (0%). The backlog contains no explore bets, so the 10% slot is empty. I did not invent one.

### Open items to resolve before the pilot

- The M3 hypothesis sets go/no-go at 6 weeks, but the pilot runs 4 weeks. Decide whether the readout uses 4 weeks of data or extends to 6.
- B7 adoption is 11% in the backlog and 23% in Snapshot 1. Confirm the source before using it.
- Q1 is my addition to the backlog. Confirm the team wants it in Now.

## PRD snippets

_The key elements of your simplified PRD._

_____

## Wireframes / prototype

_A visual or interactive model of your proposed solution._

_[screenshot or link to your prototype]_
