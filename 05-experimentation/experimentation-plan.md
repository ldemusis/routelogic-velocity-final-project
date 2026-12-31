# Experimentation Plan

> **Module 5 · ★ Deliverable 5.** Repo file `05-experimentation/experimentation-plan.md` — part of your submission.
> Do the lab in the **Module 5 · Exercise Guide** (linked from the Module 5 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It becomes the **Experimentation Plan** slide of your Module 6 final deck.

## Overview

Test Velocity with a small group of fleets before building further.

## What you're testing

| Element | Detail |
|---|---|
| Hypothesis under test | Suggested re-routes cut median replanning time by 40% |
| Experiment design (A/B, etc.) | 6-week pilot, 24 depots randomly split into Velocity and current product |
| Primary metric | Median time from delay alert to new route sent (both groups get the alert) |
| Guardrail metric | Driver hours limit breaches per 100 routes |
| Decision rule (ship / kill / pivot) | Ship at 30% or better with no guardrail rise; pivot if 10–30%; kill below 10% or if breaches rise |

The target is 40% and the ship bar is 30%, to allow for noise in a small pilot. Depots are randomized because dispatchers in one depot share habits. With only 24 depots, the result is directional.

## Findings & decision

Not run. This is a plan only.
