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

**Title:** B1a · One-Click Compliance Checklist, v1 (pilot) · **Author:** Me, Senior Product Manager · **Status:** Draft · **Target:** High-Fidelity Prototype

### 1. The big picture

**Vision:** A coordinator completes a compliance check by confirming a pre-filled record and reviewing only the exceptions.

**Press release (draft).** Fleet coordinators spend 14.6 minutes on each compliance check, against a 3.0-minute benchmark, and only 48% of coordinators reach that step at all. Our data does not show where the rest go; M2 research shows dispatch coordination already runs through a WhatsApp group. The One-Click Compliance Checklist moves the data a coordinator already has in the dispatch record into the checklist, so the coordinator no longer re-keys it. Clean records show as a summary; only missing, invalid, or rule-failing fields need attention.

The pilot runs at three accounts for four weeks, then a two-week readout. Every coordinator confirms the same compliance record as today, so managers and auditors see no change in what is stored. Only the time to produce it changes.

**Success metrics**
- **Primary:** average compliance-check time per coordinator, 14.6 min → ≤10.2 min (−30%), measured from logged start and end times, judged at the week-6 go/no-go.
- **Guardrail:** compliance error rate must not rise above the 2-week pre-pilot baseline.

### 2. The details

**User stories**

1. **As a** fleet coordinator, **I want** the checklist pre-filled from the dispatch record, **so that** I stop re-keying driver, vehicle, route, and shift data.
   - Given a dispatch record with mapped fields, when I open the check, then each mapped field is filled and carries a source label.
   - Given a mapped field is empty in the dispatch record, when I open the check, then it appears as an exception and is not guessed.

2. **As a** fleet coordinator, **I want** only exceptions to need my attention, **so that** clean checks do not need line-by-line review.
   - Given a check with no exceptions, when I open it, then all fields appear in a collapsed clean summary I can expand.
   - Given a check with exceptions, when I open it, then exceptions appear first with the reason (missing, invalid, or failed a mandatory-field rule).

3. **As a** fleet coordinator, **I want** to confirm a check with one explicit action after seeing a summary, **so that** I complete a pass quickly and know exactly what I am confirming.
   - Given all exceptions are resolved, when I press Confirm, then a summary of every field and its value appears before anything is saved.
   - Given I accept the summary, when I press Confirm, then the compliance record saves with today's fields only, and the confirm event, elapsed time, and edited-field flags go to the measurement log.
   - Given I confirmed by mistake, when I press Undo on the confirmation screen, then the check returns to the checklist with my edits and original start time kept, the saved record is marked undone and retained (not deleted), and an "undone" event is logged.
   - Given I confirm again after Undo, then elapsed time runs from the original open to the final confirm.

**Screens to build (exactly 3)**

1. **Entry point: today's checks.** List of the coordinator's checks for the day, with a count of checks ready and a count with exceptions. Elements: check list, status badge (Ready / Needs attention), "Start check" button per row.
2. **Feature core: the checklist.** Elements: exceptions panel at top (each exception with its reason and an input), collapsed clean-summary row with a count and expand control, source label on each pre-filled value, "Review and confirm" button (disabled while any exception remains), confirm summary panel (every field and value, Confirm and Back actions).
3. **Success / confirmation.** Elements: confirmation message, elapsed time for the check, Undo button (same session only), "Next check" button, link back to the entry point.

**Functional requirements (from Must Have)**

1. **FR1 · Pre-fill.** 100% of dispatch-record fields that are mapped to the checklist are pre-filled, and each carries a source label. No mapped field is filled by inference.
2. **FR2 · Exception definition.** A field is an exception if it is missing, invalid, or fails a mandatory-field rule. Exceptions are listed first. Clean items remain visible in the collapsed summary; none are hidden.
3. **FR3 · Mandatory-field block.** Submit is blocked while any field marked required in the account's current compliance checklist is empty or invalid. Required fields are read from the account's checklist configuration, not hard-coded. "Empty" means blank after trimming whitespace; values are trimmed before validation.
4. **FR4 · Explicit confirm.** Confirm is a separate action that follows a summary of all fields. Nothing auto-submits. Confirm is disabled while any exception remains.
5. **FR5 · Record parity.** The saved compliance record keeps today's fields only: no timestamps and no measurement data are written to it. Zero new stored fields and zero changed fields. Managers and audits see no change. (Whether today's record already holds timestamps is an open item.)
6. **FR6 · Measurement log.** Timing (start on open, end on confirm), coordinator ID, edited-field flags, and undo and abandon events go to a separate measurement log, per coordinator and per check, so compliance time can be measured against the baseline.
7. **FR7 · Compliance rules unchanged.** The set of required checks and the content of each rule are not modified by this feature.

**Smart behaviors (If / Then)**

| Situation | Outcome |
|---|---|
| All mapped fields are valid and present | Fields collapse into the clean summary; "Review and confirm" is enabled after exceptions are cleared (none here). |
| A required field is empty in the dispatch record | It appears as an exception at the top; "Review and confirm" is disabled; focus moves to the first exception. |
| A pre-filled value fails validation | It appears as an exception with the failure reason. The value is not auto-corrected. |
| The coordinator edits a pre-filled value | Its source label changes to "Edited by coordinator." The edit is included in the confirm summary. If the value is restored to the original, the label returns to "From dispatch record." The clean-fields panel stays open. |
| The coordinator presses Review and confirm | The summary of all fields appears. Nothing is saved yet. |
| The coordinator presses Confirm | The compliance record saves with today's fields only. The confirm event, elapsed time, and edited-field flags go to the measurement log. The confirmation screen shows the elapsed time from the original open. |
| The coordinator leaves before confirming | The check stays unconfirmed. No record is saved, the start time is discarded, and an "abandoned" event is logged. |
| The coordinator presses Undo on the confirmation screen | The check returns to the checklist with edits and the original start time kept. The saved record is marked undone and retained, and an "undone" event is logged. |
| The coordinator confirms again after Undo | Elapsed time runs from the original open to the final confirm. The new save is marked active; the undone record stays retained. |

**Technical constraints (what not to build)**
- No external APIs. Pre-fill reads only the dispatch record already in the app.
- No login or authentication screens. The prototype runs as a single page.
- State held with `useState` only. No persistence, no local storage, no server calls.
- No AI or model inference for any field value.
- No change to the compliance record schema or to required-check rules.

### 3. The logistics

**Features out (from Won't Have)**
- AI auto-fill of uncertain fields (parked; needs model calls and carries hallucination risk on compliance data).
- PDF audit export (B9, Later).
- Mobile layout (B4, Cut).
- Step progress indicator (B5, separate Now quick win, not part of this PRD).
- Driver alert notifications (B6, Later).
- Report auto-fill (B2, Later).
- Per-account admin configuration of checklists (B1, Next).
- Auto-submit without coordinator confirmation.
- In-app training (B10, Cut).
- Changing which checks are required or the content of compliance rules.

**Edge cases**
- **Unhappy path: dispatch record missing a mapped field.** The field shows as an exception. It is never defaulted to a guessed value.
- **Unhappy path: invalid pre-filled value.** Exception with reason. No silent correction.
- **Unhappy path: coordinator leaves mid-check.** Unconfirmed; no partial record saved; start time discarded; logged as abandoned and excluded from the average.
- **Unhappy path: whitespace-only value.** Trimmed before validation, so a value that is blank after trimming counts as missing and blocks submit.
- **Unhappy path: Undo after moving on.** Undo is offered on the confirmation screen only. Once the coordinator presses Next check, a wrong save is not reversed in the prototype; the retained record and the correction path are an open item.
- **Safety and hallucination guard.** Pre-fill copies values from the dispatch record only. If a value is absent, the field stays empty and blocks submit. No value is generated or inferred.
- **Rubber-stamp risk.** Confirm is per check in v1. Batch confirm (Could Have) is deferred because it raises the risk of approving checks without reading them.

**Decision log**
1. **Pre-fill only from the record, never inferred.** This keeps AI and inference out of v1. It protects the error-rate guardrail, because a wrong inferred value in a compliance record is a worse outcome than a few extra seconds of typing.
2. **Confirm per check, not batch, in v1.** This keeps each compliance decision tied to a visible summary. Batch confirm waits until the pilot shows the per-check flow saves time without a rise in errors.

**Evals (3 targets)**
1. **Time-on-task (primary):** average compliance-check time per coordinator ≤10.2 min, from logged start and end times, against the 14.6-min baseline.
2. **Safety trigger:** 0 saved records with a mandatory-field violation or an inferred value. Any occurrence stops the pilot.
3. **Record parity and error rate:** 100% of saved records match today's schema in a field-by-field check, and compliance error rate is not above the pre-pilot baseline.

**Open items**
- **Assumption to validate:** the time sink is re-keying and line-by-line review. The 14.6-min total has no step breakdown in our files. The 2-week pre-pilot baseline should capture time per field or per step to confirm or replace this assumption.
- **Per-account mandatory-field rules:** owned by the CS lead. Required fields in the prototype are illustrative only.
- **Measurement unit:** The 14.6-min baseline is the Log Compliance Checks step in Snapshot 2, but FR6 logs time per check. Define the unit, and take the pre-pilot baseline in the same unit before judging −30%.
- **Abandoned checks:** Leaving mid-check discards the start time, so abandoned checks are excluded from the average. Track them as a separate count.
- **Undo audit trail:** Decide whether Undo keeps an audit-trail entry. A saved compliance record must not be silently deleted.
- **"Compliance error rate" definition:** Not defined or baselined in our files. CS lead to define it before the baseline is taken.
- **Dispatch-to-checklist field mapping:** Not in our files. Owner: engineering and the CS lead.
- **Timestamps in today's record:** Confirm with engineering whether today's compliance record already contains timestamps. If it does, its existing fields stay as they are, and the measurement log stays separate.

## Wireframes / prototype

_A visual or interactive model of your proposed solution._

**Prototype:** [https://aredondovillalobos-medallia.github.io/pm-final-project/04-roadmap/prototype.html](https://aredondovillalobos-medallia.github.io/pm-final-project/04-roadmap/prototype.html). It demonstrates the core flow: pre-filled checklist, exceptions-only review, explicit confirm with a summary, and logged time per check.
