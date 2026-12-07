---
name: kids-practice-test-builder
description: Builds evidence-based, mobile-first (Pixel 8 Pro), Family-Link-safe single-file HTML practice tests for kids from a teacher's quiz sheet, updates the repo, verifies GitHub Pages deployment, and delivers clickable links plus a spaced study plan. Use whenever the user shares a teacher quiz sheet, study guide, vocabulary list, or asks to create or customize a practice test in ainewtothegame/Practice-Tests.
---
# Kids Practice Test Builder

Build scientifically backed, phone-friendly, Family-Link-safe practice tests in `ainewtothegame/Practice-Tests` from any teacher quiz sheet, study guide, or prompt.

**Canonical reference implementation:** `haileys-volcano-rock-quiz.html` (inspect it before creating a new test so styling, interaction flow, and storage match).

---

## 1. Non-Negotiable Constraints (Family Link & GitHub Pages)

1. **Zero external dependencies (Family Link safe):**
   - Each test MUST be **one self-contained `.html` file** with all CSS, JavaScript, and optional diagrams (inline SVG) embedded directly inside the file.
   - **NEVER** include external `<link>` (Google Fonts, CSS), `<script src>`, `<img src>`, CDNs, or `http://`/`https://` URLs. Kids' devices use Google Family Link **"Only allow approved sites"** with only `ainewtothegame.github.io` approved—any external domain will fail or be blocked.
   - Include `<meta name="robots" content="noindex, nofollow">`.
   - Navigation back to the index uses relative same-origin `href="./"`.
2. **Privacy:** The repository is public (required for free GitHub Pages). Never include full/last names, school names, teacher names, home addresses, or other PII. First names only if requested (e.g., Hailey or Emma).
3. **Clean URLs & Jekyll compatibility:**
   - Save quiz files with **lowercase, hyphenated filenames** (e.g., `math-fractions-quiz.html`), avoiding spaces, apostrophes, and `&` so links never break in text messages.
   - **NEVER** add YAML front matter (`---`) to quiz `.html` files. GitHub Pages uses Jekyll without `.nojekyll`; files without front matter are copied verbatim as `site.static_files` and automatically included in `tests.json` for `index.html`.

---

## 2. Evidence-Based Learning Blueprint

Apply cognitive-science best practices to ensure tests build durable recall and never reinforce wrong answers or anxiety:

1. **Prevent the "Negative Testing Effect" (Roediger & Marsh; Butler & Roediger; Marsh et al.):**
   - Limit multiple-choice questions to **3–4 plausible choices** (never 5–6).
   - **Always** show immediate explanatory feedback after answering, explicitly stating why the correct answer is right and contrasting why close distractors do not fit.
2. **Defeat the "Illusion of Competence" (Recognition vs. Recall):**
   - Support **two modes** on the setup screen:
     - **Multiple Choice** (default for Day 1), with **"Think first before showing choices"** (stepwise delayed display) enabled by default so kids try recalling before seeing options.
     - **Recall Check** (Days 2–3), where the question appears with no choices, the student recalls/says the answer, taps **Reveal Answer**, and self-grades **"I knew it!"** vs. **"Practice again"**.
3. **Shuffle & Interleave Every Round (Taylor & Rohrer):**
   - Shuffle **question order** every round while avoiding placing two questions on the same concept/term back-to-back (`shuffleInterleaved`).
   - Shuffle **answer choices** on every render (including retries).
   - Mix confusable concepts and write **2+ distinct question angles per concept** (e.g., real-world scenario, "why?" reasoning, compare/contrast) when building from study guides so students learn ideas rather than memorizing sentence wording.
4. **2-Step Scaffolded Hints (Hinted ≠ Mastered):**
   - Provide `hints: [gentleNudge, strongerClue]` without printing the exact answer verbatim.
   - Using any hint does **not** count toward solo mastery and re-queues the question for another solo attempt.
5. **Metacognitive Calibration ("I guessed"):**
   - After a solo-correct multiple-choice answer, show a subtle **"I guessed — practice this again"** button. Tapping it rolls back solo credit, marks the item `needsReview: true`, and re-queues it.
6. **In-Round Spaced Re-Queueing with Frustration Cap:**
   - Re-queue missed, hinted, or guessed questions **3 questions later** (`requeueItem` with spacing `3`) rather than immediately back-to-back.
   - Cap retries per sitting at **2 retries** (3 attempts total per question in one round) so kids never get stuck in a frustrating loop; still-tricky items stay saved for their next session.
7. **Low-Stakes & Zero Countdown Timers by Default:**
   - Never add countdown timers, buzzers, or punitive framing unless the user explicitly requests timed fluency practice for a specific sheet.
8. **Dual Coding When Helpful:**
   - For geometry, fractions, science diagrams, maps, or timelines, generate crisp inline `<svg>` visuals inside the HTML file (respecting light/dark CSS tokens and `aria-label` / `aria-hidden`).

---

## 3. Shared `localStorage` Progress Contract

Every quiz writes device-local progress (wrapped in `try/catch`) so `index.html` and the quiz's **Quick Smart Review** mode stay in sync without servers or accounts:

- **Key:** `practice-tests:v1:<repoPath>` (e.g., `practice-tests:v1:math-fractions-quiz.html`, matching `QUIZ_ID`).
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

## 4. Mobile-First UI & Accessibility Contract (Pixel 8 Pro & All Screens)

- Match the warm stone/amber token palette and `@media (prefers-color-scheme: dark)` rules in `haileys-volcano-rock-quiz.html` (including `--accent-fg: #ffffff` in light mode and `--accent-fg: #1c1917` in dark mode for WCAG AA contrast on amber buttons).
- Single-column layout (`max-width: 680px`), `overflow-x: hidden`, zero horizontal scrolling from `320px` to `1440px` (tested mentally for Pixel 8 Pro ~412px CSS width).
- Every interactive button/link/toggle has `min-height: 48px`, `touch-action: manipulation`, and clear `:focus-visible` outline (`3px solid var(--accent); outline-offset: 2px;`).
- Insert all question/feedback/user strings via `textContent` (never `innerHTML` with dynamic content).

---

## 5. Workflow: Teacher Quiz Sheet → Live Link

1. **Extract & design questions:** Read the user's uploaded sheet/text/PDF carefully and apply any custom preferences (child's name, custom focus areas, SVG diagrams, etc.). Double-check every answer key and rationale for accuracy.
2. **Build the single-file `.html` quiz:** Put it at the repo root (or subject folder if requested) with a clean hyphenated filename, following `haileys-volcano-rock-quiz.html` as template and exporting pure helpers when `typeof module !== 'undefined' && module.exports` for Node verification.
3. **Verify locally before committing:**
   - Run `rg -n "<link\b|<script[^>]+src=|<img[^>]+src=|https?://" <quiz-file>.html` and confirm **zero matches**.
   - Extract the inline `<script>` and run `node --check` plus Node unit checks confirming all questions have 3–4 options including `answer`, 2 non-empty `hints`, `rationale`, and valid helper logic.
4. **Publish via Git & GitHub Pages:**
   - Create a branch, commit atomically, push, open a PR, and merge to `main` (or hand the PR link to the user if merging to `main` is restricted).
   - Check `gh api repos/ainewtothegame/Practice-Tests/pages/builds/latest` until `status === "built"` (`error.message === null`).
   - Verify live HTTP 200 via `curl` for `https://ainewtothegame.github.io/Practice-Tests/<quiz-file>.html` and confirm `tests.json` includes the new file.
5. **Deliver to the user:**
   - Share the **direct test link** (ready to copy/text to Hailey or Emma) and the **home page link** (`https://ainewtothegame.github.io/Practice-Tests/`).
   - Include a brief, tailored **3-Session Spaced Study Plan** (e.g., Day 1: Full Quiz in Think First MC → Day 2–3: Quick Smart Review → Night before: Recall Check mode).
