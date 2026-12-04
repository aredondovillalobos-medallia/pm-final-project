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
| B5 | Step Progress Indicator | 4 | 1 | Quick Win | Core | Now | Does not move compliance-check time directly; it moves the supporting metric (handoff completion 31% → ≥38%). The causal link is unproven, so the pilot must test it. |
| B1 | One-Click Compliance Checklist, full rollout | 5 | 4 | Major Project | Core | Next | Scales v1 to all accounts only after the pilot shows ≤10.2 min with guardrails held. |
| B3 | Shift Handoff Wizard | 4 | 3 | Major Project | Core | Next | Supports the primary metric indirectly: it reuses the B1 compliance checklist data, so it only works once B1 cuts compliance time; its own metric is handoff completion (31% → ≥38%). |
| B2 | Smart Daily Report Auto-Fill | 4 | 4 | Major Project | Core | Later | The daily report is a coordinator step, so it sits in the core workflow; high effort keeps it behind the compliance step this cycle. |
| B6 | Driver Alert Notifications | 4 | 3 | Major Project | Adjacent | Later | Would end the WhatsApp workaround caused by 8–15 min reassignment lag (BUG-2044), but it does not move the compliance-time metric. |
| B7 | Contextual AI ETA Display | 2 | 2 | Fill-In | Explore | Later | Unproven feature: adoption is 23% for Coordinators and 11% for Drivers (Snapshot 1); no link to compliance time. |
| B9 | Compliance Audit Trail Export | 3 | 2 | Fill-In | Adjacent | Later | Regulatory export; does not change the compliance-time metric. |
| B4 | Mobile-First Coordinator Dashboard | 3 | 5 | Time Sinker | Adjacent | Cut | Highest effort on the list; no coordinator research in M2/M3 asks for mobile; B1a fixes the compliance step itself. |
| B8 | Fleet Analytics Manager View | 2 | 4 | Time Sinker | Adjacent | Cut | Exec drill-down sits outside the coordinator anchor and adds no coordinator metric movement this cycle. |
| B10 | In-App Coordinator Training | 2 | 3 | Time Sinker | Core | Cut | Training teaches users to navigate friction instead of removing it; the CS lead covers the 3 pilot accounts directly. |

### Now

Capacity: one major project (first shippable version) plus one quick win.

- **B1a · One-Click Compliance Checklist, v1 (Major Project, Core).** Ships a checklist pre-filled from the dispatch record, with one-click confirm, for the 3 pilot accounts. Out of scope: audit export, mobile layout. **Done:** live at all 3 pilot accounts and per-coordinator compliance time comparable to the baseline; the ≤10.2 min target and guardrails are judged at the week-6 go/no-go.
- **B5 · Step Progress Indicator (Quick Win, Core).** Ships a step indicator in the dispatch workflow at the 3 pilot accounts, with completion tracked per step. **Done:** live at the 3 pilot accounts in week 1, so the readout can read handoff completion against 31% → ≥38%. *Request source:* M3 Funnel.

Pilot prerequisite (not scored): 2-week pre-pilot baseline of compliance time and error rate for the 3 accounts, CS lead signs off before pilot week 1.

### Next

- **B1 · One-Click Compliance Checklist, full rollout (Major Project, Core).** Scope: extend v1 to all accounts with admin configuration and error-rate monitoring, gated on pilot results.
- **B3 · Shift Handoff Wizard (Major Project, Core).** Scope: guided handoff that reuses the compliance checklist data, targeting handoff completion of ≥38%.

### Later

- **B2 · Smart Daily Report Auto-Fill (Major Project, Core).** Outcome: the coordinator daily report is pre-filled and reviewed in one step. *Request source:* M3 Data.
- **B6 · Driver Alert Notifications (Major Project, Adjacent).** Outcome: route reassignments reach drivers in seconds, not 8–15 minutes, so dispatchers stop relaying changes through WhatsApp. *Request source:* BUG-2044 (Critical), UXR-02, UXR-09 ("I can't trust the board").
- **B7 · Contextual AI ETA Display (Fill-In, Explore).** Outcome: predictive ETA is visible inline where coordinators already work, if adoption justifies it. *Request source:* M3 Adoption.
- **B9 · Compliance Audit Trail Export (Fill-In, Adjacent).** Outcome: audit requests are answered with a one-click PDF. *Request source:* Legal/CS.

### Cut List

| ID | Feature | Reason |
|---|---|---|
| B4 | Mobile-First Coordinator Dashboard | Highest effort on the list; no coordinator research in M2/M3 asks for mobile; B1a fixes the compliance step itself. |
| B8 | Fleet Analytics Manager View | Time Sinker. The exec drill-down sits outside the coordinator anchor and adds no coordinator metric movement this cycle. Demand exists (managers rate Reporting 4.5; 86% use the Financial Reporting Suite), but that points at reporting (B2), not a new exec dashboard. |
| B10 | In-App Coordinator Training | Training teaches users to navigate friction instead of removing it; the CS lead covers the 3 pilot accounts directly. |

### Now lane mix (70 / 20 / 10)

- **Now lane, actual:** Core 100% (B1a, B5) · Adjacent 0% · Explore 0%. **This does not match 70 / 20 / 10.** Now holds one major project and one quick win, and two slots cannot express a 70/20/10 split. Capacity sizes Now; the mix is a portfolio target.
- **Portfolio across the 8 non-cut items, actual:** Core 5 (62%) · Adjacent 2 (25%) · Explore 1 (12%). The backlog has no other explore bets.
- **Lane sizes:** Now 2 items, Next 2 items, Later 4 items, so Later stays larger than Next.

### Open items

- 4-week live pilot + 2-week readout, go/no-go at week 6.

## PRD snippets

_The key elements of your simplified PRD._

_____

## Wireframes / prototype

_A visual or interactive model of your proposed solution._

_[screenshot or link to your prototype]_
