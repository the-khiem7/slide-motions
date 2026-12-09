# Content file

Read before writing or reviewing a content file: it fixes the sections the build reads.

One file per deck, `content/<topic>/<variant>.md`, written in the script language.

| Section | Holds |
|---|---|
| Header table | Audience, talk duration, slide count |
| Key messages | One sentence, then the three or so points the audience keeps |
| Audience rules | Each technical term with its everyday name, words left out |
| Metaphor table | One metaphor carried through the talk, concept to image |
| Content TOC | Slide, part, title, duration, visual and motion idea |
| Build guideline | Style, colours with a meaning, figures reused across slides, motion |
| Script | One `### Slide <N> - <title>` section per slide; the build reads these into the island `notes` |
| Verified figures | Each number, its result, and a source link with a text fragment that lands on the passage |

- Verify every number before the build and cite its source small at the slide foot. A figure the content marks unverified is built as a visibly labelled placeholder, never an invented value.
- A side explanation is its own main-line slide next to the slide it explains (`SKILL.md`, every slide on the main line).
