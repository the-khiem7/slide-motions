# Word outline and content file

Read after the person picked an angle (`references/storyline/discover.md`), and before writing or reviewing a content file: it runs the word outline, its revision rounds, and fixes the sections the build reads.

## The word outline

One row per slide, in the content file section "Word outline".

| Column | Holds |
|---|---|
| Slide | Number, in talk order |
| Beat | The arc beat this slide serves (from the angle) |
| Title | One full sentence that states the slide's claim |
| Points | At most three supporting points, a few words each |
| Evidence | The figure, source, diagram or demo that proves the claim |
| Time | Speaking minutes |

- **Titles are claims, not topics.** "Peering connects two VPCs but never passes traffic through a third" is a title; "VPC Peering" is a topic. A title that could head a slide in any deck on the subject is a topic: rewrite it. Why: the audience keeps the title, and a topic tells them nothing to keep.
- **Read the titles alone, in order.** They must tell the whole talk. A gap or a jump there is a gap in the talk, whatever the slides hold.
- One message per slide. A slide with two claims becomes two slides.
- A side explanation is its own main-line slide next to the slide it explains (`SKILL.md`, every slide on the main line).
- Speaking time per slide comes from the talk duration. A slide planned for more than about two minutes of speaking is split, or gets fragments and motion in the visual outline, so it does not stand still on screen.

## Revision rounds

The outline is revised until the person accepts it, in numbered rounds.

- Round 1 is the first full outline. Each later round shows only what changed, as a table: slide, before, after, and the feedback that caused it.
- Ask for feedback as labelled questions grouped by part of the talk, not one open question about the whole outline.
- Keep a one-line entry per round in the content file section "Outline rounds", and mark the accepted round. A change after acceptance opens a new round.
- Gate: the person accepts the outline in so many words. Do not start the visual outline before that.

## Content file

One file per deck, `content/<topic>/<variant>.md`, written in the script language. Sections in this order:

| Section | Holds | Written in phase |
|---|---|---|
| Header table | Event, audience, talk duration, slide count, the accepted outline round | Discover, updated after each round |
| Discovery | Intake answers, verified facts, misconceptions, scenarios | Discover |
| Angle | The chosen angle, the rejected ones with the person's reason | Discover |
| Key messages | One sentence, then the three or so points the audience keeps | Word outline |
| Audience rules | Each technical term with its everyday name, words left out | Word outline |
| Word outline | The table above | Word outline |
| Outline rounds | One line per round, the accepted round marked | Word outline |
| Metaphor table | One metaphor carried through the talk, concept to image | Visual outline |
| Visual outline | The table in `references/storyline/outline-visual.md` | Visual outline |
| Build guideline | Style or named theme, colours with a meaning, figures reused across slides | Visual outline |
| Script | Not a section of this file: it lives in its own file, see "Speaker script" below | After the storyboard is approved |
| Verified figures | Each number, its result, and a source link with a text fragment that lands on the passage | Discover, completed before the build |

## Speaker script

The script a presenter speaks from lives in its own file, `content/speaker/script.<lang>.md` in a repository of one deck or `content/<topic>/speaker/<variant>.<lang>.md` in a repository of several, one `## Slide <N> - <title>` section per slide, never inside the content file that holds the agenda: the presenter reads it apart from the outline, and one file per language keeps a translation from touching the other. The build copies the script text of the language of the deck into the island `notes`.

- Never stage or commit a speaker script on the agent's own initiative, and never add it to a commit that the person approved for other files. Ask the person for approval of that file specifically, every time, even when the run commits without asking: commit everything else and leave the script out. Why: a script is written for the presenter, and once in git history it reaches every clone and remote, where it cannot be taken back.
- When the person wants a script out of git, add its own line to `.gitignore` (for example `/content/speaker/script.vi.md`) and run `git check-ignore -v` on it. A rule that ignores the folder name alone matches every folder of that name anywhere, so anchor it.

- Verify every number before the build and cite its source small at the slide foot. A figure the content marks unverified is built as a visibly labelled placeholder, never an invented value.
- A content file the person brings (Review stage) is checked against these sections; a missing word outline or visual outline is run as its phase, with its gate, before the build.
