# Hypothesis & Success Metrics

> **Module 3 · ★ Deliverable 3.** Repo file `03-analytics/hypothesis-and-metrics.md` — part of your submission.
> **ASSUMED VALUES.** This file uses working assumptions, not measured data. Every value marked `ASSUMED` must be replaced with real figures from the interview study (`02-discovery/interview-guide.md`) and a real baseline before submission. Do not present these numbers as evidence.

## Finalized product hypothesis

> Based on **assumed** qualitative evidence (to be replaced with interview findings: 5–8 quality-seeking subscribers, see `02-discovery/interview-guide.md`), I believe that a curated Spotlight row answering "what's worth my evening?" for quality-seeking subscribers will result in more sessions ending in a play, as measured by a **10% (ASSUMED)** relative increase in browse-to-play conversion: the share of sessions with a title started within 5 minutes of opening the app. I will protect subscriber churn and content complaint rate, and make a go/no-go decision after **6 weeks or the sample-size target (ASSUMED), whichever is later**.

### Why this hypothesis (from Module 1)

- **Problem:** Viewers scroll about 15,000 titles, find nothing that signals "worth my evening," and leave. (`problem-hook.md`, §3)
- **Business risk:** Quality-seeking subscribers are our most loyal and most vocal group, and they are already curating off-platform. (`problem-hook.md`, §4)
- **Value proposition:** Spotlight tells you what's worth your evening, so you never have to leave the app to decide. (`problem-hook.md`, §5)

### Assumptions to test

| # | Assumption | How we'll know | Status |
|---|---|---|---|
| A1 | Quality-seeking viewers form a distinct, identifiable segment | Interview screener + segment definition from logs | ASSUMED, unvalidated |
| A2 | They leave because of choice overload, not lack of content | Interview questions on exits; session analysis | ASSUMED, unvalidated |
| A3 | A curated pick from us would be trusted over their current off-platform sources | Interview + Spotlight holdout | ASSUMED, unvalidated |
| A4 | Faster decisions lead to more retention, not just more clicks | Cohort comparison of play-starters vs. non-starters | ASSUMED, unvalidated |

## Success metrics

| Metric | Type | Definition | Target | Why it matters |
|---|---|---|---|---|
| Browse-to-play conversion (segment) | North star | % of quality-seeker sessions with a title started within 5 min of opening | +10% relative (ASSUMED) | Measures whether curation shortens the decision. |
| Time to first play | Leading indicator | Median seconds from app open to play start, segment | −15% (ASSUMED) | Early signal the moment of misery is shrinking. |
| Spotlight engagement | Leading indicator | % of eligible sessions where a Spotlight title is opened | 20% (ASSUMED) | Shows the surface is seen before outcomes are measured. |
| Subscriber churn (segment) | Guardrail | Monthly churn, exposed vs. holdout | No increase; max +0.5 pt (ASSUMED) | The business risk we are trying to reduce. |
| Content complaint rate | Guardrail | Complaints or "not interested" actions per 1,000 Spotlight impressions | ≤ 5 (ASSUMED) | Catches curation that feels pushy or wrong. |

**Measurement notes**

- **Baseline first.** Pull four weeks of pre-launch segment data before testing. Every target above is a placeholder until that baseline exists.
- **Holdout.** 10% of eligible users stay on the current home screen for comparison.
- **Segment definition (ASSUMED):** subscribers who open the app at least 3 times a week and start fewer than 1 title per week. Confirm against logs.

## Decision rule

- **Go:** North-star target met, and guardrails hold for the full decision window.
- **Iterate:** Leading indicators move but the north star doesn't. Revisit curation logic or placement.
- **No-go:** Neither the north star nor the leading indicators move, or any guardrail breaches its limit.

## Open questions

1. Can we define the segment from logs, or does it need a proxy?
2. What is the real baseline for browse-to-play today?
3. Is a 10% holdout acceptable for the business?
