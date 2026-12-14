# Roadmap, PRD & Prototype

> **Module 4 · ★ Deliverable 4.** Repo file `04-roadmap/roadmap-prd-prototype.md` — part of your submission.
> **DRAFT.** Built from `01-product-thinking/problem-hook.md` and `03-analytics/hypothesis-and-metrics.md`. Dates, team size, and baselines are placeholders. The prototype is not built yet; the wireframe below is a text sketch.

## High-level product roadmap

Hypothesis being tested: a curated Spotlight surface reduces the time quality-seeking viewers spend deciding what to watch, without hurting churn.

| Phase | Timing | Goal | Key milestones |
|---|---|---|---|
| **Now: Spotlight v1** | Weeks 1–6 | Prove the decision moment can be shortened | Curated "worth your evening" row on home; holdout in place; baseline locked |
| **Next: Learn and tune** | Weeks 7–12 | Improve picks and placement using test data | Tune curation logic; add "why this pick" explanations; expand to the wider subscriber base if north star moves |
| **Later: Personalise** | Quarter 2+ (only if Next succeeds) | Tailor Spotlight to each viewer's taste | Personal picks; recommendation explanations; save-for-later |
| **Not planned** | — | — | Social features, AI chat, paid placement |

**Sequencing logic:** Nothing in "Later" makes sense until we know the curated version moves the north-star metric. We don't build personalisation to answer a question the v1 test can answer for less.

## PRD snippets

**Problem:** Quality-seeking viewers scroll about 15,000 titles, find nothing that signals "worth my evening," and leave the app to decide elsewhere. (ASSUMED; replace with interview evidence from `02-discovery/interview-guide.md`.)

**Goal:** Increase browse-to-play conversion for quality-seeking viewers by 10% within 6 weeks (ASSUMED), without increasing subscriber churn.

**Target users:** Quality-seeking subscribers, defined in `hypothesis-and-metrics.md` (ASSUMED definition).

**Must-haves (v1):**

1. A "Spotlight" row on the home screen with a small set of curated titles (target: 5–8).
2. A one-line reason on each pick (e.g., "Critically acclaimed thriller, under 2 hours").
3. A holdout group (10%, ASSUMED) that sees the existing home screen, for comparison.
4. Event tracking for: Spotlight impression, Spotlight title opened, play started, "not interested" action.

**Should-haves (v1 if time allows):**

- Filter Spotlight by mood or runtime.
- A "Pick for me" button that starts the top Spotlight title.

**Won't (for v1):**

- Personalised picks per viewer. Needs more data than v1 can show.
- Social or friend-based recommendations.
- Paid or sponsored placement. This would hurt the trust the value proposition depends on.

**Success metrics:** As defined in `hypothesis-and-metrics.md` (north star: browse-to-play conversion; leading indicators: time to first play, Spotlight engagement; guardrails: subscriber churn, content complaint rate).

**Risks and mitigations:**

| Risk | Mitigation |
|---|---|
| Picks feel generic or biased | Use transparent reasons; track "not interested" rate as a guardrail |
| Curation adds cost (editorial time) | Start with rule-based picks from existing ratings; add editorial review only if it lifts the north star |
| Holdout harms the experience for some users | Keep holdout at 10%; rotate users in after the test |

**Open questions:** Who owns curation after launch? What data do we have to define quality-seeking viewers?

## Wireframes / prototype

**Status:** Not built. Text sketch below. Replace with a screenshot or link once the prototype exists.

```
┌──────────────────────────────────────────────┐
│  StreamLine            [Search]   [Profile]  │
├──────────────────────────────────────────────┤
│  Spotlight: worth your evening               │
│  ┌────────┐ ┌────────┐ ┌────────┐ ┌────────┐  │
│  │ Poster │ │ Poster │ │ Poster │ │ Poster │  │
│  │ Title  │ │ Title  │ │ Title  │ │ Title  │  │
│  │ Reason │ │ Reason │ │ Reason │ │ Reason │  │
│  └────────┘ └────────┘ └────────┘ └────────┘  │
│  [ Pick for me ]                              │
├──────────────────────────────────────────────┤
│  Continue watching                           │
│  Genres ...                                  │
└──────────────────────────────────────────────┘
```

**Prototype link:** not yet built. Add the link once it exists.
