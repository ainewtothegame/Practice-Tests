---
name: kids-practice-test-builder
description: Builds evidence-based, mobile-first (Pixel 8 Pro), Family-Link-safe single-file HTML practice tests for kids from a teacher's quiz sheet, updates the repo, verifies GitHub Pages deployment, and delivers clickable links plus a spaced study plan. Use whenever the user shares a teacher quiz sheet, study guide, vocabulary list, or asks to create or customize a practice test in ainewtothegame/Practice-Tests.
---
# Kids Practice Test Builder

Build scientifically backed, phone-friendly, Family-Link-safe, antislop-verified practice tests in `ainewtothegame/Practice-Tests` from any teacher quiz sheet, study guide, or prompt.

**Canonical references:** Read [`DESIGN.md`](../../DESIGN.md) first for visual direction and verified tokens, and inspect [`haileys-volcano-rock-quiz.html`](../../haileys-volcano-rock-quiz.html) as the reference implementation.

---

## 1. Non-Negotiable Constraints (Family Link & GitHub Pages)

1. **Zero external dependencies (Family Link safe):**
   - Each test MUST be **one self-contained `.html` file** with all CSS, JavaScript, and optional diagrams (inline SVG) embedded directly inside the file.
   - **NEVER** include external `<link>` (Google Fonts, CSS), `<script src>`, `<img src>`, CDNs, or `http://`/`https://` URLs. Kids' devices use Google Family Link **"Only allow approved sites"** with only `ainewtothegame.github.io` approved, so any external domain will fail or be blocked.
   - Include `<meta name="robots" content="noindex, nofollow">` and `<meta name="quiz-date" content="YYYY-MM-DDTHH:MM:SSZ">` (set to the current timestamp so `index.html` automatically places newer quizzes at the top).
   - Navigation back to the index uses relative same-origin `href="./"`.
2. **Privacy:** The repository is public (required for free GitHub Pages). Never include full/last names, school names, teacher names, home addresses, or other PII. First names only if requested (e.g., Hailey or Emma).
3. **Clean URLs & Jekyll compatibility:**
   - Save quiz files with **lowercase, hyphenated filenames** (e.g., `math-fractions-quiz.html`), avoiding spaces, apostrophes, and `&` so links never break in text messages.
   - **NEVER** add YAML front matter (`---`) to quiz `.html` files. GitHub Pages uses Jekyll without `.nojekyll`; files without front matter are copied verbatim as `site.static_files` and automatically included in `tests.json` for `index.html`.

---

## 2. Evidence-Based Learning Blueprint

Apply cognitive-science best practices to ensure tests build durable recall and never reinforce wrong answers or anxiety:

1. **Prevent the "Negative Testing Effect" (Roediger & Marsh; Butler & Roediger; Marsh et al.):**
   - Limit multiple-choice questions to **3 or 4 plausible choices** (never 5 or 6).
   - **Always** show immediate explanatory feedback after answering, explicitly stating why the correct answer is right and contrasting why close distractors do not fit.
2. **Defeat the "Illusion of Competence" (Recognition vs. Recall):**
   - Support **two modes** on the setup screen:
     - **Multiple Choice** (default for Day 1), with **"Think first before showing choices"** (stepwise delayed display) enabled by default so kids try recalling before seeing options.
     - **Recall Check** (Days 2 to 3), where the question appears with no choices, the student recalls/says the answer, taps **Reveal Answer**, and self-grades **"I knew it"** vs. **"Practice again"**.
3. **Shuffle & Interleave Every Round (Taylor & Rohrer):**
   - Shuffle **question order** every round while avoiding placing two questions on the same concept/term back-to-back (`shuffleInterleaved`).
   - Shuffle **answer choices** on every render (including retries).
   - Mix confusable concepts and write **2+ distinct question angles per concept** (e.g., real-world scenario, "why?" reasoning, compare/contrast) when building from study guides so students learn ideas rather than memorizing sentence wording.
4. **2-Step Scaffolded Hints (Hinted != Mastered):**
   - Provide `hints: [gentleNudge, strongerClue]` without printing the exact answer verbatim.
   - Using any hint does **not** count toward solo mastery and re-queues the question for another solo attempt.
5. **Metacognitive Calibration ("I guessed"):**
   - After a solo-correct multiple-choice answer, show a subtle **"I guessed. Practice this again"** button. Tapping it rolls back solo credit, marks the item `needsReview: true`, and re-queues it.
6. **In-Round Spaced Re-Queueing with Frustration Cap:**
   - Re-queue missed, hinted, or guessed questions **3 questions later** (`requeueItem` with spacing `3`) rather than immediately back-to-back.
   - Cap retries per sitting at **2 retries** (3 attempts total per question in one round) so kids never get stuck in a frustrating loop; still-tricky items stay saved for their next session.
7. **Low-Stakes & Zero Countdown Timers by Default:**
   - Never add countdown timers, buzzers, or punitive framing unless the user explicitly requests timed fluency practice for a specific sheet.
8. **Dual Coding When Helpful:**
   - For geometry, fractions, science diagrams, maps, or timelines, generate crisp inline `<svg>` visuals inside the HTML file (respecting light/dark CSS tokens and `aria-label` / `aria-hidden`).

---

## 3. Shared `localStorage` Progress & Theme Contract

Every quiz writes device-local progress (wrapped in `try/catch`) so `index.html` and the quiz's **Quick Smart Review** mode stay in sync without servers or accounts:

- **Theme key:** `practice-tests:theme` (`"light"` or `"dark"`), synced between `index.html` and every quiz page on load (`<head>` bootstrap), `pageshow`, `visibilitychange`, `storage`, and live OS `prefers-color-scheme` changes when unset.
- **Progress key:** `practice-tests:v1:<repoPath>` (e.g., `practice-tests:v1:math-fractions-quiz.html`, matching `QUIZ_ID`).
- **Schema:**
  ```json
  {
    "v": 1,
    "lastPracticedAt": 1796680000000,
    "sessionsCompleted": 1,
    "totalQuestions": 20,
    "items": {
      "1": {
        "term": "Concept name",
        "masteredCount": 1,
        "needsReview": false,
        "lastOutcome": "solo",
        "lastSeenAt": 1796680000000
      }
    }
  }
  ```
- `lastOutcome`: `"solo"` | `"hinted"` | `"guessed"` | `"missed"`.
- `needsReview`: `false` ONLY when `lastOutcome === "solo"`; `true` otherwise.
- Provide an inline 2-tap **"Reset saved progress"** control (no `window.confirm` dialogs).

---

## 4. Antislop & Design System Rules (Mandatory for Every New Test)

Before writing any UI, copy, or comments for a new quiz, load `DESIGN.md` and run the `antislop` system (`antislop`, `antislop-ui`, `antislop-layoutmobile`, `antislop-human`, `antislop-copywriting`, `antislop-code`):

- **Direction & Dials (`DESIGN.md`):** Honor `ENERGY 2 / RHYTHM 2 / MOTION 1` and the "Warm Study Index Card" motif (`3px solid var(--accent)` top edge on `.card` focal panels, system serif `<h1>`, flat secondary `.status-card` panels, zero infinite animations).
- **Theme Toggle & Contrast:** Include the synchronous `<head>` theme bootstrap script, `<meta name="theme-color" id="theme-color-meta">`, CSS `color-scheme`, constant-label `Dark mode` switch button (`aria-pressed`, sliding indicator, polite live announcement), and live OS / `pageshow` / `visibilitychange` / `storage` sync persisted under `practice-tests:theme`. Verify all text pairings (`>= 4.5:1`), interactive `--control-border` borders (`>= 3.0:1`), focus rings (`>= 3.0:1`), and dark-mode option letter badges (`--ok-badge-fg: #161412` on `#34d399`, `--bad-badge-fg: #161412` on `#f87171`) with `antislop-human/contrast-check.py` or use the exact verified tokens in `DESIGN.md`.
- **Copywriting & Comments:** Zero em dashes (`U+2014`, `&mdash;`, `\u2014`) anywhere in questions, hints, UI strings, or docs (R-02). Reserve exclamation marks for milestone completions rather than routine feedback. Keep code comments concise and constraint-only (never narrate obvious HTML/CSS/JS).
- **Semantics & Mobile Affordances (Pixel 8 Pro & `320px` to `1440px`):**
  - Base-layer `cursor: pointer` on enabled links/buttons/labels and `cursor: not-allowed` on `:disabled`.
  - Distinct `:hover` and `:active` pressed states, clear `:focus-visible` ring (`3px solid var(--accent); outline-offset: 2px;`), and `min-height: 44px`+ tap targets (`48px`+ on primary buttons/options).
  - Visible `<label>` elements on all form fields, explicit `#empty-card` fallback if `QUESTION_BANK` is empty, sibling landmarks (`<header>`, `<main id="main-content">`, `<footer>` inside `.app`) with a skip link, and sequential headings (`<h1>` -> `<h2>` -> `<h3>`) with zero skipped levels.
  - Honor `@media (prefers-reduced-motion: reduce)` by disabling transitions and `:active` transforms.
  - Insert all question/feedback/user strings via `textContent` (never `innerHTML` with dynamic content).

---

## 5. Workflow: Teacher Quiz Sheet to Live Link

1. **Extract & design questions:** Read the user's uploaded sheet/text/PDF carefully and apply any custom preferences (child's name, custom focus areas, SVG diagrams, etc.). Double-check every answer key, rationale, and zero-em-dash copy.
2. **Build the single-file `.html` quiz:** Put it at the repo root (or subject folder if requested) with a clean hyphenated filename, following `DESIGN.md` and `haileys-volcano-rock-quiz.html` as template and exporting pure helpers when `typeof module !== 'undefined' && module.exports` for Node verification.
3. **Verify locally & run the Antislop Delivery Gate:**
   - Run `rg -n "<link\b|<script[^>]+src=|<img[^>]+src=|https?://" <quiz-file>.html` and confirm **zero matches**.
   - Run `rg -nP "\x{2014}|&mdash;|\\\\u2014" <quiz-file>.html` and confirm **zero matches**.
   - Extract the inline `<script>` and run `node --check` plus Node unit checks confirming all questions have 3 to 4 options including `answer`, 2 non-empty `hints`, `rationale`, and valid helper logic.
   - Verify contrast pairs (if customized from `DESIGN.md`) via `contrast-check.py`.
   - Run an interactive browser click-through (using the `browser` subagent when available) covering controls, theme toggle, keyboard navigation, and mobile/desktop widths, and complete the full 4-block **antislop Delivery Gate** report.
4. **Publish via Git & GitHub Pages:**
   - Create a branch, commit atomically, push, open a PR, and merge to `main` (or hand the PR link to the user if merging to `main` is restricted).
   - Check `gh api repos/ainewtothegame/Practice-Tests/pages/builds/latest` until `status === "built"` (`error.message === null`).
   - Verify live HTTP 200 via `curl` for `https://ainewtothegame.github.io/Practice-Tests/<quiz-file>.html` and confirm `tests.json` includes the new file.
5. **Deliver to the user:**
   - Share the **direct test link** (ready to copy/text to Hailey or Emma) and the **home page link** (`https://ainewtothegame.github.io/Practice-Tests/`).
   - Include the antislop Delivery Gate summary and a brief, tailored **3-Session Spaced Study Plan** (e.g., Day 1: Full Quiz in Think First MC; Days 2 to 3: Quick Smart Review; Night before: Recall Check mode).
