---
name: account_history_scan
description: Scan email and message accounts across their full history and report what was actually read.
---

# Account History Scan

## State the scope before scanning

- Name the accounts, the date span and the depth before starting. Inventory means thread and message counts, dates, unread counts and previews. Body reading means opening message text itself. Keep the two apart in every update and report.

- Take "scan everything" and "from the start" as the scope the user wants. Do not silently substitute recent messages and then present the result as the whole scan.

- When reading every body is not feasible, say so up front and proceed in tiers without making the user re-ask. Cover the full inventory first, then the bodies that carry the answer, such as unread, action items, top threads and a sample across the years.

- Keep each account and each person separate. Label results by account, and never merge another person's mailbox or messages into the user's totals or conclusions.

- Carry the user's current limit on rate or depth into every delegated scan, in the brief itself. When the user changes that limit, pass the change to work still running and stop citing the old limit as the reason coverage ended.

- Say plainly when an exact rate limit percentage is not visible. Work conservatively, stop that account on a rate limit response, and report where coverage stopped instead of guessing a percentage.

## Read bodies for the conclusions

- Treat counts, subjects, snippets and latest message previews as leads, not evidence. A conclusion about what was said, what needs action or what a relationship is like needs the message bodies behind it.

- Read the bodies of unread and action items in full, including sent replies, before calling anything urgent, answered or still open.

- Keep the state of every outgoing message exact. Prepared, drafted, approved, sent and declined are different states, and a draft found in a mailbox or a prepared file is not evidence that anything was sent. A draft the owner decided not to send is closed, not pending.

- Call a reply awaited only when a sent copy or a service confirmation proves the message went out. When that evidence is missing, report the state as unverified and check the sent folder or ask the account owner before building follow ups, reminders or duplicate warnings on it.

- Judge closeness and personality from body samples, not volume alone. Sample top threads, recent threads, older threads and groups, and weigh reciprocity, confiding, help given and received, calls and ordinary daily talk.

- Discount one sided volume. Repeated shares, forwards, freebie posts and marketplace threads show activity, not closeness, until the bodies show a personal exchange.

- Record the sample as you go, with threads opened and messages read per account. The report needs those numbers, and memory of "a lot" will not reconstruct them.

## Report the coverage honestly

- Report per account the totals found, the date range covered, unread counts, how many bodies were read or sampled and what was not read. Mark estimates and capped counts as estimates.

- Never say everything was read or the scan is complete when only an inventory or a sample finished. Name the tier that finished, such as inventory complete and bodies sampled.

- Answer a direct question about depth first. If not every message was read, say that in the first sentence, then give the coverage numbers.

- Lead with what needs action, then patterns, then inventory. Keep inference labelled as inference, and tie each claim about a person to the sampled exchange that supports it.

- Name anything left unverified and the concrete next step that would verify it, such as a deep read of one person, topic or date range.

## Available connectors

- [Gmail](/opt/hatch/connectors/gmail/CONNECTOR.md) for searching, counting and reading the user's Gmail accounts.

- [Messenger](/opt/hatch/connectors/messenger_read/CONNECTOR.md) for the user's Messenger chats, including Marketplace threads.

- [Instagram Messages](/opt/hatch/connectors/instagram_messages/CONNECTOR.md) for the user's Instagram direct messages and message requests.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Split a large scan by account and run the parts in parallel, with the same scope tier, current limits and coverage fields in each brief, so the reports combine without gaps.

- Follow a broad scan with a targeted deep read when the user cares about one person or topic. That reads every body in a narrow slice instead of sampling everything thinly.

- Reuse a finished inventory as the map for later questions. New body reading then starts from known totals, dates and top threads instead of rescanning from zero.
