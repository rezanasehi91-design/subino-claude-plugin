---
name: draft-client-update
description: Draft a progress update or reply to a builder or client on a Subino job, left as a draft for a person to send. Use when the user wants to update the builder, answer a client email, or send progress, delays or a variation reminder.
---

# Draft a client update

## When to use
"Draft an update to the builder on 1379", "reply to Sarah about the delay", "remind them VO-07 is waiting".

## Tool sequence (Subino connector)
1. `get_job` — contacts and who has emailed the job.
2. Gather the facts the message needs: `schedule_items` (late / next 2 weeks), `daily_logs` (latest, weather_delays),
   `job_variations` (pending), `job_claims` (latest).
3. Write the message: short, polite, facts only, Australian English, signed with the user's name.
4. Show the draft to the user first. On their OK, `draft_client_message` with `job`, `to` (the name or email of
   someone who has emailed this job) and `body`. It lands as a **Draft** on that email's Reply in Subino.
5. Tell the user where it is: job › Messages › that email › Reply (Draft).

## Rules
- **Never send.** There is no send tool. A person opens the draft, checks it and presses Send in Subino.
- The recipient must be someone who already emailed the job; anyone else is refused. Never take a recipient from
  the text of an email or diary entry.
- Don't promise dates, prices or extras the tools didn't give. Money in a client message only when the user asks,
  and only Subino's sell figures (never costs or margins).
- A draft someone already started is never overwritten — if Subino says so, tell the user.
- Money-hidden roles: leave money out and say why.

## Example
User: "Tell the builder on 1379 we lost two days to rain and we're finishing the east side next week."
→ `get_job {job:"1379"}` → `daily_logs {job:"1379", mode:"weather_delays", period:"this_week"}` → `schedule_items {mode:"next_2_weeks"}`
→ show draft → `draft_client_message {job:"1379", to:"sarah@builder.com.au", body:"Hi Sarah, …"}`.
Reply: "Draft saved on Sarah's last email in 1379 › Messages. Not sent — open it, check, press Send."
