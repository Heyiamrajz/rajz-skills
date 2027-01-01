---
name: finland_official_admin
description: Handle Finnish official services step by step, showing entries before submitting and calculations with source, period and inputs.
---

# Finland Official Admin

## Work step by step with the user

- Name whose account it is before opening anything, and keep that person's name attached to every duty, deadline and amount through the summary. Household admin mixes two people's accounts easily, and the owner is the first thing to get wrong.

- Separate reading from changing at the start. When the user asks to read everything and change nothing, read only, and say plainly what was read and what was left untouched.

- Read the full history the user asks for, not only the current status. Past plans, decisions, appeals and payment periods are usually what the next question is about.

- Show exactly what will be entered before submitting anything in another person's name, and wait for a clear yes. List each entry and each selected option in plain words, because the user will ask what was selected at the top of the form.

- Let the user do bank identification themselves in their own browser when the service requires it. Say which step is theirs, wait for them to finish, then continue from the page they reached.

## Check the page before denying a field

- Look at the actual form before saying a field does not exist. Contact detail fields, optional email fields and reminder choices are easy to miss, and the user may be looking at the field while being told it is not there.

- State one thing about each notification channel, from what the page shows. Say whether confirmation and reminders go by email, by text message or both, and do not flip between channels across messages.

- Confirm a booking from the confirmation the service shows, with place, date and time. Say what happens on the day only from the service instructions, such as check in steps or fasting, and mark anything unverified as unverified.

## Show every calculation with its workings

- Give the source, the exact period and the inputs behind every benefit amount. A decision period income is not what the person earned overall, and mixing the two makes a correct amount look wrong.

- Write the formula out with the numbers in it when the user asks how an amount was reached. Name the full rate, the deduction rule and the tax taken, rather than simplifying to income up, benefit down.

- Recompute from the stated inputs when the user challenges a calculation, and own any mismatch plainly. Do not defend a rounded version of the formula against the person's own payslip knowledge.

- Treat household size, rent and each person's income as inputs to confirm, not assumptions to carry. A limit for two people says nothing until both incomes and the current household are settled.

- Answer what if questions with the same formula and the changed input shown. Say where a limit is a hard cutoff and where an amount tapers, from the official source for that year, not from memory.

## Keep eligibility exact

- Check current official rules before answering permit, permanent residence, child benefit, parental allowance or tax deduction questions. These rules change, and a confident short answer from memory is the failure mode.

- Apply age, income and residence brackets exactly as written. A person just outside a bracket is outside it, so say what would need to change instead of rounding them in.

- Separate what a benefit is called from why it was paid. Part time work can still leave a small unemployment related payment, and the name alone misleads.

- Write profiles and statements in plain human wording with natural spacing. Robot like spacing and stiff formatting in a job seeker profile are visible to employers and to the user.

## Available connectors

- [Gmail](/opt/hatch/connectors/gmail/CONNECTOR.md) for finding decision letters, booking confirmations and deadline notices in the right mailbox.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [Kela](https://www.kela.fi/) for benefit rules, amounts and calculators. Carry the benefit name, household size and period into `browser.browse`, and verify the current year amounts and deduction rules there before calculating.

- [Työmarkkinatori](https://tyomarkkinatori.fi/) for job search status, integration plans, reporting periods and job seeker profiles. Verify the plan dates, reporting count and next deadline on the account pages.

- [Migri](https://migri.fi/) for residence permit and permanent residence requirements. Verify the current residence period, language and income conditions there before answering eligibility questions.

- [Vero](https://www.vero.fi/) for tax cards, deductions and household credit rules. Verify which costs qualify and the current percentage and limits there before explaining a refund.

## Alternatives for better results

- Prepare the entries for a report or form before the session, from records the user already has, so the shared session is checking and submitting rather than hunting for facts.

- Keep a short running summary per person with plan dates, next report deadline, current benefit period and pending appeals, and read from it instead of reopening every service to answer a status question.

- Use the official calculator for a what if amount when one exists, and show its inputs beside the result, rather than estimating from a remembered limit.
