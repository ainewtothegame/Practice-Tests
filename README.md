# Practice Tests

Clickable, evidence-based HTML practice tests hosted automatically via GitHub Pages.

## Live Links

- **All Practice Tests (Home Page with Open, Copy Link & Spaced-Review badges):**
  <https://ainewtothegame.github.io/Practice-Tests/>
- **Hailey's Volcano & Rock Quiz (Direct Link):**
  <https://ainewtothegame.github.io/Practice-Tests/haileys-volcano-rock-quiz.html>

---

## How the Quizzes Support Real Learning

Each quiz is built around cognitive-science research for school-aged learners:
- **Think First (Stepwise Multiple Choice) + Recall Check mode:** Kids try recalling the answer before seeing choices, or test pure memory with zero choices.
- **Immediate explanations + 2-step hints:** Every answer explains *why* so kids don't memorize wrong lures.
- **Honest mastery tracking:** Missed, hinted, and **"I guessed"** questions quietly come back a few questions later until retrieved solo (capped at 2 retries per sitting to avoid frustration).
- **Recommended 3-Session Routine:**
  1. **Day 1:** Full Quiz in *Multiple Choice (Think First)* mode (~8 min).
  2. **Days 2 to 3:** Tap **Quick Smart Review** to practice only tricky items (~3 min).
  3. **Night before test:** Run **Recall Check** mode to confirm memory without choices.

All review progress and light/dark theme preferences are stored **locally on each child's phone** (`localStorage`), with no accounts, no tracking, and nothing leaving the device.

---

## How to Upload & Share a New Test (3 Steps)

1. **Name your file cleanly (important for text messages):**
   Use lowercase letters and hyphens, like `math-fractions-quiz.html` or `spelling-week-4.html`. Avoid spaces, apostrophes (`'`), and `&`, which often break clickable links in SMS/iMessage.
   > **Tip for Family Link:** Keep each test as a **single self-contained `.html` file** (no external Google Fonts, CDN scripts, or external image URLs) so nothing gets blocked on a child's restricted device.

2. **Upload it to GitHub:**
   - Open this repository on GitHub and click **Add file → Upload files**.
   - Drag and drop your `.html` file.
   - Click **Commit changes**.

3. **Wait ~1 minute, then send the link:**
   - Open <https://ainewtothegame.github.io/Practice-Tests/> (tap **Refresh** if needed) and click **Copy Link** next to the new test, **or** build the direct link directly:
     ```text
     https://ainewtothegame.github.io/Practice-Tests/<filename>.html
     ```
   - Text or send that link to your kids so clicking it opens the interactive test right in their browser.

---

## Reusable Quiz Blueprint, Design System & AI Skill

This repository includes the full quiz-creation blueprint, design system, and quality rules so any AI coding assistant can build matching tests from a teacher's quiz sheet, even when you aren't on your main laptop:
- [`DESIGN.md`](DESIGN.md): Visual direction, verified WCAG AA palette, typography, radii, and `ENERGY 2 / RHYTHM 2 / MOTION 1` dials.
- [`AGENTS.md`](AGENTS.md): Repo-level rules automatically read by AI coding tools (routing to `DESIGN.md`, the quiz skill, and `antislop`).
- [`skills/kids-practice-test-builder/SKILL.md`](skills/kids-practice-test-builder/SKILL.md): Complete step-by-step skill covering learning science, Pixel 8 Pro mobile layout, Family Link single-file safety, `localStorage` schema, `antislop` Delivery Gate checks, and GitHub Pages publishing.

---

## Google Family Link Setup (One-Time for Hailey & Emma)

If a child's device is set to **Only allow approved sites** in Google Family Link, you only need to approve **one website** once per child, and every current and future test in this repo will work automatically:

1. Open the **Google Family Link** app on your phone (or visit `families.google.com`).
2. Select your child's profile (**Hailey**, then repeat for **Emma**).
3. Go to **Controls → Google Chrome and Web** *(on some versions: **Controls → Content restrictions → Google Chrome**)*.
4. Confirm it is set to **Only allow approved sites**.
5. Tap **Manage sites → Approved sites → Add a website**.
6. Add this exact address:
   ```text
   ainewtothegame.github.io
   ```
   > **Important:** Add **`ainewtothegame.github.io`**, and do **not** add `github.io` or `github.com`. That way your kids can **only** open your practice tests and cannot browse GitHub or anyone else's site.

### Troubleshooting on Kids' Devices
- **Give it a few minutes to sync** after adding `ainewtothegame.github.io` (or tap the link on their device, choose **Ask your parent**, and approve it immediately).
- **Open in Chrome:** Make sure the link opens in Google Chrome (Family Link's approved-sites list enforces Chrome rules; other unapproved browsers may be blocked).
- **Optional shortcut:** Open <https://ainewtothegame.github.io/Practice-Tests/> in Chrome on their device and tap **⋮ → Add to Home screen** so they always have a 1-tap icon for all their practice tests.

---

## Privacy Note

This repository is **public** (required for GitHub Pages on a free GitHub account). `robots.txt` and `noindex` meta tags are included to keep pages out of search engines, and anyone with the exact URL can open a file, so avoid putting last names, school names, or other personal information inside quiz files.