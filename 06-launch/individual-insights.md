# Individual Insights: Development Process

> Module 6 · Launch Impactful GTM Plans, ★ Deliverable 6 (reflection)
>
> _The personal reflection that closes your final project._

## Friction points

_The biggest technical or strategic challenge you faced while developing your product concept._

The main pain point I identified in Module 2 (dispatch delays) was not supported by the Module 3 data. Instead, compliance logging showed the largest time gap (14.6 vs. 3.0 minutes). I adjusted my hypothesis based on the new findings, made sure all subsequent documents were aligned, and kept dispatch delays as a roadmap item (B6) to address later.

The sample size calculator in Module 5 is designed for percentage-based metrics, while my primary metric is measured in minutes. I used a different formula and estimated around 44 coordinators per group, assuming a standard deviation of 7.3 minutes. I documented the assumptions and what still needs to be validated rather than presenting estimated numbers as facts.

While working with Claude in the Code tab, I noticed that some changes remained in a separate branch instead of being merged into main. I learned not to assume that changes were already merged and to verify them directly in GitHub.

## Key learnings

_A few surprising discoveries or insights you gained from the course overall._

One important learning is that when data contradicts an initial hypothesis, it should be seen as a positive outcome. In my case, it helped me shift my focus from dispatch delays to compliance logging.

I also learned the importance of defining decision criteria before launching an experiment. I established clear conditions for when to ship, iterate, investigate, or stop, and made sure they were consistent across all documents.

Having a limited sample also impacts the experiment design. With only three pilot accounts, I designed the experiment around a large improvement (30%), randomizing at the coordinator level and considering the confidence interval when evaluating the results.

Another learning is that the GTM plan can directly impact the validity of an experiment. Communicating too early or providing different briefings to the two groups could influence the results. For this reason, I structured the GTM plan around the pilot and its readout.

Finally, every claim should be traceable to its source. I made sure to clearly identify assumptions and placeholders, rather than presenting them as confirmed facts.

## Aha! moment

_Your main "aha" moment during the project process._

One of my main learnings is that both AI-generated content and my own product requirements need to be challenged and validated. Claude introduced a figure of "hundreds of times a day" that was not supported by the data and identified one theme as the "most damaging," making a prioritization decision that should be mine as a PM. Later, while testing the prototype, I discovered a gap in my own PRD: the Undo functionality restarted the timer, which would have affected the accuracy of my primary metric. In both cases, it was my critical thinking and judgment as a PM, rather than the tool itself, that helped identify and correct the issues.
