# Roadmap, PRD & Prototype

> **Module 4 · ★ Deliverable 4.** Repo file `04-roadmap/roadmap-prd-prototype.md` — part of your submission.
> Do the lab in the **Module 4 · Exercise 1 Guide** (linked from the Module 4 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It becomes the **Roadmap, PRD & Prototype** slide of your Module 6 final deck. (Your Module 4 · Exercise 2 PRD sprint lands in `prd-and-prototype.md`.)

## Roadmap

**Scenario:** RouteLogic Velocity · **Initiative:** Velocity · **Persona:** fleet coordinator/dispatcher at a regional fleet or mid-size 3PL.
**Primary metric (M3):** average compliance-check time per coordinator, 14.6 min → ≤10.2 min (−30%).
**Guardrails:** Manager Compliance CSAT ≥3.9 · Coordinator Core Dispatch CSAT ≥4.1 · compliance error rate must not increase.
**Capacity this cycle:** 2 eng + 1 designer + 1 CS lead · 4-week live pilot, 3 accounts, plus a 2-week readout (6-week go/no-go, per the M3 hypothesis).

### Scoring

Quadrant rule: Value 4–5 = high value; Effort 1–2 = low effort. High value + low effort = Quick Win; high value + high effort = Major Project; low value + low effort = Fill-In; low value + high effort = Time Sinker.
Bucket: **Core** = improves the existing product · **Adjacent** = extends it to a new use or channel · **Explore** = a new, unproven bet.

| ID | Feature | Value (1–5) | Effort (1–5) | Quadrant | Bucket | Lane | Rationale |
|---|---|---|---|---|---|---|---|
| B1a | One-Click Compliance Checklist, v1 (pilot) | 5 | 3 | Major Project | Core | Now | Attacks the 14.6-min compliance step (39% of the 29.8-min workflow gap); v1 scoped to what the 3 pilot accounts need to test the −30% target. |
| B5 | Step Progress Indicator | 4 | 1 | Quick Win | Core | Now | Origin: M3 Funnel. Funnel drops (94 → 71 → 48 → 31 → 18%) support targeting handoff completion (31% → ≥38%); the causal link is unproven, so the pilot must test it. |
| B1 | One-Click Compliance Checklist, full rollout | 5 | 4 | Major Project | Core | Next | Scales v1 to all accounts only after the pilot shows ≤10.2 min with guardrails held. |
| B3 | Shift Handoff Wizard | 4 | 3 | Major Project | Core | Next | Handoff completion (31% → ≥38%) is the supporting metric; reuses compliance data, so it follows B1. |
| B2 | Smart Daily Report Auto-Fill | 4 | 4 | Major Project | Core | Later | The daily report is a coordinator step, so it sits in the core workflow; high effort keeps it behind the compliance step this cycle. |
| B6 | Driver Alert Notifications | 4 | 3 | Major Project | Adjacent | Later | Would end the WhatsApp workaround caused by 8–15 min reassignment lag (BUG-2044), but it does not move the compliance-time metric. |
| B7 | Contextual AI ETA Display | 2 | 2 | Fill-In | Explore | Later | Unproven feature: 23% coordinator adoption (drivers 11%, Snapshot 1); no link to compliance time. |
| B9 | Compliance Audit Trail Export | 3 | 2 | Fill-In | Adjacent | Later | Regulatory export; does not change the compliance-time metric. |
| B4 | Mobile-First Coordinator Dashboard | 3 | 5 | Time Sinker | Adjacent | Cut | Mobile reach is unproven for the pilot and does not move compliance time; highest effort on the list. |
| B8 | Fleet Analytics Manager View | 2 | 4 | Time Sinker | Adjacent | Cut | Exec drill-down sits outside the coordinator anchor and adds no coordinator metric movement this cycle. |
| B10 | In-App Coordinator Training | 2 | 3 | Time Sinker | Core | Cut | Onboarding does not move compliance time; the CS lead can train the 3 pilot accounts directly. |

### Now

Capacity: one major project (first shippable version) plus one quick win.

- **B1a · One-Click Compliance Checklist, v1 (Major Project, Core).** Ships a checklist pre-filled from the dispatch record, with one-click confirm, for the 3 pilot accounts. Out of scope: audit export, mobile layout. **Done:** live at the 3 pilot accounts in week 1 and instrumented so compliance time is comparable to the pre-pilot baseline. Reaching ≤10.2 min is the week-6 go/no-go decision, not the ship criterion.
- **B5 · Step Progress Indicator (Quick Win, Core).** Ships a step indicator in the dispatch workflow at the 3 pilot accounts, with completion tracked per step. **Done:** live at the 3 pilot accounts in week 1, so the readout can read handoff completion against 31% → ≥38%.

### Next

- **B1 · One-Click Compliance Checklist, full rollout (Major Project, Core).** Scope: extend v1 to all accounts with admin configuration and error-rate monitoring, gated on pilot results.
- **B3 · Shift Handoff Wizard (Major Project, Core).** Scope: guided handoff that reuses the compliance checklist data, targeting handoff completion of ≥38%.

### Later

- **B2 · Smart Daily Report Auto-Fill (Major Project, Core).** Outcome: the coordinator daily report is pre-filled and reviewed in one step. *Request source:* backlog item; origin not in the Lab 1 table, to confirm.
- **B6 · Driver Alert Notifications (Major Project, Adjacent).** Outcome: route reassignments reach drivers in seconds, not 8–15 minutes, so dispatchers stop relaying changes through WhatsApp. *Request source:* BUG-2044 (Critical), UXR-02, UXR-09 ("I can't trust the board").
- **B7 · Contextual AI ETA Display (Fill-In, Explore).** Outcome: predictive ETA is visible inline where coordinators already work, if adoption justifies it. *Request source:* M3 Adoption.
- **B9 · Compliance Audit Trail Export (Fill-In, Adjacent).** Outcome: audit requests are answered with a one-click PDF. *Request source:* Legal/CS.

### Cut List

| ID | Feature | Reason |
|---|---|---|
| B4 | Mobile-First Coordinator Dashboard | Time Sinker. Mobile reach is unproven for the pilot and does not move compliance time. |
| B8 | Fleet Analytics Manager View | Time Sinker. The exec drill-down sits outside the coordinator anchor and adds no coordinator metric movement this cycle. Demand exists (managers rate Reporting 4.5; 86% use the Financial Reporting Suite), but that points at reporting (B2), not a new exec dashboard. |
| B10 | In-App Coordinator Training | Time Sinker. Does not move compliance time; the CS lead covers training for the 3 pilot accounts. |

### Now lane mix (70 / 20 / 10)

- **Now lane, actual:** Core 100% (B1a, B5) · Adjacent 0% · Explore 0%. **This does not match 70 / 20 / 10.** Now holds one major project and one quick win, and two slots cannot express a 70/20/10 split. Capacity sizes Now; the mix is a portfolio target.
- **Portfolio across the 8 non-cut items, actual:** Core 5 (62%) · Adjacent 2 (25%) · Explore 1 (12%). The backlog has no other explore bets.
- **Lane sizes:** Now 2 items, Next 2 items, Later 4 items, so Later stays larger than Next.

### Prerequisite (not scored)

- **Pre-pilot baseline:** compliance time per coordinator and compliance error rate for the 2 weeks before pilot start, for the 3 accounts. The CS lead signs off the baseline before pilot week 1. This is a measurement prerequisite, not a feature.

### Open items

- B2's request source is not in the Lab 1 table. Confirm the origin before the QA review.

## PRD snippets

_The key elements of your simplified PRD._

_____

## Wireframes / prototype

_A visual or interactive model of your proposed solution._

_[screenshot or link to your prototype]_
