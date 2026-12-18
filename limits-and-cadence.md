# Limits and cadence

LinkedIn does not publish its limits. These defaults come from community and vendor data and sit below the top of the reported ranges. Premium and Sales Navigator do not raise the weekly invitation limit. They are caps for this plugin, not guarantees against account restrictions. LinkedIn's terms also restrict automated activity, so some risk remains whatever the pace. The user should know this.

## Defaults

| Action | Daily target | Daily cap | Hourly cap | Rolling 7-day cap |
|---|---|---|---|---|
| Blank connection requests | 15-20 | 20 | 10 | 90 |
| First messages to 1st-degree connections | 30 | 40 | 10 | none set |
| All actions, profile views included | - | 150 | - | - |

Each person researched costs roughly three actions (search or profile view, check, message). Count them.

## Counters

- Read the run log before any action (`run-log-and-reporting.md`). Keep today's and the rolling 7-day counts per action type.
- Before the first connection request of a session, open `https://www.linkedin.com/mynetwork/invitation-manager/sent/` and note how many requests were sent in the last 7 days, including any the user sent by hand. Subtract them from the 7-day budget.
- Stop before a cap is reached. Never use the last unit of a cap deliberately.
- Day boundary: the user's local midnight.

## Spacing

- Random gap of 5-9 minutes between sends. Vary it every time. Never a fixed interval.
- No more than 10 sends of one type in any hour.
- Spread the day's sends over the working day.
- Interleave connection requests and messages when both are due.
- Pause for 15-30 minutes after any page error or slow load, and stop after three errors in a row.
- Use a wait of under 10 minutes per shell call and chain calls. Do not use scheduled tasks or delayed reminders to send.

## Message cadence

- One first message per person. No follow-ups unless the user asks in this session.
- List flow: do not message anyone in the first 2 hours after they accept. Spreading messages over the next 1-3 days is better than a burst. Use acceptance dates from the connections page.
- Existing connections: message in approved batches of about 10, with the spacing above.
- Default sending hours are 08:00-20:00 in the user's local time, unless the person is clearly in another region, in which case use their local daytime where practical.
- Check for acceptances once per session, not repeatedly.
- Withdraw pending requests older than 21 days only after asking the user. Withdrawn requests also reset how the person sees you, so do not re-send.

## Stop conditions (stop, report, wait)

- CAPTCHA or any human verification
- A message that the weekly invitation limit is reached
- A restriction, "unusual activity" or security notice
- Being logged out
- A request for the user's email or phone number
- Three consecutive failures
- The user says stop

On any of these, do not try another route to finish the action. Report what happened and what would resume the run.
