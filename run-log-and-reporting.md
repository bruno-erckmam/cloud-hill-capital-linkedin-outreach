# Run log and reporting

## Log file

Keep one CSV in the working directory, `linkedin_outreach_log.csv`, appended after every action. Columns:

`timestamp, person, profile_url, firm, action, result, template, note`

- `action`: connect, message, skip, flag, withdraw
- `result`: sent, verified, skipped, flagged, failed
- `template`: deep_tech, defence, generic (messages only)
- `note`: the reason for a skip or flag (inactive, not investor, existing chat, already emailed, failed to load, low confidence), or the source used for personalisation

Also keep `approved_queue.json` with the approved people and exact message texts, and a `state.json` with counters and the next planned actions. Read these first at the start of every session.

## Resume

- At the start of every session, read the three files. If they are missing, ask the user for the last log (attach it) before sending anything, because the counters cannot be trusted without it. Workspace files can expire, so send the user the log at the end of each run.
- Skip anyone already in the log as connected-and-messaged, or skipped for an existing chat or email.

## Final report (after each session)

Send the log with SendUserFile, plus a short message:

- Sent today: connection requests X, messages Y
- Skipped, by reason: inactive N, not an investor N, existing chat N, already emailed N, failed to load N
- Flagged for your decision: names and why
- Pending acceptances: count and oldest
- Limits used: today and rolling 7 days against the caps
- Next: what is queued and when

Offer one next step. Do not recap every action.

## Updating the plugin

The templates and the live deal lines are in `message-templates.md`. When a deal changes, edit that file and share the updated .plugin file with colleagues. Updates are manual for now.
