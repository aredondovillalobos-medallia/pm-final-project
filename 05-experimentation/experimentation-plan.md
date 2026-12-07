# A/B Experiment Brief, RouteLogic (B2B)

## Parameters
| Parameter | Decision |
|---|---|
| Feature under test | B1a – One-Click Compliance Checklist v1: The checklist is automatically pre-filled with information from the dispatch record. Fields that are missing, invalid, or do not meet compliance rules are displayed first, while valid fields are grouped in a collapsed summary showing their data sources. The coordinator reviews a summary of all fields and confirms the checklist in one action. The saved compliance record remains unchanged from today's version, and timing data is captured in a separate measurement log (PRD FR1–FR7). |
| Persona | Fleet coordinators or dispatchers at regional fleets or mid-sized 3PLs who manage the daily dispatch workflow from start to finish. The test population includes coordinators at the three pilot accounts. |
| Expected outcome | Coordinators complete compliance checks faster without more errors. Less time lost to manual workarounds is tracked as a secondary outcome (daily time lost, day-28 survey), not as the decision metric; coordination in outside tools such as WhatsApp is not instrumented in v1. |
| Primary success metric | Average compliance-check time per coordinator, measured in minutes from the moment the checklist is opened until it is confirmed, using timestamps from the measurement log. Abandoned checks are tracked separately and excluded from the average. Start event: the coordinator opens the compliance step. End event: the successful save of the compliance record (the existing save in control, Confirm in the variant). The same events are logged in both arms. |
| Baseline rate | 14.6 minutes (Snapshot 2, "Log Compliance Checks"), compared to a benchmark of 3.0 minutes. This is the baseline for planning purposes only. It will be replaced by the actual baseline collected during the two weeks before the pilot, using the same unit of measurement |
| Guardrail metric | Compliance error rate (definition owned by the CS lead; not defined in our files) |
| Guardrail boundary | Must not exceed control by more than +10% relative (placeholder; recalibrate in absolute terms from the pre-pilot baseline).  Hard stop: any saved record with a mandatory-field violation or an inferred value |
| Second guardrail | Abandoned-check rate: Must not exceed control by more than +15% relative (placeholder; recalibrate in absolute terms from the pre-pilot baseline).  This guardrail ensures that the improvement in average compliance-check time is not achieved by abandoning more complex checks, since abandoned checks are excluded from the average. |
| Minimum Detectable Effect | 30% reduction (4.4 min): 14.6 to 10.2 min or less; floor from hypothesis-and-metrics.md |
| Sample size per arm | About 44 coordinators per arm (88 total), assuming an SD of about 7.3 min (50% of the mean), 80% power, 5% significance; range 21 (SD 5) to 82 (SD 10). Computed with the continuous-metric formula because the builder's calculator is for percentage metrics; replace the SD with the pre-pilot baseline SD. The SD is the SD of per-coordinator mean check time. Eligible coordinators have at least one scheduled check in the window. Power is about 80% at a 30% reduction, 47% at 20% and 15% at 10%; the 95% interval is about plus or minus 3.05 min at this size, so results in the 10-29% band are inconclusive and lead to a larger re-test. |
| Traffic split | 50/50, randomized by coordinator (not by check), stratified by account |
| Test duration | 28 days (4 full weekly cycles) |
| Significance threshold | p < 0.05 (95%), two-sided, no deviation |

## Control vs. Variant
- **Control (A):** In the current compliance workflow, coordinators manually re-enter driver, vehicle, route, and shift information from the dispatch record and review it line by line.
  - Snapshot 2 shows that this step takes 14.6 minutes compared to a benchmark of 3.0 minutes. The additional 11.6 minutes account for around 39% of the total workflow time gap (29.8 minutes). Only 48% of coordinators reach this step, and Coordinator Compliance CSAT is 2.2.
  - Research also shows that coordinators already rely on a WhatsApp group to manage dispatch activities (UXR-02).
- **Variant (B):** The One-Click Compliance Checklist v1 replaces the current compliance step.
  - User flow:
    - Screen 1 – Daily checks: Displays today's compliance checks with Ready or Needs Attention status indicators.
    - Screen 2 – Checklist review: Displays exceptions at the top and valid fields in a collapsed summary with data source labels. The "Review and confirm" button remains disabled until all exceptions are resolved. The coordinator then reviews a summary of all fields and can select Confirm or Back.
    - Screen 3 – Confirmation: Displays the elapsed time and provides an Undo option within the same session.
  - Functional requirements:
    - FR1: Pre-fill 100% of mapped fields without inferring values.
    - FR2: Display exceptions first.
    - FR3: Prevent confirmation when mandatory fields are empty after trimming spaces.
    - FR4: Require explicit confirmation from the coordinator.
    - FR5: Keep the existing compliance record structure unchanged.
    - FR6: Capture measurement data in a separate log.
    - FR7: Keep existing compliance rules unchanged.
  - Test limitation: B1a is a single feature, but all its components will be released together. If the test is successful, we will be able to measure the overall impact but not identify which individual component contributed most to the improvement.
- **Held constant (isolation check):** Both control and treatment groups will have the same:
  - Application version and release.
  - Dispatch record data and field mapping.
  - Required checks and compliance rules (FR7).
  - Compliance record structure (FR5).
  - Dispatch Board, Route Optimizer, Shift Handoff, and Daily Report workflows.
  - Notifications and WhatsApp coordination channel.
  - Onboarding and briefing provided by the CS lead.
  - Time tracking through the measurement log.

The only visible difference between the two groups will be the compliance step experience (entry list, checklist and confirmation).

Risks to manage: Coordinators assigned to different groups within the same account may share tips, potentially influencing the results. Providing additional training only to the treatment group could also affect the outcome, making it difficult to determine whether the improvement comes from the new UI or the training.

## Hypothesis
> I believe that the One-Click Compliance Checklist v1 (pre-filled, exceptions-first, explicit confirm) for fleet coordinators at the 3 pilot accounts will result in faster compliance checks (a proxy for less time lost to manual workarounds), as measured by a 30% reduction (4.4 min, 14.6 to 10.2 min or less) in average compliance-check time per coordinator within 28 days. We will protect the compliance error rate (no more than +10% relative to control) and the abandoned-check rate (no more than +15% relative) throughout the test.

## Shipping criteria
> Decision rule, evaluated once at day 28: intent-to-treat, coordinator-level, two-sided test, account as a stratification factor.
> SHIP when all hold: the reduction in mean per-coordinator check time is at least 4.4 min (30%) at p < 0.05; the compliance error rate stays within the absolute margin equal to +10% relative of the control baseline (margin set from the pre-pilot baseline), with the interval reported; abandonment stays within +15% relative; zero saved records violate a mandatory-field rule or contain an inferred value (checked on 100% of records); and no account's effect points the opposite way. SHIP means: keep B1a on for all pilot-account coordinators and proceed to the B1 rollout plan, confirmed at the week-6 go/no-go.
> ITERATE when the point estimate is a 10-29% reduction, or meets the MDE but p is 0.05 or higher, and all guardrails hold: ship nothing; the PM names the v1.1 change, owner and date at the readout; re-test with a sample sized to the observed effect and SD.
> INVESTIGATE when the primary meets the MDE but a guardrail fails, or accounts diverge: no new build until the root cause is found; the PM and CS lead decide within two weeks.
> KILL when the point estimate is a reduction under 10% or an increase. The 95% interval is reported with the decision; if its upper bound still reaches the 4.4-min target, the readout records the result as inconclusive and the PM may choose one ITERATE with a larger sample before killing (the choice and reason are logged).
> Stop during the test, without waiting for day 28: any saved record with a mandatory-field violation or an inferred value. Safety is monitored continuously; the primary metric is not reviewed before day 28.
> The read date is fixed at day 28. The 2-week readout and go/no-go follow at week 6.

## Analysis plan
Intent-to-treat, coordinator-level, two-sided test, account as a stratification factor. Pre-registered sensitivity analysis: abandoned checks counted at a cap. Abandonment is evaluated on the same population as the primary metric. Exploratory diagnostics, not decision criteria: time by exception count and pre-fill coverage against time. The compliance error rate has no statistical non-inferiority claim at this sample size; the hard stop is the binding safety rule, and the error-rate interval is reported with the decision. The margin is set in absolute terms from the pre-pilot baseline.

## Open items and assumptions

1. **Pilot sample reachability:** The coordinators at the 3 pilot accounts are not yet identified. Confirm that the 44-per-arm sample (88 total) can be reached across those accounts before the test starts.
2. **Pre-pilot baseline:** The baseline must report mean, standard deviation, and the same unit as the primary metric (minutes, from checklist open to confirm). The 14.6-minute figure is a planning placeholder only.
3. **Compliance error rate:** The definition and baseline are owned by the CS lead. They must be provided before the guardrail can be measured.
4. **Tolerances:** The +10% (compliance error rate) and +15% (abandoned-check rate) thresholds are placeholders. Recalibrate both in absolute terms from the pre-pilot baseline.
5. **Contamination within accounts:** Pilot coordinators are asked not to discuss the new checklist across teams during the 28 days, the CS lead logs any reported sharing, and the readout compares the effect within and across accounts as a sensitivity check.
6. **Equal briefing:** Both arms receive the same briefing from the CS lead, so training is not a difference between arms.
7. **Bundled variant:** The variant combines several parts of one feature (FR1–FR7). The result measures the feature as a whole and cannot attribute the lift to any single component.
8. **Measurement log in both arms:** The measurement log must run in both control and variant so that the primary metric and abandoned-check rate are captured the same way in each arm.
9. **CSAT guardrails:** Manager Compliance CSAT (baseline 3.9) and Coordinator Core Dispatch CSAT (baseline 4.1) are monitored and reported at the readout only; they are not decision-binding because the survey sample is too small. Coordinator Compliance CSAT (baseline 2.2) is tracked as an outcome, not a guardrail. The day-14 3-question manager pulse is the instrument for Manager Compliance CSAT; monitoring only, reported at the readout.
10. **Method:** Feature-flagged A/B test, randomized at the coordinator level.
11. **Reach and duration:** the pre-pilot baseline must give checks per coordinator per day and the share of coordinators with at least one check; the sample is re-run from that and from the SD.
12. **Secondary outcome:** the day-28 daily-time-lost survey is monitoring only.
