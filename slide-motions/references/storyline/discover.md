# Discover the topic

Read when the person brings an idea, a one-line topic or only a tech stack: it turns that into a chosen story angle before any outline is written. The phases after it are `references/storyline/outline-words.md` and `references/storyline/outline-visual.md`; nothing is built until all three are approved.

## Why angles come first

A one-line topic admits many talks. An outline written straight from it takes one direction the person never chose, and every revision round then edits the wrong talk. Picking the angle first costs one round and saves the rest.

## 1. Intake

Ask as labelled questions, each with a recommended default.

| Ask | Why it matters |
|---|---|
| Slide language and script language | They may differ. The slide language picks the font: Vietnamese needs a family that ships the `vietnamese` subset (Be Vietnam Pro, faces split by `unicode-range`), or the diacritics fall back to another face |
| Talk duration | Sets the slide count and the script length. It is not the timeline length: a 25-minute talk ran on a 208 s composition, because `data-duration` is the length of a slide's entrance and hold, not speaking time |
| Number of speakers | Prefix each slide's notes with `[Speaker N]`; nothing else changes |
| Audience level | Sets the vocabulary rules: how many terms need an everyday name, which words stay out of the talk |
| What the audience has already done | Hands-on experience decides where the talk starts; repeating a lab they did loses them in minute two |
| Event, theme of the day, the other sessions | The talk must fit the day's theme and not repeat a neighbour session |
| The one change in the audience after the talk | What they should be able to decide, do or explain; the angle and the closing slide are judged against it |
| The presenter's own stories | A real incident, a migration they ran, a bill that surprised them; a lived story beats an invented example and becomes the spine of the talk |
| Demo or no demo | A live demo needs its own slot, a fallback recording and a slide that frames it |

## 2. Research

Before proposing angles, collect what the angles stand on. Write it into the content file section "Discovery" (`references/storyline/outline-words.md`).

- Facts the talk will state: limits, quotas, prices, behaviours. Each from the vendor's own documentation, with a link carrying a text fragment that lands on the passage. A remembered value is not a fact; mark it unverified until checked.
- Misconceptions the audience is likely to hold, and the evidence that corrects each: a corrected belief is the strongest moment of a technical talk.
- Two to four real scenarios where the topic decides an outcome (cost, outage, scale, security), preferably from the presenter's stories.
- Where the topic sits against its alternatives: when the audience should pick it, and when they should not.

## 3. Angles

Propose two or three angles, never one. Present them as a table, then one labelled question to pick, merge or redirect, with a recommendation.

| Field | Holds |
|---|---|
| Working title | The section title the audience reads, as a claim or a question, not the tech stack name |
| Promise | One sentence: what the audience leaves with |
| Arc | The beats in order, from the patterns below |
| Opening hook | The first 30 seconds: a number, a story, a broken diagram, a question |
| Closing takeaway | The last slide's message, tied to the promise |
| Metaphor | One image carried through the talk |
| Leaves out | What this angle drops, so the person sees the cost |
| Fit | How it serves the day's theme and the audience's level |

| Arc pattern | Fits when |
|---|---|
| Problem, failed simple fix, scale pain, right tool | A tool exists because the obvious approach breaks at scale |
| Before and after | One organisation's change tells the story, with numbers on both sides |
| Myth and correction | The audience holds a wrong belief the evidence overturns |
| Journey or case study | A real project carries the concepts in the order they were met |
| Decision guide | The audience must choose between options; the talk ends in a decision table |

- Every angle answers the intake item "the one change in the audience after the talk"; an angle that cannot is dropped before it is shown.
- Record the chosen angle and the rejected ones, each with the person's reason, in the content file section "Angle". A rejected angle not written down is proposed again in the next session.
- Gate: the person picks or merges an angle. Do not start the word outline before that answer.
