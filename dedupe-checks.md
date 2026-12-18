# Dedupe checks

Run both checks for every person, before drafting and again right before sending. A person who fails either check is skipped and logged.

## LinkedIn chat check (never message someone with an existing chat)

An existing conversation in any direction counts: the user wrote first, the person wrote first, or an old thread from years ago. Skip all of them.

1. Preferred, once per run: load the inbox at `https://www.linkedin.com/messaging/` and scroll the conversation list to the bottom, collecting the names. Re-scroll at the start of each new session. Search is the fallback for names not found this way.
2. Per person: open `https://www.linkedin.com/messaging/?searchTerm=SURNAME` (URL-encode accents and spaces). Wait for the page to finish loading, then **take a screenshot and read the conversation list**. The page text is unreliable here: it can show "No messages yet" while results are still loading. Do not conclude "no chat" from the page text alone.
3. Search by surname, then by first name if the surname is common. A result whose name does not match the person (for example someone with the same surname) is not a match.
4. A match, or any doubt about identity: skip and flag.
5. Also treat as "chat exists" anyone the user has messaged in the last few minutes, including messages sent by the user by hand during the run. Re-check right before sending.

## Gmail check (never message someone the user has already emailed)

Use the Cloud Hill Gmail connector only.

1. Build queries from the person's name, firm name and firm domain if known (from the sheet or the firm's website). Examples: `in:anywhere (Surname OR "Full Name")`, `in:anywhere from:domain.com OR to:domain.com`. Include trash and archive by setting `includeTrash` to true.
2. Use the metadata view for the search. For any hit, open the thread to read addresses and bodies before judging. Never copy addresses out of preview text.
3. A person counts as already emailed when a thread shows the user sent a message to them, or they wrote to the user, or they are on copy of a thread with the user. Skip them either way.
4. People use more than one address. Match on name and firm, not on a single address.
5. An empty result is meaningful only after a name-based and a domain-based query have both returned nothing.
6. Low-confidence matches (same name, different firm; a common name): flag for the user, do not send.

## What to show the user

In every draft batch, for each person show the result of both checks in a few words, for example: "connected - no chat - no email". Counts of people skipped by each check go in the report.
