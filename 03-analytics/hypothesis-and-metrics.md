# Hypothesis & Success Metrics

> **Module 3 · ★ Deliverable 3.** Repo file `03-analytics/hypothesis-and-metrics.md` — part of your submission.
> Do the lab in the **Module 3 · Exercise Guide** (linked from the Module 3 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It feeds the **Problem, Value & Hypothesis** slide of your Module 6 final deck.

## Finalized product hypothesis

> Based on coordinator workflow data (compliance checks take 14.6 min vs a 3.0-min benchmark, with only 48% of coordinators reaching that step) and M2 evidence that dispatchers run real coordination off-platform (UXR-02), I believe that streamlining the compliance-check step for fleet coordinators will result in less time lost to manual workarounds, as measured by a 30% reduction in average compliance-check time. I will protect Manager Compliance CSAT (3.9) and will make a go/no-go decision after 6 weeks.

## Success metrics

| Metric | Type | Target | Why it matters |
|---|---|---|---|
| Compliance-check time per coordinator (fixed cohort) | Primary | 14.6 → ≤10.2 min | Direct measure of the friction being addressed |
| Manual workaround minutes per day | Co-primary (outcome) | 31 → _target to be set_ | Measures the time lost to off-platform workarounds, which is the strategic outcome |
| Workflow completion rate through Shift Handoff | Secondary | 31% → _target to be set_ | Shows whether more coordinators complete the daily workflow in RouteLogic |
| Compliance completeness / error rate | Guardrail | _baseline to be set_ | Protects against speed gained by skipping or simplifying required fields |
| Manager Compliance CSAT | Guardrail | ≥ 3.9 | Protects manager satisfaction with compliance outputs |
| Core Dispatch CSAT | Guardrail | _baseline to be set_ (currently 4.1) | Protects the step coordinators already rate highly |
| Coordinator NPS | Long-term (outside 6-week window) | +18 → restore toward baseline; currently −12 | Tracks whether the outcome restores coordinator loyalty |
| Enterprise churn risk | Long-term (outside 6-week window) | _baseline to be set_ | Tracks whether complexity-driven churn risk declines |

## Evidence reconciliation

### Snapshot 1 reflection

Partly. Coordinators concentrate on three core features (Dispatch Board 91%, Optimizer 85%, Compliance 77%) while AI Predictive ETAs sit at 23% and Financial Reporting at 8%, which supports the "layers they don't use" story. But Scheduling (42%) doesn't match my M2 moment of misery, which was dispatch lag, not scheduling. The real signal is Compliance: high use (77%) but high friction (Snapshot 3), so my persona's frustration may sit in a different part of the toolset than I assumed.

### Snapshot 2 reflection

Partly confirms, partly redirects. Confirms: coordinators lose 23 points at route assignment (94% to 71%) and take 8.2 vs 4.0 min (+4.2), and the total time gap across steps (29.8 min, my calculation) matches the 31 min/day lost to workarounds. Redirects: the largest gap is Compliance (14.6 vs 3.0 min, 39% of the gap), followed by Handoff (+6.8) and Report (+6.7). Compliance, handoff and report are 84% of the lost time. My M2 research never named compliance, and the data doesn't measure dispatch lag, so I'm pivoting my focus and flagging compliance for qualitative validation.

### Snapshot 3 reflection

Coordinators x Compliance (2.2, Weak) most directly maps to the friction the data supports. Reporting (1.3) is lower, but reporting is a manager-owned workflow. Core Dispatch is Strong (4.1), so my M2 dispatch frustration is hidden in this average. The urgency is real: Coordinator NPS fell from +18 to -12, daily time lost rose from ~9 to 31 min, and 4 of 5 accounts cite complexity as a churn reason (small sample, directional). This supports my M1 hook about enterprise defection.
