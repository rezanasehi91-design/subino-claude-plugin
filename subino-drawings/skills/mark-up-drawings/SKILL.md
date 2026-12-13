---
name: mark-up-drawings
description: Mark up a job's drawings in Subino Drawings (Windows) — scope review of the finish schedule, elevations, sections and details, page names, flags, scope items and RFI drafts. Use when the user asks to review a drawing set, find the cladding or trade scopes, name the pages, flag key sheets, or raise RFIs from the drawings.
---

# Mark up drawings (scope review)

The same method as Subino Drawings' `cladding_scope_review` prompt, for any trade: swap "cladding" for the user's
trade words. Subino Drawings must be open with Settings › Claude on.

## Tool sequence (Subino Drawings connector)
1. `list_jobs` → `list_drawings` for the job. Note the architectural set, structural set, specs and schedules.
   If `drawing_sheets` / `drawing_search` are offered, read the AI drawing review first — it's cheaper than the PDF.
2. **Page names**: for each architectural drawing, `read_sheet_text` of each page's title block, then
   `propose_page_info` (sheet_no + title). Leave out a page you can't read.
3. **Finish schedule first**: `search_drawings` for "finish", "schedule", "cladding" and code prefixes; `read_sheet_text`;
   `get_sheet_image`. List every finish code and what it is. With Claude takeoff on: `find_text_positions` for each
   code's tags, `propose_finish_schedule` for each code's spec and items.
4. **Elevations**: `get_sheet_image` (zoom to a region for small tags) — where each code is used, extents, feature areas.
5. **Sections**: build-ups, heights, cavity/battens/insulation, where the work starts and stops.
6. **Details**: corners, openings, junctions, flashings, soffits, capping, penetrations.
7. `get_takeoff` if the job's measured (never invent quantities). `get_find_lists`: for each scope whose material
   matches a template's list, look for every item on the drawings.
8. **Save**: `propose_scope_items` (each scope: name, what it covers, sheet references; `template` + `details` with
   `shown` true/false — never guess a value); `propose_rfis` for every detail not shown ("<detail> for <scope> is not
   shown on the drawings — please confirm.") and every gap or conflict; `propose_page_info` with `flag: true` on the
   finish schedule and every page a scope rests on.
9. To mark areas or runs for one code, use the `price-finish-code` skill.

## Rules
- Everything lands as **drafts "From Claude"** in Subino Drawings for the estimator to accept or delete. Nothing is
  priced, nothing is sent.
- Never set a rate, a price or a quantity. Never guess a sheet reference; say plainly when a sheet couldn't be read.
- One clear question per RFI, with its sheet references and scope.

## Example
User: "Review the drawings for 1379."
→ `list_drawings {job:"1379"}` → title blocks → `propose_page_info` → `search_drawings "finish schedule"` →
`read_sheet_text` → elevations/sections/details → `get_find_lists` → `propose_scope_items` → `propose_rfis`.
Reply: "4 scopes (MC1 Alpolic, FC1 9 mm FC, CL1 timber look, Soffit) and 7 RFIs saved as drafts on 1379's home in
Subino Drawings. Couldn't read A-301 (scanned) — please check it."
