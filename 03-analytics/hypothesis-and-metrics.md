# Hypothesis & Success Metrics

> **Module 3 · ★ Deliverable 3.** Repo file `03-analytics/hypothesis-and-metrics.md` — part of your submission.
> **DRAFT.** Built from `01-product-thinking/problem-hook.md`. Items in `[brackets]` need your own evidence or decisions before submission. No numbers here come from research yet.

## Finalized product hypothesis

> Based on [qualitative evidence: e.g., N interviews / support tickets / survey responses showing quality-seeking viewers browsing off-platform to decide what to watch], I believe that [a curated Spotlight surface that answers "what's worth my evening?"] for [quality-seeking viewers, defined as: e.g., subscribers who open the app at least 3 times a week and start fewer than 1 title per week] will result in [more of their sessions ending in a play], as measured by a [X%] change in [browse-to-play conversion: share of sessions with a title started within 5 minutes of opening the app]. I will protect [subscriber churn and content-complaint rate] and make a go/no-go decision after [6 weeks or N eligible sessions, whichever is later].

### Why this hypothesis (from Module 1)

- **Problem:** Viewers scroll about 15,000 titles, find nothing that signals "worth my evening," and leave. (`problem-hook.md`, §3)
- **Business risk:** Quality-seeking subscribers are our most loyal and most vocal group, and they are already curating off-platform. (`problem-hook.md`, §4)
- **Value proposition:** Spotlight tells you what's worth your evening, so you never have to leave the app to decide. (`problem-hook.md`, §5)

### Assumptions to test (the hypothesis is only as good as these)

| # | Assumption | How we'll know | Status |
|---|---|---|---|
| A1 | Quality-seeking viewers exist as a distinct, identifiable segment | [Segment definition + size from our data] | Unvalidated |
| A2 | They leave because of choice overload, not lack of content | [Exit-survey or session-log analysis] | Unvalidated |
| A3 | Curation from us would be trusted over their current off-platform sources | [Survey or prototype test] | Unvalidated |
| A4 | Faster decisions lead to more retention, not just more clicks | [Cohort comparison of play-starters vs. non-starters] | Unvalidated |

## Success metrics

| Metric | Type | Definition | Target | Why it matters |
|---|---|---|---|---|
| Browse-to-play conversion (segment) | North star | % of quality-seeker sessions with a title started within 5 min of opening | +[X]% vs. baseline | Measures whether the curation actually shortens the decision. |
| Time to first play | Leading indicator | Median seconds from app open to play start, quality-seeker segment | −[X]% vs. baseline | Early signal that the moment of misery is shrinking. |
| Spotlight engagement | Leading indicator | % of eligible sessions where a Spotlight title is opened | [X]% | Tells us whether the surface is seen and believed in before we measure outcomes. |
| Subscriber churn (segment) | Guardrail | Monthly churn of quality-seeker subscribers, exposed vs. holdout | No increase; [X]% max | The business risk we are trying to reduce. We must not trade it for clicks. |
| Content complaint rate | Guardrail | Complaints or "not interested" actions per 1,000 Spotlight impressions | ≤ [X] | Catches curation that feels pushy, off-brand, or wrong. |

**Notes on measurement**

- **Baseline first.** Pull at least [4] weeks of pre-launch data for the segment before any test starts. Targets are placeholders until that baseline exists.
- **Holdout.** Keep [10]% of eligible users without Spotlight so we can compare against them.
- **Segment definition.** "Quality-seeking" must be defined from behaviour we can log, not from a persona label. The definition above is a placeholder.

## Decision rule

- **Go:** North-star target met, and guardrails hold for the full decision window.
- **Iterate:** Leading indicators move but the north star doesn't. Revisit the curation logic or surface placement.
- **No-go:** Neither the north star nor the leading indicators move, or any guardrail breaks.

## Open questions for you

1. Do we have subscriber-level data to define the segment, or does it need a proxy?
2. What is the real baseline for browse-to-play today?
3. Is a 10% holdout acceptable for the business, given the revenue at stake?
