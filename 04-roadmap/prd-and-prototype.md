# PRD & Prototype Sprint

> **Module 4 · Lab 2.** Repo file `04-roadmap/prd-and-prototype.md` — part of your submission.
> Do the lab in the **Module 4 · Exercise 2 Guide** (linked from the Module 4 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It deepens the top feature from your `roadmap-prd-prototype.md` and feeds the **Roadmap, PRD & Prototype** slide of your Module 6 deck.

## Responses

- **The "Now" feature I'm scoping (name + one-line core description):** Velocity re-route: suggest a new stop order when a route falls behind.
- **My finalized Must-Haves (after overriding the AI):** At-risk alert; up to 3 options; late stops and driver hours shown per option; dispatcher approval; keep current route as a choice.
- **What I demoted from Must → Should/Won't, and why:** Customer messaging moved to Should, since recovery works without it. Fully automatic re-routing is Won't, since trust has to be earned first.
- **One thing my PRD makes explicit that a vague brief would have missed:** An option that breaks a driver's hour limit is shown as blocked and cannot be chosen.
- **Where the prototype revealed a gap in my PRD logic (what I updated):** The PRD had no case for when every option is worse than the current route. I added "keep current route".
- **My shareable prototype URL:** [prototype/velocity-view.html](prototype/velocity-view.html)

## Acceptance criteria

1. An at-risk stop raises an alert with the route and minutes behind.
2. Each option lists late stops and driver finish time.
3. Nothing is sent to the driver until the dispatcher approves.
4. If suggestions are unavailable, the current route stays unchanged.
