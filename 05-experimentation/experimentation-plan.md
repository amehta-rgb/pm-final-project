# Experimentation Plan

> **Module 5 · ★ Deliverable 5.** Repo file `05-experimentation/experimentation-plan.md` — part of your submission.
> **DRAFT.** Built from the StreamLine Spotlight hypothesis in `03-analytics/hypothesis-and-metrics.md`. Sample sizes, durations, and baselines are placeholders until real traffic data is available.

## Overview

Before building the full Spotlight feature, test the core claim on a limited audience: that a curated row of picks shortens the decision for quality-seeking viewers. The test uses a low-cost version (rule-based picks from existing ratings, shown to a share of eligible users). It doesn't need the full personalised system.

## What you're testing

| Element | Detail |
|---|---|
| Hypothesis under test | Showing quality-seeking viewers a curated Spotlight row will raise browse-to-play conversion by 10% (ASSUMED) without increasing subscriber churn. |
| Experiment design (A/B, etc.) | A/B test. Control: current home screen. Treatment: home screen with Spotlight row. 10% holdout kept in control for the full test (ASSUMED). |
| Eligible population | Subscribers who meet the quality-seeker definition in `hypothesis-and-metrics.md`, in one market (ASSUMED: a single country to start). |
| Sample size | ASSUMED: about 4,000 eligible sessions per arm, for 80% power to detect a 10% relative lift at α = 0.05 on a 30% baseline. Recalculate with the real baseline. |
| Duration | ASSUMED: 6 weeks, or until the sample size is reached, whichever is later. Avoid stopping early when the number looks good. |
| Primary metric | Browse-to-play conversion: % of sessions with a title started within 5 minutes of opening the app. |
| Secondary metrics | Time to first play; Spotlight engagement; "not interested" rate. |
| Guardrail metric | Subscriber churn in treatment vs. control. Content complaint rate. |
| Decision rule (ship / kill / pivot) | **Ship:** primary metric up at least 10% with statistical significance, and guardrails within limits. **Pivot:** secondary metrics move but primary doesn't; revisit curation logic and rerun. **Kill:** no movement in primary or secondary metrics, or a guardrail breaches its limit. |

## Risks to the test

| Risk | Mitigation |
|---|---|
| Quality-seeker segment is too small to reach the sample size | Check segment size before launch; widen the definition if needed, and note it as a change |
| Novelty effect inflates early results | Run the full duration; compare week 1 vs. week 4 results |
| Users in the holdout notice a difference | Keep the home screen identical except for the Spotlight row |
| Rule-based picks feel poor and sink the test | Pre-review the pick list with two team members before launch |

## Findings & decision _(after running it)_

_To be completed after the test runs. Record: final sample sizes per arm, primary and guardrail results with confidence intervals, decision made, and what you'd change in the next test._
