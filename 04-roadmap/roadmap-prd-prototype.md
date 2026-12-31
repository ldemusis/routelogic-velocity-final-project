# Roadmap, PRD & Prototype

> **Module 4 · ★ Deliverable 4.** Repo file `04-roadmap/roadmap-prd-prototype.md` — part of your submission.
> Do the lab in the **Module 4 · Exercise 1 Guide** (linked from the Module 4 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It becomes the **Roadmap, PRD & Prototype** slide of your Module 6 final deck. (Your Module 4 · Exercise 2 PRD sprint lands in `prd-and-prototype.md`.)

## High-level product roadmap

| Phase | Focus | Items | Exit signal |
|---|---|---|---|
| Now | Recover a late route | Delay alert, suggested re-routes, send to driver | Replanning time falls |
| Next | Keep customers informed | Updated arrival messages, delay reasons | Fewer "where is it" calls |
| Later | Prevent delays | Risk warnings at morning planning | Fewer disrupted routes |

### Prioritization (RICE)

| Feature | Reach | Impact | Confidence | Effort | Score |
|---|---|---|---|---|---|
| Delay alert | 900 | 2 | 80% | 2 | 720 |
| Suggested re-routes | 900 | 3 | 70% | 4 | 473 |
| Customer arrival messages | 700 | 1 | 80% | 2 | 280 |
| Morning risk warnings | 900 | 1 | 50% | 5 | 90 |

Reach is dispatchers per quarter. Effort is in person-months. The delay alert and re-routes ship together because the alert alone does not fix the route.

## PRD snippets

- **Problem:** Dispatchers rebuild late routes outside the product.
- **User:** Dispatcher at a regional delivery fleet.
- **Solution:** When a stop is at risk, show up to 3 reorderings with their effect on time windows and driver hours.
- **Non-goal:** Changing a route without the dispatcher's approval.

## Wireframes / prototype

[Open the prototype](prototype/velocity-view.html) (download the repo and open the file in a browser).
