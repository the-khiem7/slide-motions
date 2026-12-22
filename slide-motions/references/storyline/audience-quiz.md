# Audience quiz

Read when the person wants a quiz game (Kahoot or a similar multiple-choice platform) for a built deck, or at hand-off when you mention the option. Without the principles below the quiz tends to state facts the talk never taught, its answers land in a public repository, and players guess the answer by its position. Only the Kahoot import limits under "Format" are hard.

## When

- Mention it once at hand-off of a built deck, as a labelled question: "Do you want a multiple-choice quiz for the audience?" Write it on a yes or when asked. A quiz suits a classroom or a bootcamp, not every talk, and one question costs the person nothing.
- Writing it after the deck is built suits the quiz, because it quotes the slides, and a claim changed in a later round leaves a question with a wrong answer.
- Ask for the number of questions and the platform when the person did not say. Defaults: 20 questions, Kahoot.

## Source

These are principles; follow the person's own direction where it differs.

- Taking every fact from the content file (the verified facts list, "Likely misconceptions" and "When to pick" in `references/storyline/outline-words.md`) and adding none the talk does not state keeps the quiz honest. Why: a question on something never taught makes the audience feel tested, not reminded, and an unverified fact in a quiz is an error the whole room memorises.
- Writing each wrong answer from a misconception the content file lists, or from a real neighbouring value (another price, another count), rather than a joke option keeps the question meaningful. Why: a wrong answer nobody would pick teaches nothing and makes the question free. A light joke option is fine when the person wants a playful quiz.
- Naming the slide that teaches each point lets the presenter jump back to it after the answer.

## Format

The file is markdown, in the slide language, questions in the order of the talk. This layout is what `scripts/quiz-check.mjs` reads and exports:

````markdown
# Quiz - <section title>

## Answer key

| Q | 1 | 2 | ... |
|---|---|---|---|
| Correct | A | C | ... |

## Questions

### 1. <question>

- A. <answer> ?
- B. <answer>
- C. <answer>
- D. <answer>

Time: 20 s. Slide: 3. Say after: <one line the presenter says while the answer is on screen>
````

Fixed because the Kahoot import needs it (import limits, not taste):

- Four answers, exactly one marked ?: the spreadsheet template has four answer columns and one correct-answer number.
- Question text up to 120 characters and answer text up to 75, as the Kahoot creator accepts them; the downloadable template states 95 and 60, so text under those imports without being cut.
- Time from the platform's choices: Kahoot offers 5, 10, 20, 30, 60, 90, 120 and 240 seconds; another value is not accepted.

Tips, not requirements:

- 20 s suits most questions and 30 s a question with a calculation or a route table to read.
- Spreading the correct answers over A, B, C and D and shuffling their order stops players learning a pattern and answering by position.
- A "Say after" line that adds the reason, rather than repeating the answer, gives the presenter something to say.

## Where it lives

A suggested place is a `quiz/` folder of its own: `content/<topic>/quiz/<variant>.quiz.md` for a deck of the topic layout, `content/quiz/<name>.quiz.md` for a single deck whose content file is `content/<name>.md`, with its spreadsheet `<variant>.quiz.xlsx` beside it. A folder keeps the quiz apart from the outline the presenter edits, like the speaker script in `content/speaker/`, and one folder rule in `.gitignore` covers every file put there, a renamed one included.

Keep the quiz out of git: the `.gitignore` entry `content/**/quiz/` (`references/deck/repo-layout.md`), confirmed with `git check-ignore -v` on both files. Why: a deck repository is often public, and players who find the answer key before the game make the game worthless. Do not commit the quiz on the agent's own initiative, even where the repository's other work is committed after every step; ask the person first.

## Check and export

```bash
node <skill>/scripts/quiz-check.mjs content/<topic>/quiz/<variant>.quiz.md --xlsx content/<topic>/quiz/<variant>.quiz.xlsx
```

- Run it from the skill folder, not a copy in the deck repository: the quiz is not part of the deck.
- The import limits fail the run: a question without four answers or one marked correct, a question or answer over the limits (`--limits 120,75` by default), and a time the platform does not offer. Reported as advice (`WARN`, exit 0): an answer key table that differs from the marked answers (check it before reading the key aloud), text over the template's 95 and 60 characters, and a letter that holds the correct answer far from an even share (the spread tip above).
- `--xlsx` writes only when nothing fails, in the layout of the Kahoot template: headers on row 8, the first question on row 9, columns A number, B question, C to F answers 1 to 4, G time limit, H the number of the correct answer. The person imports it into a new kahoot through the creator's spreadsheet import.
- Hand over: the file paths, the per-letter count the script prints, and that the import into Kahoot itself was not tried by you.
