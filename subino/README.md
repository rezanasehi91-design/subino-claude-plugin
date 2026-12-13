# Subino for Claude

Subino is job management and estimating for subcontractors (facade and cladding first, other trades through
templates and settings). This plugin connects Claude to your Subino account and adds skills for the jobs a
subbie's office does every week.

## What it does

Ask Claude in plain words, for example:

- "Give me this week's report on job 1379" — progress, money, schedule, site diary and what needs you.
- "Which jobs are over budget, and why?" — per job and per cost code.
- "Price 420 m² of the Alpolic FR scope on 1412 from our template" — an estimate built from your own templates and catalogue.
- "Build the install programme for 1379, starting 3 Feb" — items on the job's Gantt.
- "Draft an update to the builder on 1379" — a reply draft on the job's email, for you to check and send.
- "Make a template for Vitrabond from our Alucobond one."
- "Check my inbox for anything about 1412 and put it in Subino" — uses your own Gmail or Outlook connector.

Skills in this plugin: `weekly-job-report`, `over-budget-check`, `build-estimate-from-template`, `build-schedule`,
`draft-client-update`, `create-scope-template`, `email-to-subino`.

## Set up

1. Install the plugin. In Claude: Customize › Plugins › Add marketplace › `rezanasehi91-design/subino-claude-plugin`,
   then install **Subino**. In Claude Code:

   ```
   /plugin install subino --marketplace rezanasehi91-design/subino-claude-plugin
   ```

2. Open the plugin's **Connectors** tab and connect **Subino**. Sign in with your Subino email and password and
   approve the access. Claude then sees what your Subino role can see, nothing more.
3. Reading works straight away. **Writing** (adding estimate lines, schedule items, notes, tasks, drafts) needs
   your company's **Claude can write** switch in Settings › Connect Claude. Subino support turns it on for your
   company — email support@subino.com.au.

## Limits and safety

- **Your role's rules apply.** Claude uses your own Subino sign-in. A role that can't see costs gets words
  ("costs hidden for your role"), never made-up figures.
- **At most 30 changes an hour** per person through Claude.
- **Everything Claude changes is tagged From Claude**, logged in Settings › AI activity, and can be taken back for
  24 hours with **Undo** (in Subino, or by asking Claude).
- **Nothing is ever sent.** Claude can leave a reply draft on a job's email; a person checks it and presses Send
  in Subino. There is no send tool.
- Prices and rates only ever come from your own catalogue and templates. A line with no rate stays **Rate TBC**
  for a person to price.

## Data

The plugin talks to one place: Subino's server at `https://app.subino.com.au/mcp`, over HTTPS, signed in with
OAuth as you. It sends the questions and changes Claude makes on your behalf and receives your Subino records
(jobs, money, estimates, schedules, diary, drawing review text). The plugin itself stores nothing and runs no
code on your computer. The `email-to-subino` skill reads email only through the mail connector you have already
connected to Claude yourself; Subino never receives your mailbox, only the note, task, schedule change or draft
that you see Claude add.

## Privacy Policy

Subino's privacy policy, including how data sent through Claude is collected, used, stored, shared and kept,
and how to contact us: https://subino.com.au/privacy

Support: support@subino.com.au · Subino Pty Ltd, ABN 52 701 879 601, Victoria, Australia.
