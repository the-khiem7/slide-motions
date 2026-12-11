# Audience quiz

Read when the person wants a quiz game (Kahoot or a similar multiple-choice platform) for a built deck, or at hand-off when you ask whether they want one. Without these rules the quiz states facts the talk never taught, its answers land in a public repository, and players guess the answer by its position.

## When

- Offer it once at hand-off of a built deck, as a labelled question: "Do you want a multiple-choice quiz for the audience?" Write it only on a yes or when asked. Why: a quiz suits a classroom or a bootcamp, not every talk, and one question costs the person nothing.
- Write it after the word outline is accepted and the deck is built, never before: the quiz quotes the slides, and a claim changed in a later round leaves a question with a wrong answer.
- Ask for the number of questions and the platform when the person did not say. Default: 20 questions, Kahoot.

## Source

- Take every fact from the content file: the verified facts list, "Likely misconceptions" and "When to pick" (`references/storyline/outline-words.md`). Add no fact the talk does not state. Why: a question on something never taught makes the audience feel tested, not reminded, and an unverified fact in a quiz is an error the whole room memorises.
- Write each wrong answer from a misconception the content file lists, or from a real neighbouring value (another price, another count), never from a joke option. Why: a wrong answer nobody would pick teaches nothing and makes the question free.
- Name the slide that teaches each point, so the presenter can jump back to it after the answer.

## Format

The file is markdown, in the slide language, questions in the order of the talk:

````markdown
# Quiz - <section title>

## Answer key

| Q | 1 | 2 | ... |
|---|---|---|---|
| Correct | A | C | ... |

## Questions

### 1. <question>

- A. <answer> ✅
- B. <answer>
- C. <answer>
- D. <answer>

Time: 20 s. Slide: 3. Say after: <one line the presenter says while the answer is on screen>
````

- Four answers, exactly one marked ✅.
- Time from the platform's choices: Kahoot offers 5, 10, 20, 30, 60, 90, 120 and 240 seconds. Use 20 s by default and 30 s for a question with a calculation or a route table to read.
- Kahoot limits: question 120 characters, answer 75. The downloadable Kahoot spreadsheet template states 95 and 60; keep under those when the file will be imported, so nothing is cut.
- Spread the correct answers evenly over A, B, C and D, and shuffle their order. Why: players learn a pattern in a few rounds and answer by position.
- "Say after" is one sentence that adds the reason, not a repeat of the answer.

## Where it lives

- A `quiz/` folder of its own: `content/<topic>/quiz/<variant>.quiz.md` for a deck of the topic layout, `content/quiz/<name>.quiz.md` for a single deck whose content file is `content/<name>.md`, and its spreadsheet `<variant>.quiz.xlsx` beside it in the same folder. Why: the quiz is not part of the content file, like the speaker script in `content/speaker/`; a folder of its own keeps it apart from the outline the presenter edits, and one folder rule in `.gitignore` covers every file put there, a renamed one included.
- Everything in it stays out of git: the `.gitignore` entry `content/**/quiz/` (`references/deck/repo-layout.md`); confirm with `git check-ignore -v` on both files. Why: a deck repository is often public, and players who find the answer key before the game make the game worthless. Never commit the quiz, even where the repository's other work is committed after every step.

## Check and export

```bash
node <skill>/scripts/quiz-check.mjs content/<topic>/quiz/<variant>.quiz.md --xlsx content/<topic>/quiz/<variant>.quiz.xlsx
```

- Run it from the skill folder, not a copy in the deck repository: the quiz is not part of the deck.
- FAIL findings: a question without four answers or one marked correct, a question or answer over the limits (`--limits 120,75` by default), a time the platform does not offer, an answer key table that differs from the marked answers, and a letter that holds the correct answer more than one time above or below an even share. WARN: text over the template's 95 and 60 characters.
- `--xlsx` writes only when nothing fails, in the layout of the Kahoot template: headers on row 8, the first question on row 9, columns A number, B question, C to F answers 1 to 4, G time limit, H the number of the correct answer. The person imports it into a new kahoot through the creator's spreadsheet import.
- Hand over: the file paths, the per-letter count the script prints, and that the import into Kahoot itself was not tried by you.
