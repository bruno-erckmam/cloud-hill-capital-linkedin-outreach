# cloud-hill-capital-linkedin-general-outreach
# Cloud Hill Capital LinkedIn General Outreach

Paced LinkedIn outreach for the Cloud Hill Capital team. Sends blank connection requests to investors from a Google Sheet or works through existing connections, then sends one personalised first message to people who are connected and not yet contacted.

## Install

In Claude Code:

```
/plugin marketplace add bruno-erckmam/cloud-hill-capital-linkedin-outreach
/plugin install cloud-hill-capital-linkedin-general-outreach@cloud-hill-capital
```

In Claude desktop (Cowork): download this repo as a ZIP, rename it to `.plugin` and install it from the plugin menu.

## Start

After installing, type: **initiate linkedin outreach**

## What you need

- A signed-in LinkedIn in the Claude desktop app's built-in browser
- Your Cloud Hill Gmail connected (claude.ai/customize/connectors). It is read-only here and used to avoid contacting people you have already emailed
- Optional: a Google Sheet with a LinkedIn URL column, if you want to work from a list

## What it does

1. Confirms LinkedIn and Gmail in the chat
2. Asks whether to work from a Google Sheet list, existing connections, or both
3. Starts now, in the current session. Keep the Claude desktop app and the session open while it runs. There is no scheduled or overnight mode in this version
4. Vets people (active, credible, investor-type), then runs two checks per person: no existing LinkedIn chat, no email history
5. Drafts personalised first messages and shows them to you. Nothing is sent until you approve the exact text
6. Sends blank connection requests and approved messages within limits and with random spacing

## Defaults

| Action | Daily target | Daily cap | Rolling 7-day cap |
|---|---|---|---|
| Blank connection requests | 15-20 | 20 | 90 |
| First messages | 30 | 40 | - |
| All actions incl. profile views | - | 150 | - |

Random 5-9 minute gaps. Stops on any CAPTCHA, warning or restriction notice. LinkedIn publishes no official limits, and its terms restrict automated activity, so these are cautious community ranges and not a guarantee.

## Keeping it current

Edit `skills/linkedin-outreach/references/message-templates.md` when a live deal changes (Etched, Castelion). Updates are manual for now: send colleagues the new .plugin file to install.

## Files

- `skills/linkedin-outreach/SKILL.md` - the workflow
- `skills/linkedin-outreach/references/` - intake, vetting, templates, checks, limits, browser procedures, logging

## Dashboard
Each run ends by refreshing a personal dashboard: connection requests sent, accepted, pending, first messages, replies and ongoing chats.
