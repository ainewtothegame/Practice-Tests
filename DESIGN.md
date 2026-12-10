# Practice Tests Design System

## Design Read

Reading this as: Mobile-first study quiz and test launcher for elementary and middle-school kids (and parents sharing links), in a warm tactile field-notebook style, dial ENERGY 2 / RHYTHM 2 / MOTION 1.

## Dials

- **ENERGY 2 (Balanced):** Warm stone paper surfaces paired with an editorial serif heading and a bold amber accent rule on primary focal cards so study sessions feel inviting without shouting.
- **RHYTHM 2 (Consistent with intentional breaks):** Compact header utility bar, flat recessed status meter, single-column focus during active quiz questions, and a 2-column grid break at 768px+ on the directory when 2 or more tests exist.
- **MOTION 1 (Calm):** Instant state switches and hover/active feedback only, with zero infinite animations and all non-essential transitions disabled under `prefers-reduced-motion: reduce`.

## Identity Motif: Warm Study Index Card

- **Palette:** Warm stone paper ground (`#f6f4ef` light / `#161412` dark) with crisp surface cards (`#ffffff` / `#221f1c`), subtle muted panels (`#efebe2` / `#2d2925`), and one deliberate amber accent (`#b45309` / `#f59e0b`).
- **Typography:** Editorial system serif on `<h1>` (`Georgia, "Iowan Old Style", "Palatino Linotype", serif`) paired with readable `system-ui` sans body text for zero-network Google Family Link compatibility and crisp legibility on Pixel 8 Pro and desktop displays.
- **Top Accent Rule:** A `3px solid var(--accent)` top edge appears strictly on primary focal cards (`.card`), giving each quiz card and launcher card the recognizable look of a study index card without decorating secondary boxes.

## Verified WCAG AA Palette

All text pairings meet `>= 4.5:1` normal text (`>= 3.0:1` large text), and all interactive borders, badges, and focus rings meet `>= 3.0:1` non-text contrast in both themes:

### Light Mode (Default)

| Token | Value | Purpose |
|---|---|---|
| `--bg` | `#f6f4ef` | Warm stone paper page background |
| `--surface` | `#ffffff` | Primary card background |
| `--surface-subtle` | `#efebe2` | Secondary buttons, progress track, recessed callouts |
| `--surface-active` | `#e2dcd0` | Pressed feedback surface for interactive controls |
| `--text` | `#1c1917` | Primary copy (`15.91:1` on bg, `17.49:1` on surface) |
| `--text-muted` | `#57534e` | Secondary labels (`6.94:1` on bg, `7.63:1` on surface, `6.41:1` on subtle) |
| `--border` | `#d6d3cd` | Non-interactive hairline separators only |
| `--control-border` | `#78716c` | Interactive borders (`4.80:1` on surface, `4.36:1` on bg, `4.03:1` on subtle) |
| `--accent` | `#b45309` | Primary buttons, focus ring, top card accent rule |
| `--accent-hover` | `#92400e` | Primary button hover (`7.09:1` with white text) |
| `--accent-active` | `#78350f` | Primary button pressed state |
| `--accent-fg` | `#ffffff` | Primary button text (`5.02:1` on `#b45309`) |
| `--accent-soft` | `#fef3c7` | Active mode / review highlight fill |
| `--ok-bg` / `--ok-border` / `--ok-text` | `#ecfdf5` / `#047857` / `#065f46` | Correct feedback (`7.29:1` text) |
| `--ok-badge-fg` | `#ffffff` | Option letter inside green badge (`5.48:1` on `#047857`) |
| `--bad-bg` / `--bad-border` / `--bad-text` | `#fef2f2` / `#b91c1c` / `#991b1b` | Missed feedback (`7.60:1` text) |
| `--bad-badge-fg` | `#ffffff` | Option letter inside red badge (`6.47:1` on `#b91c1c`) |
| `--hint-bg` / `--hint-border` / `--hint-text` | `#eff6ff` / `#1d4ed8` / `#1e3a8a` | Scaffolded hints (`9.52:1` text) |

### Dark Mode (`[data-theme="dark"]` or OS dark when unset)

| Token | Value | Purpose |
|---|---|---|
| `--bg` | `#161412` | Deep warm ink background |
| `--surface` | `#221f1c` | Primary card background |
| `--surface-subtle` | `#2d2925` | Secondary buttons, progress track, recessed callouts |
| `--surface-active` | `#3a352f` | Pressed feedback surface for interactive controls |
| `--text` | `#f5f5f4` | Primary copy (`16.84:1` on bg, `15.03:1` on surface) |
| `--text-muted` | `#c7c2bc` | Secondary labels (`10.39:1` on bg, `9.27:1` on surface, `8.16:1` on subtle) |
| `--border` | `#44403c` | Non-interactive hairline separators only |
| `--control-border` | `#8f8880` | Interactive borders (`4.69:1` on surface, `5.25:1` on bg, `4.12:1` on subtle) |
| `--accent` | `#f59e0b` | Primary buttons, focus ring (`7.63:1` on surface), top card rule |
| `--accent-hover` | `#fbbf24` | Primary button hover (`11.01:1` with `--accent-fg`) |
| `--accent-active` | `#d97706` | Primary button pressed state |
| `--accent-fg` | `#161412` | Primary button text (`8.56:1` on `#f59e0b`) |
| `--accent-soft` | `#3b2d12` | Active mode / review highlight fill |
| `--ok-bg` / `--ok-border` / `--ok-text` | `#0f2e24` / `#34d399` / `#a7f3d0` | Correct feedback (`11.40:1` text) |
| `--ok-badge-fg` | `#161412` | Option letter inside green badge (`9.56:1` on `#34d399`) |
| `--bad-bg` / `--bad-border` / `--bad-text` | `#361717` / `#f87171` / `#fecaca` | Missed feedback (`11.24:1` text) |
| `--bad-badge-fg` | `#161412` | Option letter inside red badge (`6.64:1` on `#f87171`) |
| `--hint-bg` / `--hint-border` / `--hint-text` | `#172554` / `#60a5fa` / `#dbeafe` | Scaffolded hints (`12.04:1` text) |

## Documented Design Reasons (R-31)

- **Radii hierarchy:** `--radius-tag: 6px` on compact status tags and option letter squares keeps labels distinct from clickable controls; `--radius-control: 10px` signals interactive buttons and inputs; `--radius-card: 14px` frames primary cards smoothly.
- **Elevation hierarchy:** `--shadow-focal` (`0 8px 24px rgba(28, 25, 23, 0.08)` light / `0 10px 28px rgba(0, 0, 0, 0.40)` dark) lifts only `.card` focal panels above the page; status meters, loading cards, and empty/error boxes stay flat.
- **Status tags:** `.round-pill` and `.progress-badge` use `6px` rectangular tag geometry (not capsules) strictly to display functional study-mode and spaced-review state text.
- **Navigation cue:** Back links read cleanly as `All Practice Tests` with no decorative arrow icon.
- **Theme toggle:** Because kids and parents read across varied classroom and bedroom lighting, both pages include a constant-label `Dark mode` switch button (`aria-pressed` with a `34x20px` sliding indicator and polite live announcement) persisted under `localStorage` key `practice-tests:theme`. A synchronous `<head>` bootstrap script sets `data-theme` and `<meta name="theme-color">` (`#f6f4ef` / `#161412`) before first paint alongside CSS `color-scheme`, follows live OS `prefers-color-scheme` when unset, and syncs across pages via `pageshow`, `visibilitychange`, and `storage` events.
- **Motion:** Zero infinite animations; subtle hover/active press feedback and progress bar width transitions run only when `prefers-reduced-motion: no-preference`.
