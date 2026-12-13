---
name: build-estimate-from-template
description: Build or add to a Subino job's estimate (Cost Sheet) from the company's own scope templates and catalogue. Use when the user wants to price a scope, add lines to an estimate, or "put 420 m2 of X on job 1412".
---

# Build an estimate from a template

## When to use
"Price the Alpolic scope on 1412 at 420 m²", "add flashings to the estimate", "set that line to our catalogue rate".

## Tool sequence (Subino connector)
1. `search` / `list_jobs` to get the job number.
2. `get_estimate` — the scopes already on the job (don't duplicate one).
3. `list_templates` — pick the template whose name matches the scope. If none is close, ask; don't guess.
4. `add_scope_from_template` with `job`, `template`, `qty` — the template's own formulas and rates fill the lines.
5. Extra lines the template doesn't have: `add_estimate_lines` (`scope_name`, `lines` with `description`, `material`,
   `qty`, `unit`). Rates come only from the catalogue; no match = **Rate TBC**.
6. To fix one line's rate: `set_estimate_rate` (catalogue rate for a `material`, never a number you choose).
7. `get_estimate` again and report the scope and the job total exactly as Subino gives them.

## Rules
- **Never invent a price or rate.** Subino's catalogue and templates only. Missing → Rate TBC, and list the TBC
  lines for a person to price.
- Locked prices, sent quotes and roles that can't see costs are refused by Subino — pass the refusal on in words.
- Writing needs the company's "Claude can write" switch; if Subino says it's off, tell the user Subino support turns it on.
- Every change is tagged From Claude with Undo. Give the user the `activity_id` from each answer; `undo_claude_change`
  takes it back within 24 hours.
- Nothing is sent to the builder. The quote goes out only when a person sends it in Subino.

## Example
User: "Put 420 m² of Alpolic FR on 1412 from our template, plus 60 m of 0.55 BMT flashing."
→ `get_estimate {job:"1412"}` → `list_templates` → `add_scope_from_template {job:"1412", template:"Alpolic FR ACP", qty:420}`
→ `add_estimate_lines {job:"1412", scope_name:"Alpolic FR ACP", lines:[{description:"Flashing 0.55 BMT", qty:60, unit:"m"}]}`
→ `get_estimate`.
Reply: "Added **Alpolic FR ACP, 420 m²** from your template and 60 m flashing at your catalogue rate. Job estimate now
$186,400 ex GST (Subino's total). One line is Rate TBC: 'Fire-rated sealant'. Tagged From Claude — Undo for 24 h."
