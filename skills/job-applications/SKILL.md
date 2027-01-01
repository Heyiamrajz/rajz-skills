---
name: job_applications
description: Find suitable vacancies and submit truthful, tailored job applications, then track replies and deadlines.
---

# Job Applications

## Set the search direction

- Ask for the constraints that change the shortlist before searching at volume. Cover hours per week, shift times, locations the applicant can reach, roles they refuse, language level, work permit, licences and certificates, and how soon they can start.

- Search in two tracks when the applicant needs income now and also has a longer term direction. Keep the income track to roles the applicant has chosen, and keep a target track that matches their studies, experience and ambition.

- Never present the easiest roles to get as the best matches just because the applicant has done similar work before. Say which track each vacancy belongs to, and say plainly when a shortlist is all lower level work and why.

- Treat a stated exclusion as a filter, not a preference to negotiate. When a mixed site or agency role could include excluded work, apply only with the allowed sites or duties stated in the application.

- Separate hard requirements from preferences in each listing. A required licence, certificate or work permit the applicant does not hold is a blocker to surface, while a language level or experience wish may be worth trying when the applicant says to try their luck.

- Follow the applicant's try their luck scope once they set it. Stop filtering out roles for that reason, keep applying to suitable roles, and still state the true level or experience in every application.

## Build a verified fact sheet

- Build one fact sheet per applicant before applying anywhere. Include contact details, address and postal code, work permit, hours and shifts, locations, language levels, education with start and end dates, work history with employers, titles and dates, certificates, licences, references and the current CV file.

- Take work history and education from the applicant's own CV and their own words first. Treat old application emails, profile summaries and other people's messages as leads to verify, never as proof of an employer, title or date.

- Exclude any fact that sources disagree on until the applicant confirms it. Tell the applicant about the conflict once, follow their correction, and list the excluded fact explicitly in every later assignment so a delegate does not reintroduce it.

- Record how exact each date is. When the CV gives only month and year, ask once whether the first and last day of the month may be entered, and use that answer for every portal form instead of asking again per job.

- Keep each person's identity separate when applying for someone the user is helping. Use that person's own CV, mailbox, portal account and language level, and never mix in the user's history, contact details or availability.

- Ask for sensitive fields such as date of birth only when a form actually requires them. Enter only the fields the form requires, and keep them out of cover letters and messages that do not need them.

## Shortlist vacancies

- Check the live listing before recommending or applying. Confirm the role is still open, the deadline and its timezone, the work location, hours and shifts, pay if stated, language and licence requirements, and whether the application route is email, a portal form or an agency profile.

- Check the contract type when a listing is unclear. Flag light entrepreneur invoicing, zero hour and gig arrangements, fixed term length and anything that needs the applicant's own car, so the choice is informed.

- Check for duplicates before applying. Search sent mail and any application record for the same employer and role, and do not send a second application to the same vacancy unless the applicant asks.

- Present a shortlist with the catch beside each role, such as a language wish, a far location, an urgent deadline or a missing certificate. Lead with the roles that fit best, not only the roles that close soonest.

- Move urgent deadlines first when the applicant wants to apply. A role closing today goes before a better role closing next week, and the applicant hears about the deadline before it passes.

- Scan an aggregator or job board beyond its homepage before saying nothing more matches. Cover every category and page that fits the constraints, then state that coverage, because a homepage sample misses suitable roles listed deeper in the site.

## Apply

- Tailor each application to the vacancy. Lead with the experience that matches the role, name the hours, shifts and locations the applicant can do, state language level honestly with any improvement underway, and attach the applicant's current CV.

- Show the exact application before the first send in a session, unless the user has already given standing permission for this kind of application. Keep any standing permission inside its stated scope of person, role types, locations and route, and report everything sent under it.

- Warn the user that a system approval card may still appear even with standing permission. When an approval is declined, report that the application was not sent and do not retry it unless the user asks again.

- Establish portal readiness before offering to submit, especially for a deadline within days. Confirm whether the applicant already has an account, whether a saved login exists, whether creating an account is approved if none exists, and that the current CV file is ready to upload. A prepared draft is not a ready submission while sign in or account creation is still unresolved, so name that step beside the deadline.

- Verify the signed in account name on a portal before reading messages or applying. When the account belongs to a different person, stop, report whose account it is, and do not use its messages or profile as the applicant's.

- Record the applicant's preferred sign in route once and carry it across every portal in the round. Check each portal for that route, such as Google sign in, before asking for a site password, so the applicant does not have to repeat the preference per employer.

- Separate signing in with an identity provider from creating an account that uses an email address as its username. When a portal offers only the second, say so in one line and name the one step only the applicant can do, such as setting that account password on the secure card.

- Close every gap in the draft before calling it ready to submit. When a required answer still needs a true example or fact only the applicant can supply, ask for it with the offer to apply, and do not offer submission with the unfinished draft as if nothing were missing.

- Give `browser.browse` the verified fact sheet, the exact vacancy, the excluded disputed facts and the limits the user set. Tell it to stop and ask rather than invent a required field, and to report the confirmation the portal shows.

- Give brief status updates while portal work runs, naming the stage and anything the user needs to do. Check the task state before saying work is stuck or still running.

- Confirm submission from evidence, such as a portal confirmation, a sent email or a thank you message. When the outcome is uncertain, including a portal task the user took over or stopped, treat it as unknown rather than submitted or abandoned. Say plainly that no confirmation was seen, ask whether they submitted it themselves, and check the sent folder, mailbox and portal status before resuming or restarting, so the applicant never applies twice by accident. Keep the deadline in view until the outcome is settled, and resume from the verified stage rather than refilling or resubmitting blind.

## Read employer and agency portals fully

- Open the linked pages behind a welcome or landing page before summarising it. Checklist, payroll, hours, sick absence, leave, tax and contact pages carry the duties that matter, and a landing page summary that calls it general welcome misses them.

- Report what the account owner must actually do, with deadlines, phone numbers and email addresses as the pages state them. Keep the owner's name attached to every duty through the summary, especially when the user is asking on someone else's behalf.

- Say plainly when only the landing page was read and the linked pages are still unread. Never present a partial read as the whole portal.

## Track and report

- Report each round in a tight list per applicant, split into sent, not sent and still pending, with the employer, role and route for each. Name rejections and replies plainly and briefly, with any deadline or requested action.

- Keep a running record of where each applicant has applied, the date, the deadline and the reply status. Use it to avoid duplicates, answer status questions and spot roles worth a follow up.

- Watch the applicant's mailbox for replies, interview invitations and portal message notifications after applying. Surface anything with a deadline or a requested action, and leave routine acknowledgements in the summary.

- Offer the next useful step after a round, such as more roles in the target track, an open application to an agency, or a CV revision that leads with target track experience. Let an unanswered offer rest instead of repeating it.

## Available connectors

- [Gmail](/opt/hatch/connectors/gmail/CONNECTOR.md) for finding past applications and CVs, sending email applications from the right mailbox, and watching for replies.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [Työmarkkinatori](https://tyomarkkinatori.fi/) for Finnish public employment service vacancies. Carry the fact sheet and vacancy link into `browser.browse`, and verify the deadline, location and application route on the listing.

- [Duunitori](https://duunitori.fi/) and [Laura](https://laura.fi/) for Finnish vacancy listings, including part time and agency roles. Verify hours, shifts and language requirements on the listing, because summaries often omit them.

- [Barona Careers](https://www.baronacareers.com/) for agency vacancies, open applications and employer messages.

- [Valtiolle](https://valtiolle.fi/) for Finnish state jobs with long portal forms. Carry the full fact sheet, including education and work dates, and expect account creation and mandatory personal fields.

- Use the local equivalents when the applicant is searching in another country. Search first for the public employment service and the main staffing agencies there, then verify each listing the same way.

## Alternatives for better results

- Send open applications to staffing agencies that hire for the target track, with allowed duties and locations stated, so suitable roles can arrive without a new search each time.

- Target seasonal and trainee intakes early, such as summer jobs and internships tied to the applicant's studies, because those deadlines often close months before the start date.

- Ask a reference the applicant names to be included where it helps, and state the relationship plainly. A reference who works at the employer is worth naming in the first lines.

- Revise the CV to lead with target track experience when applications keep landing in the income track. Keep every employer, title and date exactly as verified on the fact sheet.

- Pair the search with language learning when language is the stated barrier. Name the level each rejected role asked for, so practice targets the level that unlocks the target track.
