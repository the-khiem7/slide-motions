# Word outline and content file

Read when the person needs a word outline, or before writing or reviewing a content file: it describes the word outline, revision rounds, a suggested content file shape and the speaker script. A person who brings a content file or a finished outline skips what they already have. Discovery of an angle is `references/storyline/discover.md`.

## The word outline

One row per slide, in the content file section "Word outline". The columns are suggested; use the ones that help the person judge the outline.

| Column | Holds |
|---|---|
| Slide | Number, in talk order |
| Beat | The arc beat this slide serves (from the angle) |
| Title | The slide's title, ideally one sentence that states its claim |
| Points | Supporting points, a few words each (three or fewer usually read well) |
| Evidence | The figure, source, diagram or demo that proves the claim |
| Time | Speaking minutes |

- **Titles that state a claim usually help.** "Peering connects two VPCs but never passes traffic through a third" is a claim; "VPC Peering" is a topic. A title that could head a slide in any deck on the subject tells the audience nothing to keep, so rewrite it when the slide argues something. An opener, an agenda or a section divider can be a plain topic.
- **Reading the titles alone, in order, shows the talk.** A gap or a jump there is a gap in the talk, whatever the slides hold.
- One message per slide reads best; a slide with two claims can become two slides.
- A side explanation can be its own main-line slide next to the slide it explains (`SKILL.md`, every slide on the main line).
- Speaking time per slide comes from the talk duration. A slide planned for a long stretch of speaking (worked on one deck: more than about two minutes) can be split, or given fragments and motion in the visual outline, so it does not stand still on screen. Skip this where a still slide is the point.

## Revision rounds

The outline can be revised in rounds until the person is happy with it, without ceremony.

- A first full outline, then each later round showing only what changed (slide, before, after, and the feedback that caused it) keeps the review short.
- Labelled questions grouped by part of the talk draw better feedback than one open question about the whole outline.
- A one-line entry per round in the content file section "Outline rounds", with the accepted round marked, records where the outline stands; a change after acceptance can open a new round.
- Principle: the person's agreement before the visual outline avoids rebuilding slides around a claim they then change. Follow their say where they have already approved or told you to go on.

## Content file

One file per deck, `content/<topic>/<variant>.md`, written in the script language. The shape below is suggested; a content file the person brings is accepted as it is, and only what the build or the person needs from it is asked for.

| Section | Holds | Usually written in phase |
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
| Script | Not a section of this file: it lives in its own file, see "Speaker script" below | After the storyboard, or when the person asks |
| Verified figures | Each number, its result, and a source link with a text fragment that lands on the passage | Discover, completed before the build |

## Speaker script

The script a presenter speaks from lives in its own file, `content/speaker/script.<lang>.md` in a repository of one deck or `content/<topic>/speaker/<variant>.<lang>.md` in a repository of several, one `## Slide <N> - <title>` section per slide, never inside the content file that holds the agenda: the generator reads that path, the presenter reads the script apart from the outline, and one file per language keeps a translation from touching the other. The build copies the script text of the language of the deck into the island `notes`.

- Never stage or commit a speaker script on the agent's own initiative, and never add it to a commit that the person approved for other files. Ask the person for approval of that file specifically, every time, even when the run commits without asking: commit everything else and leave the script out. Why: a script is written for the presenter, and once in git history it reaches every clone and remote, where it cannot be taken back.
- When the person wants a script out of git, add its own line to `.gitignore` (for example `/content/speaker/script.vi.md`) and run `git check-ignore -v` on it. A rule that ignores the folder name alone matches every folder of that name anywhere, so anchor it.

## Numbers and sources

- Never invent a number or a source. A figure the content marks unverified is built as a visibly labelled placeholder, not an invented value, because a made-up number in front of an audience is repeated as fact.
- Verifying figures against the vendor's documentation before the build, and citing the source small at the slide foot, helps where the number carries the claim; a decorative or well-known figure needs less.
- A content file the person brings can be read against the suggested sections; a missing word outline or visual outline can be offered as a phase before the build, and the person decides.
