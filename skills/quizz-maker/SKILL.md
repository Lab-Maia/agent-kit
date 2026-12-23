---
name: quizz-maker
description: Build a tricky multiple-choice revision quiz from course material, with per-option explanations and rounds that replay only the wrong answers until none are left. Use when asked for a quiz, QCM, practice test or exam drill on a course.
---
## Gather
1. Read the course material first (slides, cheat sheet, labs, past quiz questions) and use its definitions and wording. Ask for it if missing.
2. Ask: number of questions (default 50+), language, and themes to stress.
3. Keep past exam or class quiz questions as-is (tag their source), then add variants that test the same notion from another angle.

## Write each question
- One notion per question, tagged with a theme.
- Mix kinds: definitions (vocabulary), true/false on absolute claims ("always", "never", "all"), concrete cases (code, formulas, examples to judge), formalisation (pick the right statement), pairs of inverse statements.
- Distractors are plausible: the neighbouring concept, the inverted direction, the right idea with one wrong detail, the classic student confusion. No joke options.
- The correct answer must not stand out: similar length and tone for all options; after writing, check that the correct option is the strictly longest in under ~20% of questions and rewrite until it is.
- Multiple correct answers are allowed; say so on the question, like the course's own quizzes.
- Every option carries a one-line "why": why it works, or exactly why it fails. Plus a one-line synthesis that states the rule to remember.
- Verify every factual or code claim with a tool (compile, run, cite the slide). Drop or fix anything not verified.

## Build the quiz
- One self-contained page: question, options in random order, Validate, Next; keyboard shortcuts.
- Right answer: short verdict, explanation on demand. Wrong answer: correct option(s) marked, every option's "why", and the synthesis.
- End of a round: score, errors by theme, and "Replay the N errors". The next round contains only those questions, reshuffled; repeat until 0 errors. Keep round history.
- Save progress locally (try/catch) so a reload resumes the round.
- Test the round loop end to end before delivering (e.g. answer some wrong, then replay).

## Deliver
- Short message: number of questions per theme, what was verified, any claim kept from the course that differs from the tool's behaviour (flag it inside the explanation too).
