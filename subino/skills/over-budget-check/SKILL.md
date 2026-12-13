---
name: over-budget-check
description: Find which Subino jobs or cost codes are over budget and explain why. Use when the user asks about over-budget jobs, cost blowouts, margins slipping, WIP, or "where are we losing money".
---

# Over-budget check

## When to use
"Which jobs are over budget?", "why is 1412 bleeding?", "check our margins", "WIP check".

## Tool sequence (Subino connector)
1. `jobs_over_budget` — every live job's budget status, over-budget jobs first (actual above the cost-sheet budget).
2. `portfolio_report` — the WIP view: cost to complete below $0, low margin (under 10 %), overdue tasks.
3. For each flagged job (most over first, at most 5 unless asked):
   - `job_budget_by_code` — the codes with `over_budget: true` and their `over_by`.
   - `supplier_bills` with that `job` (add `item` to chase a material) — which bills drove the code over.
   - `job_purchase_orders` — open orders still to land on that code.
   - `job_variations` — approved/pending variations that should be covering the extra work.

## Write it like this
- One line per job: job, how far over, the codes doing it, the likely cause from the bills/orders, and what to do
  (raise a variation, chase a credit, check an order).
- Use only the figures the tools return. A PO line with no price says TBC — keep it TBC.
- If a job has no budget, say "no budget set" (the `no_budget` flag), not "on budget".

## Rules
- Never invent a figure or a cause. If the bills don't explain it, say so.
- Money-hidden roles get words: "Costs are hidden for your role — ask an Owner or Estimator."
- Read-only unless asked. If the user wants a follow-up, `add_task` on the job (e.g. "Raise VO for extra flashings").

## Example
User: "What's over budget?"
→ `jobs_over_budget` → `portfolio_report` → for 1412: `job_budget_by_code` → `supplier_bills {job:"1412", item:"flashing"}`
→ `job_purchase_orders` → `job_variations status:pending`.
Reply: "**1412 is $8,300 over**, all on 210 Flashings: three Metroll bills since 2 Nov ($11,900 against a $3,600
budget). No variation covers it — VO-04 is still Draft. Want me to add a task to send VO-04?"
