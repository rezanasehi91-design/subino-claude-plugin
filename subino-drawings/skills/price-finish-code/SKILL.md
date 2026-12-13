---
name: price-finish-code
description: Draft one finish code's takeoff in Subino Drawings (Windows) for the estimator to check — spec from the finish schedule, line markups on plans, areas with openings deducted on elevations, heights from sections. Use when the user asks to price, measure or take off a finish code such as MC1, FC2 or CL-01 on a job's drawings.
---

# Price a finish code (draft takeoff)

The same method as Subino Drawings' own `price_finish_code` prompt. Subino Drawings must be open with Settings ›
Claude on, and the company's Claude takeoff trial on.

## Ground rules
- The **app** computes every quantity from the page scale. Never send a quantity, a rate, a price or a dollar figure.
- Coordinates are fractions 0..1 of the displayed page from its top-left.
- Put every vertex on a vector endpoint or intersection from `get_sheet_vectors`, never on coordinates read off the picture alone.
- **Read the review first**: `drawing_sheets` (once) and `drawing_search` for the code. Then text before pictures
  (`read_sheet_text` / `find_text_positions` before `get_sheet_image`), a region before a whole page.

## Tool sequence (Subino Drawings connector)
0. **Page names**: `list_drawings`; for each drawing you'll mark, `read_sheet_text` of each page's title block, then
   `propose_page_info` (sheet_no + title), one call per drawing. Skip a page you can't read.
1. **Finish schedule**: `get_finish_schedule` (what exists), then `find_text_positions` for the code, "finish",
   "schedule"; `read_sheet_text`; `get_sheet_image`. Write down the spec (material, brand, colour, finish, size) and
   the items measured (sheets = area, corners/flashings/trims = length, penetrations = count).
2. **Plans**: `find_text_positions` for the code (whole word). For each plan page with a hit: `get_sheet_scale`
   (uncalibrated and one printed scale → `set_sheet_scale` preset for all those pages of the drawing, then check
   with `measure_on_sheet` on a printed dimension), `get_sheet_image` with `grid: true` around each tag,
   `get_sheet_vectors` for that region, then `propose_markups` line/polyline marks along every wall run carrying the code.
3. **Elevations**: `propose_markups` area marks over the code's extent (≥ 3 vertices on vector corners), each window,
   door or opening inside as a deduct polygon. A face not shown face-on (return, fin back, soffit) = a sketch mark
   beside the elevation labelled "SKETCH – <what>", in the same call as that page's areas.
4. **Sections**: wall heights (`wall_height_m` on plan lines), build-up (cavity, battens, insulation, substrate),
   where the cladding starts and stops.
5. **Save**: `propose_finish_schedule` for the code; `propose_markups` once per page (proposing again on a page
   replaces your earlier marks for that code there); `propose_rfis` for each gap or conflict.
5b. **Check your work**: `get_sheet_image` with `markups: true` on each page marked; fix one with `edit_markup`
   (by id) rather than re-proposing; `list_markups` for quantities; `measure_on_sheet` against a printed dimension;
   `get_sheet_views` on multi-view sheets; `list_rfi_drafts` before adding RFIs, `edit_rfi_draft` to fix one.
6. **Flag**: `propose_page_info` with `flag: true` + `flag_reason` on every page marked, the schedule page and key sections.

## End with a checklist for the estimator
- Each marked page's scale (calibrated / set by you / "needs scale").
- Each wall run and area (sheet + page), the openings deducted, the heights used.
- Anything you couldn't read or weren't sure of. Never guess a sheet reference.

## Example
User: "Take off MC1 on 1411."
→ `drawing_sheets {job:"1411"}` → `drawing_search {job:"1411", query:"MC1"}` → `get_finish_schedule` →
`find_text_positions "MC1"` → plans: `get_sheet_scale`, `get_sheet_image grid`, `get_sheet_vectors`, `propose_markups` →
elevations: `propose_markups` areas with deducts → `propose_finish_schedule` → `propose_rfis` → `get_sheet_image markups:true` → checklist.
