# AI Synthesis — Product Health & Insights Summary

> **Module 2 · Lab 1.** Repo file `02-discovery/ai-synthesis.md` — part of your submission.
> Do the lab in the **Module 2 · Exercise 1 Guide** (linked from the Module 2 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It feeds the **Research & Competitive Analysis** slide of your Module 6 final deck, alongside `competitive-and-journey.md`.

Inputs were simulated for this exercise: 8 dispatcher interview notes, 40 support tickets and a usage summary.

## Responses

- **Moment of misery / red flag #1:** A delay surfaces only when a driver or customer calls.
- **Moment of misery / red flag #2:** Reordering stops means leaving the product and retyping addresses elsewhere.
- **Moment of misery / red flag #3:** Dispatchers cannot tell whether a new order will push a driver over their allowed hours.
- **Product Health & Insights Summary (Claude's output):** Morning planning works well. Mid-day recovery does not: 62% of disrupted routes are replanned outside the product, and the median replan takes 18 minutes. The main themes are late visibility, manual resequencing and uncertainty about driver hours.
- **Did the AI catch the specific moment of misery / pain point you found in Step 1?:** Yes, manual replanning appeared as a top theme.
- **Did it smooth over a critical frustration into a generic bullet point?:** Yes. "Visibility issues" hid that dispatchers learn about delays from angry customers.
- **Did the AI try to suggest features or a roadmap despite the constraints?:** Once. It proposed automatic re-routing, which I removed.
- **Logic leak / hallucination #1:** It said all dispatchers use spreadsheets; only 5 of 8 did.
- **Logic leak / hallucination #2:** It linked delays to churn, which the inputs did not show.
