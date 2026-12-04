# Hypothesis & Success Metrics

> **Module 3 · ★ Deliverable 3.** Repo file `03-analytics/hypothesis-and-metrics.md` — part of your submission.
> Do the lab in the **Module 3 · Exercise Guide** (linked from the Module 3 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It feeds the **Problem, Value & Hypothesis** slide of your Module 6 final deck.

## Finalized product hypothesis

> Based on coordinator workflow data (compliance checks take 14.6 min vs a 3.0-min benchmark, with only 48% of coordinators reaching that step) and M2 evidence that dispatchers run real coordination off-platform (UXR-02), I believe that streamlining the compliance-check step for fleet coordinators will result in less time lost to manual workarounds, as measured by a 30% reduction in average compliance-check time. I will protect Manager Compliance CSAT (3.9) and will make a go/no-go decision after 6 weeks.

## Success metrics

| Metric | Role | Baseline | Target | Source / basis |
|---|---|---|---|---|
| Avg compliance-check time per coordinator | Primary success (initiative signal) | 14.6 min | ≤ 10.2 min (−30%) | Snapshot 2; target is a proposed bet |
| Shift Handoff completion | Supporting | 31% | ≥ 38% | Snapshot 2; derived: compliance-to-handoff conversion 65% → 80% at current 48% reach |
| Daily time lost to manual workarounds | Outcome | 31 min/day | ≤ 27 min/day | Snapshot 3; derived: 31 − 4.4 min saved on compliance step (assumes 1:1) |
| Coordinator Core Dispatch CSAT | Guardrail | 4.1 | ≥ 4.1 | Snapshot 3 |
| Manager Compliance CSAT | Guardrail | 3.9 | ≥ 3.9 | Snapshot 3 |
| Compliance error rate | Guardrail | Not in sample data; measure 2 weeks pre-pilot | No increase vs. baseline | Decision, not data |

## Evidence reconciliation

### Snapshot 1 reflection

Partly. Coordinators concentrate on three core features (Dispatch Board 91%, Optimizer 85%, Compliance 77%) while AI Predictive ETAs sit at 23% and Financial Reporting at 8%, which supports the "layers they don't use" story. But Scheduling (42%) doesn't match my M2 moment of misery, which was dispatch lag, not scheduling. The real signal is Compliance: high use (77%) but high friction (Snapshot 3), so my persona's frustration may sit in a different part of the toolset than I assumed.

### Snapshot 2 reflection

Partly confirms, partly redirects. Confirms: coordinators lose 23 points at route assignment (94% to 71%) and take 8.2 vs 4.0 min (+4.2), and the total time gap across steps (29.8 min, my calculation) matches the 31 min/day lost to workarounds. Redirects: the largest gap is Compliance (14.6 vs 3.0 min, 39% of the gap), followed by Handoff (+6.8) and Report (+6.7). Compliance, handoff and report are 84% of the lost time. My M2 research never named compliance, and the data doesn't measure dispatch lag, so I'm pivoting my focus and flagging compliance for qualitative validation.

### Snapshot 3 reflection

Coordinators x Compliance (2.2, Weak) most directly maps to the friction the data supports. Reporting (1.3) is lower, but reporting is a manager-owned workflow. Core Dispatch is Strong (4.1), so my M2 dispatch frustration is hidden in this average. The urgency is real: Coordinator NPS fell from +18 to -12, daily time lost rose from ~9 to 31 min, and 4 of 5 accounts cite complexity as a churn reason (small sample, directional). This supports my M1 hook about enterprise defection.
