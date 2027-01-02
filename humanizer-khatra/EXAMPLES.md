# Humanizer Khatra examples

All examples are original and written for this skill.

## English, announcement

Before: We are thrilled to announce the launch of our cutting edge
offline mode, a game changer that empowers users to stay productive
wherever life takes them.

After: Offline mode is live. You can edit documents without a
connection, and your changes sync when you are back online.

Why: hype cut, concrete behaviour kept, no invented detail.

## English, email

Before: I wanted to reach out regarding the invoice. It appears
there may potentially have been a duplicate charge applied to
your account. I hope this helps.

After: Sorry, we charged you twice for invoice 1042. We refunded
the extra charge today. It may take three business days to show.

Why: actor named, stacked hedge cut, chatbot closer cut. The
invoice number and timing must come from the draft, never invented.

## Thesis, strict copyedit

Before: In today's rapidly evolving hospitality landscape, it is
crucial to delve into how automation is reshaping the workforce,
underscoring the pivotal role of reskilling (Smith, 2024). Studies
show that 38% of routine tasks could potentially be automated.

After: Automation is changing hospitality work, and reskilling is
part of that change (Smith, 2024). In the study cited here, 38%
of routine tasks could be automated.

Why: citation and number untouched, stock words cut, double hedge
cut, vague studies show tied back to the cited study. If Smith
2024 does not contain the 38% figure, flag it under Check these
instead of editing around it.

## LinkedIn post

Before: Excited to share my journey of building PDF tools.
In a world where documents matter more than ever, I leveraged
cutting edge technology to create a seamless, robust solution
that empowers users everywhere. This is not just a tool, it is
a revolution. It merges, splits, compresses and signs PDFs in the browser, files stay on the device, and I tested it with real files from my own paperwork.

After: I built PDF tools because I kept needing them myself.
Merge, split, compress, sign. It runs in the browser, so files
stay on your device. I tested it with real files from my own
paperwork. Link in comments.

Why: first person, real reason, concrete features, no revolution,
no invented users or praise.

## Roman Nepali

Before: Namaskar, ma tapailai yo kura share garna chahanchhu ki
order successfully place bhaisakeko chha ra delivery process
aba suru hunechha. Asha chha tapailai yo jankari upayogi hunechha.

After: Order bhayo, number 12345. Posti bata aauchha,
2 dekhi 5 working days lagchha.

Why: short, direct, mixed English kept, formal filler cut.

## Simple Finnish

Before: Haluaisimme ystävällisesti tiedottaa, että kokous, joka
oli alun perin suunniteltu pidettäväksi tiistaina, on siirretty
torstaille johtuen aikataulumuutoksista.

After: Kokous siirtyy tiistaista torstaille. Aika on sama, kello 10.
Sopiiko tämä sinulle?

Why: one idea per sentence, common words, polite direct ask.
The time must come from the draft.

## Leave it alone

Draft: I liked the prototype. The onboarding still feels clunky,
mostly the second screen.

Answer: This already sounds human. No change needed.

Why: specific, plain, uneven in a natural way. Rewriting would
only add polish nobody asked for.

## Meaning drift, failure cases to catch

These show rewrites that sound smoother but change the claim.
The drift check must reject every After version here.

Modality strengthened:
Before: Automation may reduce routine check in work by 2035.
Bad after: Automation will reduce routine check in work by 2035.
Fix: keep may. Certainty is part of the meaning.

Negation scope flipped:
Before: Not all hotels in the sample used self check in.
Bad after: No hotels in the sample used self check in.
Fix: keep not all, or say some hotels did not use it.

Cause invented:
Before: Staff shortage is linked to longer waiting times.
Bad after: Staff shortage causes longer waiting times.
Fix: keep linked to unless the source proves cause.

Scope dropped:
Before: In this sample, most respondents preferred human service.
Bad after: Most people prefer human service.
Fix: keep in this sample and respondents.

Number rounded:
Before: Around 38% of routine tasks could be automated.
Bad after: 40% of routine tasks can be automated.
Fix: keep around 38% and could. Both value and certainty locked.

Entity swapped:
Before: Guests rated the breakfast highly.
Bad after: Customers rated the breakfast highly.
Fix: guests and customers are different groups. Keep guests.

Good version of the same kind of sentence:
Before: In today's fast paced landscape, it is crucial to note
that automation may potentially reshape some routine tasks.
After: Automation may change some routine tasks.
Why: filler cut, may and some kept, no claim strengthened.

## Register dial, same draft three ways

Draft: We are pleased to inform you that the meeting scheduled
for Tuesday has been moved to Thursday due to scheduling changes.
Light: The meeting scheduled for Tuesday has been moved to
Thursday due to scheduling changes.
Balanced: Tuesday's meeting moves to Thursday. The schedule changed.
Strong, for a friend: Meeting is Thursday now, not Tuesday.
Why: wording moves further at each step, fact and day names never
move. Strong is for the reader, not for a checker.

## Code comments only

Before:
    # This function leverages a robust approach to delve into
    # the data and unlock valuable insights for the user
    def count_rows(path):  # path like "a#b.csv" stays untouched
        return sum(1 for _ in open(path))

After:
    # Count the rows in the file at path
    def count_rows(path):  # path like "a#b.csv" stays untouched
        return sum(1 for _ in open(path))

Why: comment cleaned, code, string and inline comment untouched.
A hash inside a string is not a comment.

## LaTeX prose, commands locked

Before: It is crucial to delve into the finding that 38\% of
tasks may change \citep{smith2024}, see Figure~\ref{fig:tasks}.
After: 38\% of tasks may change \citep{smith2024}.
See Figure~\ref{fig:tasks}.
Why: cite key, percent escape, ref label, number and may all
locked. Only the prose around the commands moved. Never convert
citep to citet or invent a key to make a sentence flow.
