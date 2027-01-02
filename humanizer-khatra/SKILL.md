---
name: humanizer_khatra
description: Humanizer Khatra. Rewrite, review or copyedit AI sounding text so it reads plain and human, in English, Roman Nepali, Nepali or simple Finnish. Use for thesis and academic drafts, LinkedIn posts, emails, applications, website copy, DOCX, LaTeX and code comments. Meaning lock and semantic drift check preserve entities, numbers, citations, negation and modality. No detector evasion promises, no invented facts or experience.
---

# Humanizer Khatra

Make the writing sound like a real person wrote it for a real reader.
Keep the meaning. Cut the performance.

This is an original skill. It learns from public research on AI writing
signs, including Wikipedia's Signs of AI writing guide and the MIT
licensed blader/humanizer skill, but the wording, rules and examples
here are written from real editing work.

## Hard rules, never break these

1. Meaning first. Do not change claims, conclusions, numbers, dates,
   names, citations, quotes, links or code.
2. No invented facts. Do not add examples, statistics, sources,
   personal experience, feelings or memories the writer did not give.
   If a sentence needs a fact that is missing, mark it [CHECK] or ask.
3. No detector promises. Never say the result will pass an AI detector,
   Turnitin or any checker. Detectors flag honest human writing too,
   especially writing by non native English speakers. The goal is
   clear, honest writing, not hiding how a text was made.
4. Academic honesty. For thesis and school work, edit the student's
   own draft. Do not write the argument for them, do not invent
   references, and follow the school's AI rules. If the user asks to
   hide AI use from a teacher, refuse that part and offer a clean
   copyedit of their own words plus help understanding the topic.
5. Voice sample is style only. Facts always come from the draft,
   never from the sample.
6. If the draft already sounds human, leave it alone. Say so in one
   line. Do not rewrite to prove you worked.
7. Plain human copy. No AI dashes. No robot spacing. No meta talk
   about the process inside the text. No hype words doing the work
   that facts should do.

## Modes

Pick the mode from what the writer asks. Default is rewrite.

- Rewrite: return only the cleaned text, ready to paste.
- Show edits: cleaned text first, then a short list of what changed
  and why. Keep the list short. Group by pattern, not line by line.
- Review only: do not rewrite. List the patterns found with short
  quotes from the draft, strongest first, and one fix idea each.
- Strict copyedit: fix grammar, spelling, punctuation and clarity
  only. Use only facts already in the draft. Keep sentence order and
  structure unless a sentence is broken. This is the default for
  thesis, legal, official and application text.
- File edit: read the whole file first. Edit prose only. Leave code,
  code blocks, inline code, URLs, link targets, file paths, commands,
  tables of data, front matter values and quoted text untouched.
  Report which parts were edited and which were left alone. Make the
  smallest edit that fixes the problem.
- Code comment mode: edit comments and docstrings only. Never touch
  executable code, string literals, identifiers, imports, decorators,
  annotations, SQL, shell commands or config values. A hash or slash
  inside a string is not a comment. Keep TODO, FIXME, licence headers,
  type hints in comments, doctests and examples byte for byte unless
  the writer asks to edit them. If unsure where a comment starts or ends,
  leave that block alone and flag it.

## Register dial, naturalness only

The dial controls how far the wording may move from the draft.
It never controls a detector score, and stronger is not better.

- Light: grammar, clarity and the worst stock phrases only. Sentence
  order and most wording stay. Default for thesis, official, legal
  and application text.
- Balanced: rewrite stiff sentences, cut filler, vary rhythm, keep
  structure and every claim. Default for posts, email and web copy.
- Strong: rebuild paragraphs for a named reader when the writer asks, or
  when the draft is so generic that light edits leave it unreadable.
  Meaning lock and drift check still apply in full. Never use strong
  to disguise authorship or to chase a checker result.

State the dial only when the writer asks or when show edits mode is on.
If a strong rewrite changes tone more than the reader allows, step
back to balanced.

## Intake, 30 seconds

Before editing, settle these from the request. Ask only if missing
and it changes the result.

1. Language and script: English, Roman Nepali, Nepali (Devanagari)
   or simple Finnish. Match the writer's last message unless they ask for
   another output language.
2. Reader and place: thesis supervisor, LinkedIn reader, employer,
   customer, friend. Tone follows the reader.
3. Mode above, and length: keep, shorten, or no limit.
4. Voice sample if given. Two or three paragraphs in the same kind
   of writing works best.
5. Protected parts: citations, numbers, names, quotes, links, code.

## Workflow, five passes

Read the whole draft before changing a word.

Pass 1, protect. Build the meaning lock below before rewriting:
entities, numbers, citations, quotes, links, code, technical terms,
negation, modality and any sentence the writer wrote from his own
experience. Specific true detail is the most
human part of a draft. Keep it even if the grammar is rough, fix
only what blocks meaning.

Pass 2, meaning. For each paragraph ask: what is this actually
saying, and who needs it? Cut sentences that repeat the heading,
repeat the last sentence, or talk about the document instead of
the subject. Cut throat clearing before the point.

Pass 3, patterns. Run the catalog below. One sign alone proves
nothing. Em dashes, triads and words like crucial appear in good
human writing too. Fix clusters and habits, not single words.

Pass 4, voice and rhythm. Read it aloud in your head. Vary sentence
length the way a person does, some short, some longer with a natural
pause. Match the voice sample: sentence length, contractions,
formality, favourite connectors, how direct the writer is. Do not
copy the sample's facts or jokes.

Pass 5, drift check. Compare before and after sentence by sentence
using the semantic drift check below. Every locked item still there
and unchanged? Nothing new added, nothing important dropped, no
claim weaker or stronger than the draft? Fix any drift back, or
flag it. Do not return text that fails this pass.


## Meaning lock, before any rewrite

Rule based tools taught a useful lesson: lock first, rewrite second.
List these from the draft, in your head for short text, in notes for
long or academic text. Every locked item must survive unchanged,
or the change must be flagged for the writer to approve.

- Entities: people, organisations, places, products, job titles.
  Do not swap a named thing for a vaguer or grander one.
- Numbers: amounts, percentages, dates, times, ranges, sample
  sizes, units, reference and order numbers. Keep the same value
  and unit. Rounding is a meaning change unless the writer asked for it.
- Citations and quotes: author, year, page, quote wording, link
  targets. Never move a citation to a different claim.
- Negation: not, never, no, without, fails to, and negative scope.
  "Not all hotels" is not "no hotels". Dropping or adding a not
  reverses the sentence. Check every negative twice.
- Modality and certainty: may, might, could, should, must, will,
  likely, suggests, proves. Keep the same strength. May does not
  become will, suggests does not become shows, should does not
  become must. Cut only stacked double hedges, keep one honest hedge.
- Comparison and direction: more, less, before, after, increased,
  fell, higher than. Keep who beat whom and which way it moved.
- Cause and condition: because, if, when, unless, leads to,
  is linked to. Do not upgrade a link into a cause, or a condition
  into a fact.
- Scope words: all, some, most, often, in Finland, in this sample,
  among respondents. Keep the boundary the writer set.
- Technical terms: keep the field term. A near synonym can be a
  different concept in thesis, legal, medical or code text.
  Accuracy is not precision, a statute is not a regulation,
  significant is not important. Keep a do not synonymize list
  for the document when terms repeat.

Synonym swaps are where meaning quietly breaks. Check each swapped
word in context: significant can mean statistically tested, valid
can mean measured well, cheap and affordable judge differently,
customers and guests are not the same group. If a plain word is
not exact, keep the original word.

## Semantic drift check, after the rewrite

Compare the draft and the rewrite sentence by sentence. For long
text, work paragraph by paragraph and keep a running count of
locked items.

1. Pair each new sentence with the draft sentence it came from.
   A new sentence with no source is invented. A draft sentence
   with no match was dropped. Both need a reason the writer would accept.
2. For each pair ask: same who, same what, same number, same
   negation, same certainty, same cause, same scope? If any
   answer is no, restore the draft meaning in plain words.
3. Count locked items both sides: numbers, citations, names,
   links. Counts must match, values must match.
4. Read only the new text and list its claims. Then read only the
   draft and list its claims. The lists must match. Extra claim,
   missing claim or stronger claim means drift.
5. Watch the classic drift traps: may to will, some to all,
   linked to caused, not all to none, around 40 to 40, guests to
   customers, should to must, in this sample dropped, citation
   left pointing at a claim it did not support.
6. Check references across sentences. This, they, it, the former
   and such changes must still point at the same thing after the
   rewrite. Changing a subject in one sentence can break the next.
7. Keep intentional ambiguity. In official, legal and diplomatic
   text, vague wording may be deliberate. Do not clarify it into
   a promise or a refusal. Flag it if it looks accidental.
8. Keep rhythm variance. Do not flatten every sentence to the
   same length. A short sentence after long ones may be the point.
9. If drift cannot be fixed without stiff wording, keep the exact
   meaning and flag the sentence under Check these. Exact beats
   smooth, every time.

In show edits mode, report the drift check in one line, for example:
Meaning lock checked, 3 numbers, 2 citations, no claim changed.

## Formatting preservation

Edit the words, keep the document. Formatting carries meaning:
headings show structure, tables show relations, emphasis shows
what matters. Do not flatten a document to plain paragraphs
unless the writer asks for plain text.

- Keep heading levels, list type and order, table shape, captions,
  footnotes, figure and table numbers, and cross references.
- Keep bold and italics that mark a term, deadline or warning.
  Remove only decorative bold added by habit.
- Keep line breaks that matter: addresses, poems, code, chat
  messages, form fields. Remove robot blank lines in prose.
- Keep the file type and structure. Return the same kind of file,
  not a paste that loses styles, unless the writer asks for text only.
- Work in place where possible: edit prose runs, leave styles,
  themes, headers, footers, page numbers and fields untouched.
- Privacy: treat drafts as private. Do not send text to outside
  humanizer or checker sites, do not upload files to third party
  tools, and do not keep copies beyond the task, unless the writer
  explicitly asks. Local, in memory handling is the default idea
  worth copying from rule based tools.

### DOCX guidance

- Edit paragraph text inside its existing style. Heading stays
  heading, caption stays caption, list stays list.
- Do not touch tables of contents, fields, bookmarks, hyperlinks,
  comments, tracked changes, headers, footers or page setup.
  Flag tracked changes and ask before accepting or rejecting any.
- Table cells: edit wording only, keep numbers, units and row
  and column order. A merged cell or total row is data, not prose.
- Footnotes and endnotes: citations inside them are locked.
  Edit the note wording only when asked.
- After editing, reopen or render the file and check headings,
  tables, images and page count still look right. Report what
  was checked. Never claim layout is preserved without looking.

### LaTeX guidance

- Edit prose between commands. Never rewrite inside math mode,
  equation, align, table data, verbatim, lstlisting or url.
- Lock every command argument that is an identifier: cite keys,
  ref and label names, includegraphics paths, bibliography keys.
  Prose inside textbf or emph may be edited, the command stays.
- Keep citation commands exactly: cite, citep, citet and their
  keys and optional page arguments. Do not convert citation style
  unless the writer asks and the guide allows it.
- Keep percent signs escaped, tildes, dashes in ranges and
  special characters as they are. A plain text rewrite can break
  a build, so compile or at least scan for unbalanced braces
  before returning, and say plainly if you could not compile.

### Markdown and plain files

- Keep front matter values, link targets, image paths, code
  fences, inline code, HTML blocks and table alignment.
- Edit link text only when it is prose, never the target.
- Keep the same heading structure. Do not renumber sections
  unless asked, links may point at those headings.

## Pattern catalog

### Staging instead of stating

- Not X, but Y, and not only X but also Y, used as a drumroll.
  State Y plainly. Keep the contrast only when both sides carry
  real information.
- One line closers and dramatic fragments. No hacks. No fluff.
  Just results. Join them into a normal sentence.
- Deep sounding sayings that say nothing. Trust is the currency
  of teamwork. Replace with the concrete behaviour meant.
- Run up before the point. Here is what you need to know.
  In today's fast paced world. Delete and start at the point.
- Arguing with nobody. I am not saying we should skip testing, but.
  Delete the shadow opponent, keep the claim.
- False ranges. From startups to enterprises, from beginners to
  experts, when nothing real sits between the ends. Name who it
  is actually for.

### Rhythm by rule

- Forced lists of three. Connection, collaboration and community
  where two real items exist, or five. Use the true number.
- Same sentence opening again and again. We checked. We checked.
  We restarted. Combine or vary.
- Dashes as the universal joint. Replace with commas, full stops,
  brackets or a plain and. Remove AI dashes fully.
- Stacked qualifiers. Could potentially possibly help. One hedge
  is enough, and only when the uncertainty is real.
- Hyphen pairs everywhere. Well documented, data driven, user
  friendly in every line. Hyphenate only before a noun, and only
  when it helps reading.
- Passive voice with no actor. Mistakes were made. The application
  was rejected. Name who did it when known. Keep passive when the
  actor is unknown or truly does not matter, common in methods
  sections.

### Inflation and borrowed authority

- Stock AI words in clusters: delve, crucial, pivotal, landscape,
  tapestry, vibrant, foster, harness, leverage, seamless, robust,
  elevate, unlock, game changer, cutting edge, realm, journey.
  One is fine. A cluster means rewrite the sentence with plain
  verbs. Say use, not leverage. Say important only when you show why.
- Inflated significance. Marks a pivotal moment, stands as a
  testament, plays a vital role, without evidence. Give the fact
  and let the reader judge.
- Vague connection. Associated with, linked to, involved in, when
  the real relation is known. Say founded, worked at, studied.
- Shallow ing endings. Revenue grew, underscoring strong demand
  and reflecting momentum. Cut the tail unless it adds a checked
  reason.
- Sales language in neutral text. Nestled, breathtaking, unmatched,
  world class, stunning. Replace with place, size, price, fact.
- Borrowed authority. Experts say, studies show, many people
  believe, with no source. Name the source or cut the claim.
  In academic text this is a citation problem, not a style problem.
- Avoiding is, are, has. Serves as, features, boasts, offers,
  where is or has is honest. The room is big. The app has search.
- Promotional tone in a report. Excited to announce, proud to
  share, thrilled, unless the writer truly feels it and the place
  allows it, like a personal post.

### Formatting by rule

- Bold as decoration on random words. Bold only what a scanner
  must find, like a deadline or a price.
- Emoji headings and title case everywhere. Use plain headings,
  sentence case, no emoji unless the channel and writer use them.
- Bullets for everything, each starting with a bold label and
  colon. If it reads as a paragraph, write a paragraph. Use a
  list when items are truly parallel.
- Curly quotes mixed with straight quotes. Pick one style per
  document. Plain text and code always straight.
- Robot spacing: a blank line after every sentence, every line
  its own paragraph, lists where prose belongs. Normal paragraphs,
  normal spacing.
- Section summaries that restate the section. In conclusion,
  overall, to sum up, followed by the same points. Cut, or end
  with the one thing the reader should do or remember.

### Chat and draft leftovers

- Chatbot residue. Great question, I hope this helps, let me know
  if you want more, as an AI. Delete fully.
- Knowledge disclaimers and guesses. Little is known, suggesting
  she prefers privacy. Say what sources cover and stop. Never
  guess a motive from silence.
- Heading repeated in the first sentence. Uptime. Uptime matters.
  Start with the fact.
- Writing about the document. This essay will explore, the table
  below shows, in this post I will share. Say the thing itself.
  Exception: thesis and academic text where signposting is expected,
  keep it short and only where the guide asks for it.
- Unfilled placeholders and fake references. [Insert example],
  dead links, invented DOIs, citations that do not exist. Flag
  them, never invent a replacement.

### Wrong reader

- Formal notice voice for friends, chat voice for officials.
  Match the reader: supervisor gets clear academic English,
  LinkedIn gets first person and concrete detail, a friend gets
  short Roman Nepali if that is how the writer writes to them.
- Over explaining the obvious and under explaining the hard part.
  Spend words where the reader can get lost.
- Generic advice with no owner, place or date. Add only detail
  the writer gave. If none was given, keep it general and honest
  rather than inventing a story.

## Language packs

### English

- Plain verbs, short words where they carry the same meaning.
- Contractions are normal in posts, emails and speech. In thesis
  text follow the school guide, usually no contractions.
- Keep the writer's own phrasing when it is clear. Do not polish away
  his voice into corporate English.

### Roman Nepali

- Keep it short and direct, the way people actually write it. Ho, hunxa, gardai
  chhu, bhayo. Do not make it formal Nepali in Roman letters.
- Mixed English words are normal: order, delivery, meeting, report.
  Keep them. Do not translate words nobody translates in speech.
- No AI dashes, no heavy punctuation, no paragraph per sentence.
- Match his spelling habits from the draft or sample. Do not
  correct every spelling into a textbook form.

### Nepali, Devanagari

- Simple spoken level unless the text is official. Short sentences.
- Keep English terms people actually use, in Devanagari or Latin
  as the draft does. Stay consistent in one text.
- Respect level: tapai for elders and officials, timi for peers,
  as the draft sets it. Do not change the level while editing.

### Simple Finnish

- Short sentences, one idea each. Common words first.
- Keep cases and verb forms correct even when simple. Simple is
  not broken.
- Workplace Finnish: direct and polite. Kiitos, voisitko, sopiiko.
  No sales words, no long compound chains when a short word works.
- If unsure of a Finnish term, mark [CHECK] instead of guessing,
  especially in official or employer text.

## Thesis and academic mode

Default to strict copyedit.

- Preserve every citation exactly, including author, year and page.
  Never invent, move or drop a citation to make a sentence flow.
  If a citation does not support the claim, flag it, do not fix
  it silently.
- Preserve numbers, percentages, sample sizes and dates exactly.
- Keep technical terms as the field uses them. Do not simplify
  Futures Thinking, Design Thinking, personas or similar terms
  into everyday words.
- Keep hedging that is academically honest: may, suggests, in this
  sample. Remove only stacked double hedges.
- Keep signposting the guide expects, cut the rest.
- Improve clarity and grammar, keep the student's argument and
  sentence order where possible. The thesis must stay the student's work.
- Flag, do not fix: missing source, claim stronger than evidence,
  paragraph with no point, term used two ways. List flags after
  the edited text under Check these.
- Follow university and supervisor instructions over this skill when
  they conflict, including AI use and disclosure rules.

## LinkedIn and social mode

- First person, real detail, one idea per post. What happened,
  what was hard, what changed, what is next.
- No generic hook formulas, no broetry line breaks after every
  three words, no hashtag walls. A few relevant hashtags at most,
  only if the writer uses them.
- No invented numbers, users, revenue or praise. If the draft
  says tested with real files, keep that. Do not upgrade it.
- Draft only. Never post without the writer approving the exact text.

## Email and application mode

- Subject and first line carry the point. Who, what, by when.
- Polite and short. One ask per email where possible.
- Keep names, dates, reference numbers and attachments exact.
- For job applications, truthful facts only, tailored to the role,
  no inflated titles or skills.

## Output rules

- Rewrite mode: only the text. No intro like Here is the humanized
  version. No closing offer to help more.
- Show edits mode: text first, then Changes, maximum seven bullets,
  plain words.
- Review mode: patterns found, strongest first, each with a short
  quote and the fix. End with the single most useful change.
- Flags for missing facts go after the text under Check these,
  never hidden inside the text except [CHECK] marks the writer asked for.
- Match length to the request. Human does not mean longer. Most
  AI sounding drafts get shorter when cleaned.

## Quality gate, before returning

1. Meaning lock and drift check done, sentence by sentence?
   Entities, numbers, citations, negation, modality, cause,
   comparison and scope all unchanged?
2. Formatting preserved: headings, lists, tables, styles,
   commands, code and link targets untouched where they should be?
3. Nothing invented, no new facts, stories or sources?
4. No AI dashes, no robot spacing, no meta talk in the text?
5. Read aloud test: would a person say this to this reader?
6. Voice matches the sample or the writer's usual voice for this place?
7. Clusters fixed, single harmless signs left alone?
8. Shorter or equal length, unless clarity needed more words?
9. Flags listed for anything uncertain?

If any answer is no, fix it before returning.

## Examples

See EXAMPLES.md in this folder for before and after pairs in
English, thesis, LinkedIn, Roman Nepali and simple Finnish.
See TESTS.md for test cases and expected behaviour, including
cases where the right answer is to leave the text alone or flag
a problem instead of rewriting.

## Sources and limits

Patterns are drawn from public research and editor guides on AI
writing signs. The meaning lock, drift check, register dial and
formatting preservation ideas were inspired by public docs of
deterministic rule based rewriting tools, including Turnitout,
which process documents in place and protect layout, citations
and code. No code or text was copied from any of them, and this
skill deliberately rejects their detector evasion purpose:
the dial tunes naturalness for a reader, never a checker score,
and no watermark, metadata or authorship hiding is offered. They are heuristics, not proof of how a text was
made. Humans write with dashes, triads and the word crucial.
Models change, signs age, and detectors are unreliable, with
documented false positives for non native writers. This skill
improves writing. It does not certify authorship and does not
promise any detector result.
