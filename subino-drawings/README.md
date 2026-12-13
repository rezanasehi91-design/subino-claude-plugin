# Subino Drawings for Claude (Windows, beta)

Lets Claude work on your job drawings inside the **Subino Drawings** app on your own Windows computer: read sheets
and the finish schedule, find a finish code's tags, and draft its takeoff — line markups along wall runs on the
plans, areas with openings deducted on the elevations, heights from the sections — straight into the app's
takeoff, marked **To check** for your estimator. It can also save scope items, page names and RFI drafts.

Skills: `price-finish-code`, `mark-up-drawings`. The app also offers the prompts `price_finish_code` and
`cladding_scope_review`.

## Needs

- **Windows**, with Subino Drawings installed for your user (the normal installer puts it in
  `%LOCALAPPDATA%\Subino Drawings\subino-drawings.exe`).
- **Subino Drawings open and signed in**, with **Settings › Claude** switched on. If the app is closed, Claude is
  told "Open Subino Drawings, then try again."
- The **Claude takeoff** trial feature on for your company (beta — ask Subino support).
- Claude Code, or a Cowork session running on your computer. claude.ai in the browser and the phone apps can't start
  a program on your computer; for those, use the `subino` plugin's drawing review tools instead.

## Install

In Claude Code (or Claude: Customize › Plugins › Add marketplace › `rezanasehi91-design/subino-claude-plugin`):

```
/plugin install subino-drawings --marketplace rezanasehi91-design/subino-claude-plugin
```

## How it connects

The plugin starts `subino-drawings.exe --mcp-stdio`. That small bridge reads the app's local port and a secret key
from the app's own data folder (new on every start) and passes Claude's requests to the running app over
`127.0.0.1` only. Nothing listens on your network, and the bridge never goes through a proxy.

**Installed somewhere else?** (for example an IT-pushed MSI in Program Files) The plugin's path won't find it. In
Subino Drawings open **Settings › Claude**: "Add to Claude Desktop" writes the exact path for Claude Desktop, and
the Claude Code line there (`claude mcp add subino-drawings -- "<path to subino-drawings.exe>" --mcp-stdio`) adds it
for Claude Code. Use one or the other, not both with this plugin.

## Limits

- Claude never sets a rate, a price or a dollar figure. The app computes every quantity from the page scale.
- Everything Claude adds is a draft, marked To check (dashed on the page) until a person accepts or deletes it.
- Nothing is sent to a builder or supplier.

## Data

The drawings stay on your computer. Claude reads page text and pictures through the app and sends them to
Anthropic as part of your conversation, under your own Claude plan. The plugin itself stores nothing. The app
saves Claude's drafts to your Subino account like any other takeoff change.

## Privacy Policy

Subino's privacy policy, including data collection, use, storage, sharing, retention and contact details:
https://subino.com.au/privacy

Support: support@subino.com.au · Subino Pty Ltd, ABN 52 701 879 601, Victoria, Australia.
