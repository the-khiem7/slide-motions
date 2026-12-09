# Discover the topic

Read before writing any content file: it asks the intake questions that the content file and the build depend on.

## Intake

Ask as labelled questions before writing the content file, each with a recommended default.

| Ask | Why it matters |
|---|---|
| Slide language and script language | They may differ. The slide language picks the font: Vietnamese needs a family that ships the `vietnamese` subset (Be Vietnam Pro, faces split by `unicode-range`), or the diacritics fall back to another face |
| Talk duration | Sets the slide count and the script length. It is not the timeline length: a 25-minute talk ran on a 208 s composition, because `data-duration` is the length of a slide's entrance and hold, not speaking time |
| Number of speakers | Prefix each slide's notes with `[Speaker N]`; nothing else changes |
| Audience level | Sets the vocabulary rules: how many terms need an everyday name, which words stay out of the talk |
