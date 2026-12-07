# Portfolio Redesign ("Architectural Ledger") Implementation Plan

**Goal:** Transform `index.html` and `resume.html` from a generic "Midnight Aurora" AI-generated template into a grounded, architectural portfolio and resume for Pruthvi Kauticwar (Senior Pega System Architect, 10 years in European banking KYC compliance).

**Architecture:** Keep the existing vanilla HTML/CSS/JS stack, multi-page structure (`index.html`, `resume.html`, `resume-print.html`), and external `kpruthvi.com/contact` link. Replace the design tokens and component styles in `css/main.css`, `css/components.css`, and `css/pages.css` across all nine `unslop` passes, replace the gradient `logo.svg`/`favicon.svg` with a flat monochrome architectural mark, and restructure `index.html` into an asymmetric hero + concrete systems snapshot.

**Tech Stack:** Vanilla HTML5, CSS3 (custom properties, Grid/Flexbox), Vanilla JS (`js/main.js`), ESLint (`npm run lint`), Playwright browser verification.

## Global Constraints
- **Direction:** Architectural Ledger — grounded, architectural, exact; inspired by European financial architecture and technical specifications.
- **Spacing:** Strict 4px grid (`4, 8, 12, 16, 20, 24, 32, 40, 48, 64, 80, 96`).
- **Color:** One tinted neutral ramp (deep slate `#0F1216` dark / warm stone `#F7F6F2` light), 3 text roles (primary, secondary, muted), 1 restrained teal-slate accent (`#2D8B98` dark / `#1B6470` light) with >= 4.5:1 contrast. Zero hue gradients, zero gradient text, zero colored glows, zero radial blobs, zero glassmorphism blurs on cards/buttons.
- **Type:** `Plus Jakarta Sans` (or `Instrument Sans` / `Inter`) + `JetBrains Mono` for tabular dates, metrics, and metadata. Weights 400, 500, 600 only (no 700–900 headings). Sentence case everywhere—no wide-tracked uppercase labels.
- **Motion:** No `transition: all`, no `hover:scale` or large `translateY(-8px)` card lifts, no staggered load choreography. Only crisp color/border/surface transitions (`150ms–200ms cubic-bezier(0.16, 1, 0.3, 1)`).
- **Scope:** Leave `contact.html` (redirect to `https://kpruthvi.com/contact`) untouched for now as requested.

---

### Task 1: Design Tokens & Base Styles (`css/main.css`)
- **Files:** `css/main.css`
- **Changes:**
  - Replace "Midnight Aurora" gradients, `--glass-*`, `--blur-*`, and `--color-primary-glow` tokens with flat tinted neutral ramps for Light (warm stone `#F7F6F2`, `#EFECE6`, `#FFFFFF`) and Dark (deep charcoal-slate `#0F1216`, `#15191F`, `#1C2129`).
  - Set 3 text roles (`--color-text`, `--color-text-secondary`, `--color-text-muted`), hairline border (`6–10%` opacity of text color), and 1 restrained accent (`#1B6470` light / `#3CA3B0` dark).
  - Add `--font-mono` (`"JetBrains Mono", ui-monospace, monospace`) with `font-variant-numeric: tabular-nums` utility support, and cap heading weights at `500`–`600`.
  - Fix theme toggle focus/tooltip behavior so clicking doesn't leave a stuck tooltip.
- **Verify:** `npm run lint` passes; CSS custom properties resolve cleanly in both `[data-theme="dark"]` and `[data-theme="light"]`.

### Task 2: Flat Brand Mark & Favicon (`logo.svg`, `favicon.svg`)
- **Files:** `logo.svg`, `favicon.svg`
- **Changes:**
  - Remove the cyan-purple-amber `linearGradient` (`#aurora-grad`) and glowing node motif.
  - Replace with a crisp, flat architectural monogram/grid mark in `currentColor` / single solid accent (`#1B6470` / `#E6EAF0`) that reads cleanly at 16px and 24px.
- **Verify:** Inspect SVG rendering in header and browser tab across both light and dark modes.

### Task 3: Shared Chrome, Buttons & Cards (`css/components.css`)
- **Files:** `css/components.css`
- **Changes:**
  - **Buttons:** Remove `text-transform: uppercase`, `letter-spacing`, `var(--gradient-primary)`, `backdrop-filter: blur`, and `box-shadow` glows. Use sentence case, crisp `8px` control radius, solid off-white primary button in dark mode (and deep slate in light mode) with high-contrast text, and a hairline-bordered secondary button.
  - **Header & Nav:** Remove two-tone split brand name opacity gimmick; keep brand name crisp and unified. Keep nav quiet (Brand, `Home`, `Resume`, `Contact`, Theme toggle) with a subtle hairline bottom border instead of heavy glass blur.
  - **Cards & Tags:** Replace `.card-glass` blur and `translateY(-8px)` hover with flat elevated surface + hairline border (`--color-border`) and `12px` radius. Replace pill-like tags with quiet, sharp `6px` rectangular mono/muted metadata chips.
  - **Transitions:** Replace every `transition: all` with explicit `transition: color, background-color, border-color, opacity`.
- **Verify:** Inspect button contrast, hover/focus-visible states, and card borders in browser.

### Task 4: Home Page Redesign (`index.html`, `css/pages.css`)
- **Files:** `index.html`, `css/pages.css`
- **Changes:**
  - **Fonts:** Load `Inter` (400, 500, 600) + `JetBrains Mono` (400, 500) instead of `Outfit` 700.
  - **Copy:** Remove buzzwords (*"Architecting resilient compliance ecosystems for global finance"*) and uppercase kicker. Write plain, concrete architectural copy:
    - Role line: `Senior Pega System Architect · Utrecht, NL`
    - Headline (`h1` sized so `Pruthvi Kauticwar` fits cleanly on one line at desktop): `Pruthvi Kauticwar`
    - Lead statement: `Ten years designing KYC compliance platforms, Constellation UI applications, and real-time data pipelines for European banks.`
    - Actions: Primary `View resume` (`resume.html`) + Secondary `Get in touch` (`https://kpruthvi.com/contact`).
  - **Layout & Moment:** Replace the empty centered hero, radial blobs, 3px rainbow divider bar, flanking lines, and dead vertical void with a grounded **2-column asymmetric layout** (`1100px` max width):
    - Left column: Name, role, plain-English positioning, and the 2 actions.
    - Right column: An **Architectural Track Record** ledger panel (hairline-bordered, tabular mono dates/metrics) summarizing the 4 real institutions (`ASN Bank`, `ING Bank`, `Rabobank`, `American Express`), core stack (`Pega · Constellation UI · Kafka · AWS Athena`), and certifications (`CSSA · CPBA · Constellation`).
  - **Motion:** Remove staggered `fadeInUp`/`expandX` keyframe choreography on load.
- **Verify:** Desktop `1440×900` and mobile `390×844` screenshots in dark and light modes—confirming `h1` stays on one line, no empty void, and no horizontal overflow.

### Task 5: Resume Page Polish (`resume.html`, `css/pages.css`)
- **Files:** `resume.html`, `css/pages.css`
- **Changes:**
  - **Typography & Headings:** Convert section titles (`Professional summary`, `Work experience`, `Key achievements`, `Technical skills`, `Education`, `Certifications`) from wide-tracked all-caps cyan labels with 2px blue underline bars to crisp sentence-case headings with a subtle full-width hairline rule.
  - **Timeline:** Replace glowing blue circular dots (`box-shadow` glow) with clean, flat square/circular hairline markers and tabular-nums right-aligned dates.
  - **Achievements:** Replace uniform 2×2 dark glass cards with a structured 2×2 architectural grid using flat surfaces and hairline dividers.
  - **Skills:** Keep the 4 domain categories (`Core Pega`, `KYC & Compliance`, `Integrations & Data`, `DevOps & Quality`) with quiet, uniform rectangular tags (`6px` radius).
  - **Scroll/Layout fix:** Ensure document scrolling works naturally (no trapped inner scroll container) so full-page rendering and sticky TOC work cleanly.
- **Verify:** Desktop `1440×900` and mobile `390×844` screenshots across all resume sections in both themes.

### Task 6: Final Verification & Graphify Update
- **Files:** `js/main.js` (only if tooltip/focus cleanup is needed), `graphify-out/`
- **Steps:**
  - Run `npm run lint` and fix any issues.
  - Visually inspect `index.html` and `resume.html` in the browser (desktop + mobile, dark + light) via `browser` subagent.
  - Run `graphify update .` to keep the knowledge graph current.
  - Present a concise summary of changes and ask before committing/pushing.
