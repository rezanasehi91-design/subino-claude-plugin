---
name: build-schedule
description: Build or adjust a Subino job's programme (Gantt). Use when the user wants an install schedule, to add phases or items, push a start date, or move a task on a job's programme.
---

# Build a schedule

## When to use
"Build the install programme for 1379 from 3 Feb", "add scaffold and the four elevations", "push L3 east by a week".

## Tool sequence (Subino connector)
1. `get_job` — the job, its scopes and stage.
2. `schedule_items` (`mode: "by_crew"` and `mode: "late"`) — what's already there; never add a duplicate.
3. `get_estimate` (optional) — scope names and quantities to size the items. Ask for durations you can't get from
   the user; don't make up production rates.
4. `add_schedule_items` — up to 20 per call: `name`, `start` (YYYY-MM-DD), `duration_days` (working days),
   `parent` for a phase. Add the phase first, then its items under it. Subino's scheduler places them.
5. To move one: `move_schedule_item` with `item`, new `start` and/or `duration_days`. Linked items move with it. On a
   baselined programme a `reason` is required — ask the user for it.
6. `schedule_items` again and read back the finish date and span.

## Rules
- Durations and dates come from the user or the job's own data. If missing, ask once with a sensible question
  ("How many working days per elevation?").
- No money in schedules.
- Writing needs the company's "Claude can write" switch. Every item is tagged added via Claude; Undo within 24 h with
  `undo_claude_change` and the `activity_id`.
- Use the trade's own words (elevations, levels, zones) — not facade words for another trade.

## Example
User: "Programme for 1379: scaffold 3 days from 3 Feb, then north, east, south, west elevations, 8 days each."
→ `schedule_items {job:"1379"}` → `add_schedule_items {job:"1379", items:[{name:"Install"}, {name:"Scaffold",
start:"2027-02-03", duration_days:3, parent:"Install"}, {name:"North elevation", duration_days:8, parent:"Install"}, …]}`
→ `schedule_items`.
Reply: "Added 5 items under **Install**: scaffold 3–5 Feb, then four elevations of 8 days. Finish 12 Mar. Tagged From
Claude — Undo for 24 h."
