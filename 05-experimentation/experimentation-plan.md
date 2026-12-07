# A/B Experiment Brief, RouteLogic (B2B)

## Parameters
| Parameter | Decision |
|---|---|
| Feature under test | B1a – One-Click Compliance Checklist v1: The checklist is automatically pre-filled with information from the dispatch record. Fields that are missing, invalid, or do not meet compliance rules are displayed first, while valid fields are grouped in a collapsed summary showing their data sources. The coordinator reviews a summary of all fields and confirms the checklist in one action. The saved compliance record remains unchanged from today's version, and timing data is captured in a separate measurement log (PRD FR1–FR7). |
| Persona | Fleet coordinators or dispatchers at regional fleets or mid-sized 3PLs who manage the daily dispatch workflow from start to finish (Module 2). The test population includes coordinators at the three pilot accounts. |
| Expected outcome | Coordinators spend less time on manual workarounds and complete compliance checks faster without increasing the error rate. |
| Primary success metric | Average compliance-check time per coordinator, measured in minutes from the moment the checklist is opened until it is confirmed, using timestamps from the measurement log. Abandoned checks are tracked separately and excluded from the average. |
| Baseline rate | 14.6 minutes (Snapshot 2, "Log Compliance Checks"), compared to a benchmark of 3.0 minutes. This is the baseline for planning purposes only. It will be replaced by the actual baseline collected during the two weeks before the pilot, using the same unit of measurement |
| Guardrail metric | Compliance error rate (definition owned by the CS lead; not defined in our files) |
| Guardrail boundary | Must not exceed control by more than +10% relative (placeholder; recalibrate in absolute terms from the pre-pilot baseline).  Hard stop: any saved record with a mandatory-field violation or an inferred value |
| Second guardrail | Abandoned-check rate: Must not exceed the control group's rate by more than 15% (relative increase). This is a provisional threshold that will be adjusted based on the pre-pilot baseline.  This guardrail ensures that the improvement in average compliance-check time is not achieved by abandoning more complex checks, since abandoned checks are excluded from the average. |
| Minimum Detectable Effect | -4.4 min |
| Sample size per arm | 44 coordinators per arm |
| Traffic split | 50/50 |
| Test duration | 28 days (4 full weekly cycles) |
| Significance threshold | p < 0.05 (95%), two-sided, no deviation |

## Control vs. Variant
- **Control (A):** In the current compliance workflow, coordinators manually re-enter driver, vehicle, route, and shift information from the dispatch record and review it line by line.

Snapshot 2 shows that this step takes 14.6 minutes compared to a benchmark of 3.0 minutes. The additional 11.6 minutes account for around 39% of the total workflow time gap (29.8 minutes). Only 48% of coordinators reach this step, and Coordinator Compliance CSAT is 2.2.
Research also shows that coordinators already rely on a WhatsApp group to manage dispatch activities (UXR-02).
- **Variant (B):** The One-Click Compliance Checklist v1 replaces the current compliance step.

User flow:

Screen 1 – Daily checks: Displays today's compliance checks with Ready or Needs Attention status indicators.

Screen 2 – Checklist review: Displays exceptions at the top and valid fields in a collapsed summary with data source labels. The "Review and confirm" button remains disabled until all exceptions are resolved. The coordinator then reviews a summary of all fields and can select Confirm or Back.

Screen 3 – Confirmation: Displays the elapsed time and provides an Undo option within the same session.

Functional requirements:

FR1: Pre-fill 100% of mapped fields without inferring values.

FR2: Display exceptions first.

FR3: Prevent confirmation when mandatory fields are empty after trimming spaces.

FR4: Require explicit confirmation from the coordinator.

FR5: Keep the existing compliance record structure unchanged.

FR6: Capture measurement data in a separate log.

FR7: Keep existing compliance rules unchanged.

Test limitation: B1a is a single feature, but all its components will be released together. If the test is successful, we will be able to measure the overall impact but not identify which individual component contributed most to the improvement.
- **Held constant (isolation check):** Both control and treatment groups will have the same:

Application version and release.

Dispatch record data and field mapping.

Required checks and compliance rules (FR7).

Compliance record structure (FR5).

Dispatch Board, Route Optimizer, Shift Handoff, and Daily Report workflows.

Notifications and WhatsApp coordination channel.

Onboarding and briefing provided by the CS lead.

Time tracking through the measurement log.

The only visible difference between the two groups will be the compliance step UI.

Risks to manage: Coordinators assigned to different groups within the same account may share tips, potentially influencing the results. Providing additional training only to the treatment group could also affect the outcome, making it difficult to determine whether the improvement comes from the new UI or the training.

## Hypothesis
> I believe that B1a – One-Click Compliance Checklist v1: The checklist is automatically pre-filled with information from the dispatch record. Fields that are missing, invalid, or do not meet compliance rules are displayed first, while valid fields are grouped in a collapsed summary showing their data sources. The coordinator reviews a summary of all fields and confirms the checklist in one action. The saved compliance record remains unchanged from today's version, and timing data is captured in a separate measurement log (PRD FR1–FR7). for Fleet coordinators or dispatchers at regional fleets or mid-sized 3PLs who manage the daily dispatch workflow from start to finish (Module 2). The test population includes coordinators at the three pilot accounts. will result in Coordinators spend less time on manual workarounds and complete compliance checks faster without increasing the error rate., as measured by a -4.4 min change in Average compliance-check time per coordinator, measured in minutes from the moment the checklist is opened until it is confirmed, using timestamps from the measurement log. Abandoned checks are tracked separately and excluded from the average. within 28 days (4 full weekly cycles). We will protect Compliance error rate (definition owned by the CS lead; not defined in our files) throughout the test.

## Shipping criteria
> We will **ship** if Average compliance-check time per coordinator, measured in minutes from the moment the checklist is opened until it is confirmed, using timestamps from the measurement log. Abandoned checks are tracked separately and excluded from the average. improves by ≥ -4.4 min at p < 0.05 (95%), two-sided, no deviation and Compliance error rate (definition owned by the CS lead; not defined in our files) does not reach Must not exceed control by more than +10% relative (placeholder; recalibrate in absolute terms from the pre-pilot baseline).  Hard stop: any saved record with a mandatory-field violation or an inferred value after 28 days (4 full weekly cycles).
> We will **iterate** if direction is positive but lift is below the MDE.
> We will **kill** if the primary metric shows no improvement or moves negatively.
> The read date is fixed at the end of 28 days (4 full weekly cycles), no results reviewed before this date.

## Open items and assumptions

1. **Pilot sample reachability:** The coordinators at the 3 pilot accounts are not yet identified. Confirm that the 44-per-arm sample (88 total) can be reached across those accounts before the test starts.
2. **Pre-pilot baseline:** The baseline must report mean, standard deviation, and the same unit as the primary metric (minutes, from checklist open to confirm). The 14.6-minute figure is a planning placeholder only.
3. **Compliance error rate:** The definition and baseline are owned by the CS lead. They must be provided before the guardrail can be measured.
4. **Tolerances:** The +10% (compliance error rate) and +15% (abandoned-check rate) thresholds are placeholders. Recalibrate both in absolute terms from the pre-pilot baseline.
5. **Contamination within accounts:** The plan must prevent coordinators in the same account from sharing tips across arms. Mitigation design is still to be defined.
6. **Equal briefing:** Both arms receive the same briefing from the CS lead, so training is not a difference between arms.
7. **Bundled variant:** The variant combines several parts of one feature (FR1–FR7). The result measures the feature as a whole and cannot attribute the lift to any single component.
8. **Measurement log in both arms:** The measurement log must run in both control and variant so that the primary metric and abandoned-check rate are captured the same way in each arm.
9. **CSAT guardrails:** Coordinator Compliance CSAT is monitored and reported at the readout only. It is not decision-binding because the survey sample is too small to support a decision.
10. **Method:** Feature-flagged A/B test, randomized at the coordinator level.
