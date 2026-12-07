# Problem Hook & Value Proposition: RouteLogic Velocity

> **Module 1 · ★ Deliverable 1.** Repo file `01-product-thinking/problem-hook.md` — part of your submission.
> It becomes the **Problem, Value & Hypothesis** slide of your Module 6 final deck. (Your Module 1 · Exercise 1 discovery map lands in `strategic-map.md`.)

## 1. Chosen scenario

**Path:** RouteLogic Velocity (B2B)

RouteLogic's largest enterprise customer is the highest-stakes account in the portfolio, and frontline coordinator usage is the leading indicator of whether that account stays.

## 2. The strategic crisis

If we do nothing for 12 months, RouteLogic could lose its largest enterprise customer to a simpler competitor while frontline usage continues to decline. Offering multiple capabilities in one product, once a competitive advantage, is becoming a liability: customers may come to see RouteLogic as a tool that adds work and slows daily operations.

## 3. The moment of misery

When a disruption hits, the user is forced to manage it outside RouteLogic: in spreadsheets, phone calls, or messaging tools. Completing the core task in RouteLogic requires passing through several steps designed for compliance and finance, so the fastest path to resolving the disruption runs around the product.

## 4. Problem hook

When a disruption hits (a delay, cancellation, or capacity change), fleet coordinators need to reassign work within minutes. RouteLogic's path for that action runs through steps built for compliance and finance, so coordinators move the work to spreadsheets, calls, and chat. Our largest enterprise account is now trialing a leaner competitor, and each month of off-system work makes that switch easier to justify.

## 5. Value proposition

For **regional fleet coordinators, and the enterprise buyers who depend on their speed**, we will **make the core disruption-response workflow fast and distraction-free, with advanced enterprise capabilities available but out of the everyday path**, because **approvals, audit trails, and finance capture run in the background, so coordinators can act without leaving the flow and buyers keep the compliance record**.

**Definition of "fast" (proposed; targets to be set after baseline):**

| Metric | Definition | Role |
|---|---|---|
| Time to reassign | Median seconds from disruption alert to confirmed reassignment | Primary |
| Steps per reassignment | Clicks or screens from alert to confirmation | Input |
| Off-system rate | % of disruption actions completed outside RouteLogic (sampled) | Output |
| Compliance completeness | % of reassignments with required approval and finance fields captured | Guardrail |

## 6. Cold-read self-review

| Question | Your answer |
|---|---|
| Is the business risk high-stakes enough to justify a new initiative? | Yes, in principle: the largest account is already trialing a rival. Revenue at risk still needs to be quantified. |
| Is the moment of misery systemic, or just an edge case? | Unvalidated. Declining frontline usage suggests it is systemic, but the evidence is not yet quantified or segmented by region. |
| Does the value proposition actually remove the obstacle? | Partially. The workaround (background compliance capture) is a hypothesis that has not been tested with coordinators or enterprise buyers. |

**Strongest part:** the specific threat (the largest account is already trialing a rival).
**Weakest parts:** the workaround is still a hypothesis, and "fast" is not defined or measurable until the metrics in Section 5 have baselines.

## 7. Finalized hypothesis _(complete in Module 3)_

Based on coordinator workflow data (compliance checks take 14.6 min vs a 3.0-min benchmark, with only 48% of coordinators reaching that step) and M2 evidence that dispatchers run real coordination off-platform (UXR-02), I believe that streamlining the compliance-check step for fleet coordinators will result in less time lost to manual workarounds, as measured by a 30% reduction in average compliance-check time. I will protect Manager Compliance CSAT (3.9) and will make a go/no-go decision after 6 weeks.

How it evolved from the Module 1 hook: the enterprise-defection risk still holds; the specific friction narrowed from reassignment during disruptions to compliance logging, because the Module 3 data identified it as the largest measured leak (about 39% of the 29.8-minute workflow gap, my calculation). The dispatch-lag friction is parked as B6. Evidence limits: no Module 2 research note mentions compliance, so the link is quantitative only and needs validation with coordinator interviews; the 30% target and 6-week window are proposed bets.

## Link to full artifact

[Problem Hook Builder export](https://github.com/aredondovillalobos-medallia/pm-final-project/blob/main/01-product-thinking/problem-hook.md)
