---
name: create-scope-template
description: Create a new Subino scope template, either by copying an existing one with a product swapped or from a supplier quote's printed lines. Use when the user wants a new template, a template for a new product or system, or to turn a supplier quote into a template.
---

# Create a scope template

## When to use
"Make a Vitrabond template from our Alucobond one", "turn this Fairview quote into a template",
"we need a template for 9 mm FC sheet" (for any trade: the template carries the trade's own units and lines).

## Tool sequence (Subino connector)
1. `list_templates` — check one doesn't already exist; find the closest to copy.
2. Either:
   - **Copy and swap**: `create_scope_template` with `name`, `source_template`, and `swap_from` / `swap_to` for the
     product word (e.g. "Alucobond" → "Vitrabond"), `system` when known.
   - **From a supplier quote** (the user attaches or pastes it): read the printed lines, then `create_scope_template`
     with `name`, `quoted_lines` (`description`, `unit`, `rate` exactly as printed ex GST, `kind` material/labour) and
     `quote_source` (supplier + date).
3. Tell the user it's saved as an **AI draft** in Settings › Scope templates; rows without a rate stay unpriced.

## Rules
- **Never invent a rate.** Copy swaps keep the source's rates — say so, since the new product may cost differently.
  From a quote: only the printed rate. `quoted_lines` needs a rate, so leave out a line with no printed rate
  and list it for the user to add in Settings › Scope templates.
- Ex GST: if the quote shows inc GST only, ask before using it.
- Writing needs the "Claude can write" switch; Undo within 24 h via `undo_claude_change`.

## Example
User: "Template for Vitrabond, same as our Alucobond PE one."
→ `list_templates` → `create_scope_template {name:"Vitrabond FR 4mm", source_template:"Alucobond 4mm", swap_from:"Alucobond", swap_to:"Vitrabond", system:"ACP"}`.
Reply: "Saved **Vitrabond FR 4mm** (AI draft) in Settings › Scope templates, copied from Alucobond 4mm. Rates are
Alucobond's — check the panel rate before you use it."
