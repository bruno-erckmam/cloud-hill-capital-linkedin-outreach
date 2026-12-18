# Intake and setup

## LinkedIn

- Use the built-in browser pane (the browser inside the Claude desktop app). Its tools are named `Claude_Browser__*`, with a `mcp__remote-devices__` prefix when the session runs in the cloud. If the tools are not loaded, load them with ToolSearch using the full prefix.
- If the browser tools are unavailable, say the built-in browser looks offline and ask the user to open the Claude desktop app on their computer. Do not switch browsers without asking.
- Navigate to `https://www.linkedin.com/feed/`. If the page shows the user's profile and navigation, they are signed in. Confirm the name with the user in chat ("Signed in as ...?").
- If a sign-in page appears: load the browser form-request tool and its status tool with ToolSearch, then call the form-request tool. The user types the password into a card. Never ask for it in chat. If the user pastes a password in chat, tell them not to and do not repeat it.
- Do not click Google or other provider sign-in buttons without the user saying so.
- A CAPTCHA or "verify you are human" step: stop, tell the user, do not attempt it.

## Gmail (Cloud Hill account)

- Look for Gmail tools (names start with `mcp__Gmail`). A user with more than one connected account has one tool set per account, and each tool description shows an account label. Several mailboxes may appear in the results of one account, because forwarded and copied mail shows up.
- Confirm the mailbox with a read-only search such as `in:sent` with metadata view and a small page size. Read the `sender` on the sent messages. The right mailbox sends from the user's Cloud Hill address.
- If the address is wrong or no Gmail tool is available, ask the user to connect the right account at `claude.ai/customize/connectors` and wait. Offer to open that page in the built-in browser. The user picks the Google account and approves access themselves.
- Never copy an email address out of a search preview. Open the thread first and read it from the sender or recipient fields.
- This plugin only reads mail. It does not send email.

## Google Sheets (list source)

- Use the Sheets connector. Read the tab headers first, then the rows. Save large reads to a file and process them with a script instead of reading them into the chat.
- Ask the user which column holds the LinkedIn URL and which holds name, firm, title and country. Do not guess.
- Keep rows with a `linkedin.com/in/` URL only. Drop duplicates by URL.
- Do not write to the sheet unless the user asks. If they want a status column, ask first and say which column you will add.

## Start-of-run summary

Before moving on, tell the user in two lines what is confirmed: LinkedIn account name, Gmail address, and the source they chose.
