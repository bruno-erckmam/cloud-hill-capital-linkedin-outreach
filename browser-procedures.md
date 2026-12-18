# Browser procedures

Exact procedures for the built-in browser pane, with the pitfalls found in practice.

## General

- Take a **screenshot before clicking** and click by coordinates read from that screenshot. The pane's size changes between pages and sessions, so never reuse coordinates from an earlier layout. Read a fresh screenshot each time.
- A screenshot that returns all grey is hidden. Take it again, or confirm the result by another route (the inbox thread, the Pending label).
- Do not use element-reference clicks on "Invite X to connect" links. One of them hit a hidden navigation element and opened Sales Navigator. Use coordinate clicks.
- JavaScript can read the main page (`main` text, link addresses, button positions) but cannot reach the messaging overlay. Type into the message box with the keyboard tools.
- To get a person's profile address, read the `/in/` link from the search or connections page with JavaScript, strip the query string, and open it.
- To check that a person is a 1st-degree connection: `https://www.linkedin.com/search/results/people/?keywords=NAME&network=%5B%22F%22%5D`. A result tagged 1st with a Message button confirms it.

## Reading a profile

- `main.innerText` of the profile page gives headline, Activity block, follower count and mutual connections. Check the Activity block as described in `vetting-and-targeting.md`.

## Sending a blank connection request

1. Open the profile and take a screenshot.
2. If a **Connect** button is shown, click it.
3. If the main button is Follow or Message, Connect is under the **...** menu next to it. Click the menu, take a screenshot, click Connect.
4. In the dialog click **Send without a note**.
5. Verify: the profile now shows **Pending**, or a toast says the invitation was sent. If neither, do not retry without checking the sent-invitations page.
6. Log it. If LinkedIn asks for the person's email address to connect, stop on that person, log it and skip. Do not provide one.

## Sending a message (1st-degree)

1. Open the profile and take a screenshot. Confirm it is the right person (name, headline, 1st degree).
2. Click **Message**. A message box opens. Take a screenshot and confirm the recipient name and headline in the box.
3. Click in the text area.
4. LinkedIn is set to "Press Enter to Send". **Never press Enter inside the text.** Type each paragraph with the type action, and put line breaks in with `shift+Return`, twice between paragraphs. Typing a newline character can send the message half-written.
5. Take a screenshot and compare the box with the approved text word for word, including the paragraph spacing. Fix any difference before sending.
6. Press Return once to send.
7. Verify: open `https://www.linkedin.com/messaging/`, take a screenshot, and confirm the new thread shows the exact text with a delivered tick. Log it.

## Reading the inbox

- Use screenshots for the conversation list (see `dedupe-checks.md`). Page text from the messaging search can be empty or misleading while loading.

## Pitfalls seen

- Search can auto-correct names (for example accents). Use the profile page itself to confirm identity.
- Some profiles fail to load (404 or blank main section). Skip and log them.
- Some profiles show 12,000+ "followers" that belong to a different section. Read only the Activity block.
- A blocked or declined browser action is not a reason to try a different tool for the same action. Report it.
