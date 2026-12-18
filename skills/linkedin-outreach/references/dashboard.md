# Outreach dashboard

Every run ends by refreshing a personal dashboard so the user can track connection requests sent, accepted and ongoing chats.

## Data to keep (from linkedin_outreach_log.csv and state.json)
One row per person, CSV `outreach_people.csv`, columns:
`name,firm,role,source,request_sent_on,status,accepted_on,message_sent_at,message_by,template,chat`
- source: list | existing
- status: pending | accepted | existing (existing = already a connection, no request sent)
- chat: none | sent_no_reply | two_way (two_way = they replied)
- message_by: plugin or manual (only plugin messages count in the figures)

## Building it
1. Check for a dashboard from an earlier run in the user's artifacts (title "LinkedIn outreach"). If one exists, update its data file; do not create a second.
2. If none exists, call Artifact list_types, create from the dashboard/Data type titled "<User first name> LinkedIn outreach", attach the CSV as a file dataset, and build: six tiles (requests sent, accepted with rate, pending, first messages sent, replies, ongoing chats), two meters (requests today vs daily cap, messages today vs daily cap, from limits-and-cadence.md), and a table of everyone with status, accepted date, message time and chat state. Stats are computed from the CSV, never typed in.
3. Before filling the CSV, refresh statuses: open the sent invitations page (pending list) and the 1st-degree check for anyone no longer pending; check the inbox for replies from people the plugin messaged.
4. Upload the new CSV with a current `updated.at` timestamp and tell the user the headline numbers.

## Rules
- Only the user's own outreach data goes in the dashboard. No email addresses.
- State the snapshot time on the page. It is a snapshot, refreshed at the end of each run.
