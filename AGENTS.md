# Repository Instructions for Practice-Tests

When creating, updating, or reviewing any practice test in this repository, read and follow the complete skill specification in:

- [`skills/kids-practice-test-builder/SKILL.md`](skills/kids-practice-test-builder/SKILL.md)

Use [`haileys-volcano-rock-quiz.html`](haileys-volcano-rock-quiz.html) as the canonical reference implementation.

## Non-Negotiable Rules Summary

1. **Family Link single-file rule:** Every quiz must be a single self-contained `.html` file with **zero external URLs** (`<link>`, `<script src>`, `<img src>`, Google Fonts, or CDNs are strictly forbidden) and include `<meta name="robots" content="noindex, nofollow">`.
2. **Jekyll compatibility:** Never add YAML front matter (`---`) to quiz `.html` files—Jekyll automatically serves them verbatim and includes them in `tests.json` for `index.html`.
3. **Text-message-safe filenames:** Use lowercase hyphenated names like `math-fractions-quiz.html` (no spaces, apostrophes, or `&`).
4. **Evidence-based learning defaults:** Include 3–4 plausible choices, explanatory feedback, Stepwise "Think First" MCQ + Recall Check mode, 2-step scaffolded hints (`hinted !== mastered`), an **"I guessed"** toggle, shuffled interleaved ordering, spaced in-round re-queuing (3 items later, max 2 retries), no countdown timers by default, and device-local `localStorage` tracking under `practice-tests:v1:<filename>`.
5. **Privacy:** This repository is public—never include last names, school names, teacher names, or other personal information.
