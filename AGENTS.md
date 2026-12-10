# Repository Instructions for Practice-Tests

When creating, updating, or reviewing any practice test or UI file in this repository, read and follow:

1. [`DESIGN.md`](DESIGN.md) for visual direction, verified WCAG AA color tokens, typography, radii, shadows, and `ENERGY 2 / RHYTHM 2 / MOTION 1` dials.
2. [`skills/kids-practice-test-builder/SKILL.md`](skills/kids-practice-test-builder/SKILL.md) for evidence-based learning rules, Family Link constraints, and the publishing workflow.
3. The **`antislop`** skill suite (`antislop`, `antislop-ui`, `antislop-layoutmobile`, `antislop-human`, `antislop-copywriting`, `antislop-code`) as the mandatory quality filter and Delivery Gate for every UI, copy, and code-comment change.

Use [`haileys-volcano-rock-quiz.html`](haileys-volcano-rock-quiz.html) as the canonical reference implementation.

## Non-Negotiable Rules Summary

1. **Family Link single-file rule:** Every quiz must be a single self-contained `.html` file with **zero external URLs** (`<link>`, `<script src>`, `<img src>`, Google Fonts, or CDNs are strictly forbidden) and include `<meta name="robots" content="noindex, nofollow">`.
2. **Jekyll compatibility:** Never add YAML front matter (`---`) to quiz `.html` files. Jekyll automatically copies them verbatim and includes them in `tests.json` for `index.html`.
3. **Text-message-safe filenames:** Use lowercase hyphenated names like `math-fractions-quiz.html` (no spaces, apostrophes, or `&`).
4. **Evidence-based learning defaults:** Include 3 to 4 plausible choices, explanatory feedback, Stepwise "Think First" MCQ + Recall Check mode, 2-step scaffolded hints (`hinted !== mastered`), an **"I guessed. Practice this again"** button, shuffled interleaved ordering, spaced in-round re-queuing (3 items later, max 2 retries), no countdown timers by default, and device-local `localStorage` tracking under `practice-tests:v1:<filename>`.
5. **Antislop & WCAG AA defaults:** Zero em dashes (R-02), natural copy without exclamation stacking, constraint-only comments, verified WCAG AA contrast in both light and dark modes (including a working theme toggle persisted to `practice-tests:theme`), `>= 44px` tap targets, base-layer pointer/not-allowed cursors, `:active` states, `prefers-reduced-motion` handling, sibling landmarks (`<header>`, `<main>`, `<footer>`), no skipped heading levels, and a clean antislop Delivery Gate report before finishing.
6. **Privacy:** This repository is public. Never include last names, school names, teacher names, or other personal information.
