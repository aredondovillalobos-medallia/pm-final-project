# GTM Launch Plan, RouteLogic (B2B)

| Field | Value |
|---|---|
| Feature | B1a One-Click Compliance Checklist v1: the compliance step pre-filled from the dispatch record, exceptions first, one explicit confirm after a summary. |
| Goal | Engagement |
| Launch tier | M, Targeted |

## Goal & Audience
- **Goal:** Engagement, B1a is a feature inside a product coordinators already use. The pilot only produces a valid read if the variant-arm coordinators actually adopt it, so the job is adoption among existing users, not winning a new market. An awareness or conversion goal would misread the result

Measurable goal: at least 70% of treatment-arm coordinators with a scheduled check confirm a B1a check in week 1 (placeholder, validate with the CS lead), control coordinators stay on today's checklist for 28 days, and the day-28 read is valid.
- **Target audience:** Primary: fleet coordinators/dispatchers at the 3 pilot accounts (M2 persona), target about 88 in total (the CS lead confirms the number before the pre-pilot period), split 50/50 by stratified random assignment. The variant arm uses the new checklist; the control arm continues as today and gets the same briefing. Secondary: account managers (approvers), the CS lead and a named Support contact. Manager confidence is checked with a 3-question pulse at day 14 (same for both arms; monitoring only, reported at the readout, not decision-binding because of the small number of managers). Cross-arm contamination is logged weekly by the CS lead; assignments are never changed mid-test. If more than 10% of coordinators report sharing (placeholder threshold), the readout flags it as a limitation and runs the within-account versus across-account sensitivity check.

Eligible: coordinators with at least one scheduled compliance check in the window. The CS lead confirms the eligible count and the pre-pilot SD before the pre-pilot period; sample size is re-run if the SD is above 7.3 min. The CS lead also confirms that at least one pilot account is the enterprise account named in the M1 risk.

## Launch Tier
- **M, Targeted**, Reach is small (coordinators at 3 accounts; about 88 planned for the test). Revenue impact is high: the pilot decides whether to roll out to all accounts and addresses the enterprise-account risk from my M1 hook. Silence would lower adoption and leave Support unbriefed, which weakens the read. Announcing before the readout would promise something unproven and contaminate the A/B.

## Channels
1. **Owned: An in-product notice on the compliance screen, controlled by a feature flag and visible only to the treatment group. It informs coordinators that the new checklist is available and explains how to get started, reaching them directly within their daily workflow. Placement: the compliance screen on today's checks.**
2. **Owned: CS-led pilot briefing by email and a short call, delivered at shift handoff and not at dispatch peaks, using the same neutral script for both arms: a pilot is running at three accounts, some coordinators will test an updated checklist, and compliance records and rules are unchanged for everyone. Attendance is logged by arm. The WhatsApp coordination group is not used for pilot messages.**
3. **Owned: After the readout, and only if SHIP: CS-led customer story from pilot account managers, shared with the other accounts for the full rollout (B1)**

## Enablement & Assets
Enablement brief:
Product description and benefit: A compliance checklist that automatically pre-fills information from the dispatch record and highlights only the items that require attention, reducing the time coordinators spend on each check.

Key features: Pre-fill information, review exceptions, and confirm the checklist in one action.

Common objections and answers:
Will auditors see anything different? No, the saved compliance record remains unchanged.
Can it make mistakes? The system never infers values, and the coordinator is always responsible for reviewing and confirming the information.
Does it change which checks are required? No, the existing compliance rules and requirements remain unchanged.

Scope: Clearly communicate what is changing and what remains unchanged.

Enablement assets:
One-page product brief for CS and Support.
Pilot briefing email.
In-product notice.
Three-step quick guide for coordinators.
Support FAQ.

Launch tracker covering actions, owners, risks, and decisions.
No videos or paid assets are planned for this pilot.

Parity rule: the briefing and quick guide are the same length for both arms. The variant arm gets a guide to the new checklist; the control arm gets an equal-length guide to today's checklist. The in-product notice is part of the variant UI and is listed as part of the treatment in the experiment brief.
Also: control-arm quick guide, neutral briefing script, a Support script for control coordinators who ask about the new checklist, and a named feedback channel (owner: CS lead). The arm-specific walkthrough lives only in the quick guides and the in-product notice.

## Ownership, Budget & Timeline
- **Ownership & budget:** Roles and responsibilities:

PM: Owns the GTM plan and launch tracker. Reviews the enablement brief and Support FAQ. Approves pilot communications. Owns post-launch metrics, the pilot readout, and the go/no-go decision. Makes the decision to disable the feature flag if a safety issue is identified.

CS Lead:  Owns the pilot briefing, enablement brief, and Support FAQ. Facilitates pilot calls and manages feedback collection and 48-hour follow-ups. Defines the compliance error rate and approves the pre-pilot baseline. Tracks any information shared between the control and treatment groups. Defines the mandatory fields for each pilot account before the pre-pilot sign-off.

Designer: Owns the design and content of the in-product notice. Owns the one-page brief and quick guides for both the control and treatment groups. Works with Engineer 1 to build the in-product notice within the build window.

Engineer 1: Owns the feature flag and random assignment of coordinators to groups, stratified by account. Implements the new compliance checklist. Builds the in-product notice with the Designer. Owns the kill switch and disables the feature flag when requested by the PM.

Engineer 2:  Owns the measurement log for both groups. Collects the pre-pilot baseline data, including the mean and standard deviation. Monitors errors on launch day and safety hard-stop conditions daily during the pilot. Acts as the backup owner of the kill switch.

Support:  One designated Support contact receives the briefing three working days before the feature flag is enabled. The contact is identified in the launch tracker, not in the public repository. No additional Support budget is required.

Budget and Resources: 

No paid media or additional spending is planned. The only cost is the team's time across the build window, the two-week pre-pilot period, and the four-week pilot.


Open Items and Dependencies: Engineering and the CS Lead need to define and validate the field mapping between the dispatch record and the compliance checklist. The CS Lead is responsible for defining the mandatory fields for each pilot account before the pre-pilot sign-off, while Engineering is responsible for implementing them. The CS Lead also needs to define and validate the compliance error rate as part of the pre-pilot baseline.


Capacity Risks:
Engineer 2: Responsible for the measurement log, baseline data collection, and daily safety monitoring. Confirm that there is enough capacity to cover all three activities.
CS Lead: The time required for pilot calls, feedback collection, contamination tracking, and 48-hour follow-ups has not yet been estimated.

Capacity for both roles needs to be confirmed during sprint planning.
- **Timeline:** Build window: B1a v1, the feature flag, the measurement log and the in-product notice are built and tested before the pre-pilot period (owners: Engineer 1 and Engineer 2 for the checklist, flag and log; Engineer 1 and the Designer for the notice; dates set at sprint planning). The pilot does not start until all four are signed off.

Pre-pilot (2 weeks): 
Collect baseline data, including the mean and standard deviation, and define the compliance error rate. Obtain sign-off from the CS lead, prepare the enablement brief, brief Support, and ensure the feature flag is ready.

Phase 1 – Pilot (Weeks 1–4):
Week 1: Conduct the same pilot briefing for both groups across all three accounts, enable the feature flag for the treatment group, and monitor safety metrics daily.
Weeks 2–4: Keep the variant and group assignments unchanged. Review adoption and guardrail metrics weekly.
Day 28: Close the data collection period for the pilot readout.
Weeks 5–6: Analyze the results, review performance across segments, and make the go/no-go decision at the end of week 6.
Contingent rollout preparation (Weeks 4–6, internal only): So that Phase 2 can start in Week 7 if the decision is SHIP, the team prepares the rollout materials in parallel with the analysis. Nothing is shared with any account before the SHIP decision, which protects the A/B and avoids promising something unproven. The PM completes the all-account rollout plan (account sequencing and confirmed reach figures) by the end of Week 5. Engineer 1 completes the engineering rollout plan (flag ramp and field mapping for each new account, with an effort estimate) by the end of Week 5. 
The CS lead prepares an outline of the customer story (no claims or results) by the end of Week 5; consent from pilot-account managers is requested only after a SHIP decision.
The Designer and the CS lead update the quick guide and Support FAQ for all accounts by the end of Week 6. At the go/no-go meeting, the team reviews a ready-to-ship checkpoint. If the decision is SHIP, Phase 2 starts in Week 7 with prepared materials. If the decision is ITERATE, INVESTIGATE or KILL, the drafts are shelved with no external cost.

Phase 2 – Full launch (Week 7 onward): 
Only if the decision is to SHIP, roll out the feature to all accounts (B1). The launch tier for the rollout is re-sized at the go/no-go using a rule whose thresholds are set and locked before the pre-pilot period. The pilot is Tier M (3 accounts, about 88 coordinators, no paid spend). The all-account rollout is Tier L if it reaches more than the account and coordinator thresholds set under this rule, or if it requires paid or cross-team assets (for example video, webinars or in-app campaigns across accounts). Otherwise it stays Tier M. Before the pre-pilot period begins, the CS lead confirms the total number of accounts and coordinators in scope for B1, and the CS lead and PM then define and approve the thresholds. The thresholds are locked at that point and are not changed after the readout.

Phase 3 – Post-launch: 
For 4 weeks after each account goes live, review adoption velocity and the compliance error rate weekly against the pilot guardrails (error rate no more than +10% relative to baseline, abandonment no more than +15% relative). Then decide per account: double-down if adoption is sustained and guardrails hold; iterate if signals are mixed (change one variable); pivot or investigate if a guardrail breaks; deprioritize if adoption is weak. CS lead designs and runs the day-14 manager pulse (same for both arms); PM reviews it.

## Success Metrics
- **Metrics:** Feature adoption: % of treatment coordinators with at least one scheduled check in week 1 who confirm at least one check with B1a (target 70%, placeholder). Time to first key action: median 2 working days or less (placeholder). Diagnostics if adoption is low (where instrumented): notice views, briefing attendance, guide opens, field-mapping exceptions per account. Monitoring only: a 3-question coordinator pulse at day 14 and day 28 (same for both arms). Note: contamination is self-reported and will undercount sharing. Faster checks with abandonment above +15% relative follow the INVESTIGATE rule in experimentation-plan.md.

Feature adoption: Percentage of coordinators in the treatment group who confirm at least one compliance check during week 1.

Average compliance-check time: The primary metric of the experiment, evaluated only at day 28. The target is to reduce the average time from the planning baseline of 14.6 minutes to 10.2 minutes or less.
- **Bad signal to watch for:** Fewer than 50% of variant-arm coordinators confirm at least one check by the end of week 1 (placeholder threshold): the CS lead contacts the accounts within 48 hours to find the blocker (enablement, in-product or field mapping); the variant is not changed mid-test. Also: faster checks with rising abandonment or errors mean coordinators are skipping hard checks, not a real win.
- **Likely post-launch decision:** Double-down if the SHIP criteria are met at day 28 and hold at the week-6 readout (roll out B1). Iterate if the reduction is 10-29% (change one variable and re-run). Pivot or investigate if the primary improves but a guardrail breaks or accounts diverge (pause the rollout). Deprioritize if the reduction is under 10% or negative (log learnings and move to B3)

## Success dashboard

| Level | Metric | Baseline | Target | Source | Cadence |
|---|---|---|---|---|---|
| Feature | Time to first key action | New | Median 2 working days or less (placeholder) | Measurement log | Daily in week 1 |
| Feature | Adoption (% of treatment coordinators with at least one scheduled check in week 1 who confirm at least one check) | New | 70% or higher (placeholder) | Measurement log | Weekly |
| Product | Average compliance-check time | 14.6 min (planning baseline) | 10.2 min or less | Measurement log | Collected weekly but not reviewed before day 28 |
| Guardrail | Compliance error rate | Pre-pilot baseline defined by the CS lead | No more than +10% relative to control | Compliance records | Weekly |
| Guardrail | Abandoned-check rate | Pre-pilot baseline | No more than +15% relative | Measurement log | Weekly |
| Business | Daily time lost to manual workarounds | 31 min | 27 min or less (derived, assumes 1:1) | Snapshot 3 survey | Read at the readout |

Targets marked placeholder are proposals to be recalibrated from the pre-pilot baseline. The safety hard stop is monitored continuously; the primary metric is not reviewed before day 28.

## Launch readiness blockers

1. Eligible coordinator count and pre-pilot SD confirmed (CS lead, PM).
2. Pilot Support FAQ, a Support script for control coordinators, and a named Support contact (CS lead).
3. Field mapping and mandatory fields per account, one owner and a date (CS lead, Engineering implements).
4. In-product notice in the build window (Engineer 1, Designer).
5. Control-arm quick guide and neutral briefing script (Designer, CS lead).
6. Phase 2 tier thresholds set and locked before pre-pilot (CS lead, PM).
7. Kill-switch backup named (PM, Engineer 1).
