# Super Flumina — Design Specification

Live: https://robertmcatee.net/super-flumina/ · Source: `index.html` (single file, read 2027-01-01; live HTML byte-identical to repo `main`).

## Register

Record — the page as artwork. Ground and ink are the Record pair, and the psalm leaf inside the menu follows the manuscript model. It is not a Record text page: the artwork fills the viewport and everything else lives behind the menu button.

## What is fixed

- **The artwork is the page.** `#frame` is `position:fixed; inset:0`, centred, `overflow:hidden`; `body{overflow:hidden; height:100%}`. The scene — a raymarched ASCII willow on a river bank, harps in its branches, Babylon across the water — renders into a single `<pre id="s">` (`'Courier New', ui-monospace, Menlo, monospace`, `clamp(5px, 1.32vw, 11.5px)`, line-height 1.04). Drag orbits, scroll draws near, P plucks.
- **The psalm leaf lives in the menu overlay only.** `#menu` is a fixed full-screen overlay (`hidden` until opened), ground `radial-gradient(120% 90% at 50% 40%, #fdfaf1 0%, #f7f1e1 100%)`. Inside it, in order: the estate ribbon (see Kit status), the title, the time-of-day toggle, then `#verse` — rubric, language toggle, psalm text — then the source line, the Harley Psalter plate, the "Pluck the harp" button, and the colophon line.
- **Rubrication and initial, as coded.** Rubric `.rubric`: Grenze Gotisch, 20px, letter-spacing .12em, colour `#9e2b25`, centred, text "Psalm 137 · Psalmus 136". Verse numbers `.vnum` are the same `#9e2b25`. The historiated initial `.initial` floats left, 62×69px (56×63px in the small form), lapis ground `linear-gradient(150deg, #274b9f, #16295c 72%)` over two white speckle radial-gradients, `border:2px solid #c9a227`, inner shadow ring `#101f45`; its glyph is Grenze Gotisch 46px filled with an animated gold gradient (`#8a6414 → #e9c766 → #fff3b0 → #e9c766 → #8a6414`, `sheen` 6.5s linear infinite).
- **Psalm text.** Latin/both modes: Grenze Gotisch — `.v` 23px/1.5, English column 21px/1.5, colour `#2e2418` (English `#57452a`). English-only mode (`.mode-english`) switches the English text to EB Garamond (Google Fonts), 22px/1.62, `#2e2418`, measure 660px; both mode measure 1060px with `#psalm.both` as a two-column grid (single column under 760px); default measure 720px. Language choice persists in `localStorage` key `sf-mode2`, default `english`.
- **The plate.** `.plate` max-width 560px, ground `#f3e9cd`, `border:1px solid #8a6d2f`, inset double rule to `#a67c1a`; the image in code is `print-harley.jpg` (Harley Psalter miniature). `print-babylon.jpg` sits in the repo unused by the code.
- **The day cycle.** The scene's light runs on its own clock, not the OS: `CYCLE = 480` seconds ("first light, sunrise, morning, noon, afternoon, the golden hour, dusk, and full dark — eight minutes round"), keyframed in `KEYS`/`phaseAt()`. The menu's phase toggle (Dawn / Day / Dusk / Night / Auto) parks the cycle at `PHASE_T = {dawn:45, day:200, dusk:380, night:442}`; Auto releases it. Choice persists in `localStorage` key `sf-phase`, default `auto`. In full dark the harp answers verse 4 (coded behaviour).

## Colours and fonts (values from the code)

- Page ground `#f7f1e1` (Record paper); body text `#33241a` (Record ink); headings and verse `#2e2418`; secondary browns `#57452a`, `#6b5836`; rule/border browns `#b09b6a`, `#8a6d2f`; accent red `#9e2b25` (rubric, verse numbers, hovers, selection `rgba(158,43,37,.16)`); initial gold border `#c9a227`.
- Faces: Tobacco Serif (via the estate kit, see below) with Georgia fallback for title, sub, toggles, captions and controls; Grenze Gotisch (embedded `@font-face`, data-URI WOFF2, weight 500 — the page's own textura hand, not a kit block) for rubric, psalm and initial; EB Garamond (Google Fonts, 400/500 + italic) for English-only psalm text; Courier New stack for the ASCII scene.

## Estate kit status

- Compliant as coded. `index.html` links `https://robertmcatee.net/assets/estate/estate.css` and `estate.js` (defer) — confirmed in repo code and in the live HTML.
- The ribbon placeholder is `<div data-estate-ribbon style="align-self:stretch;margin:-26px -10px 20px"></div>` and it sits **inside `#menu` only, edge-to-edge, never over the art** — the standing exemption/form for this page. It carries **no `data-font` attribute**, so the band renders in the kit's default (Tobacco Serif), unlike the USWDS pages. Menu and close buttons sit at `top:48px`, below where the ribbon would fall on ordinary pages, exactly as STANDARDS-QC prescribes.
- No local copy of any shared block in the code: no local Tobacco Serif `@font-face`, no local ribbon markup/CSS, no local `.mc`, no grouped-footer block. There is no `data-estate-footer` placeholder; the menu instead ends with a plain colophon paragraph (`Robert McAtee · San Antonio, Texas · robertmcatee.net`, class `.src`) — the grouped footer does not stand on this page, per STANDARDS-QC.
- **Flag (repo hygiene, not a code violation):** the repo root holds unreferenced font files `fonts/TobaccoSerif-Regular.otf`, `-Bold.otf`, `-Italic.otf`, `-BoldItalic.otf`. Nothing in `index.html` references `fonts/`; the page's Tobacco Serif comes from the kit alone. The files are dead weight and a future local-copy trap — recorded here, not removed (this pass changes no code).

## Dark mode — the canon exception

None by `prefers-color-scheme` — there is no such query in the code. Darkness is the page's own day cycle (above): night is a phase of the artwork, reached on the 480-second round or parked with the Night toggle.

When the Record register's canon night scheme (Style of Record, "The night scheme," ruled 2027-01-02) was applied across the register, this page was censused for it and stands as the register's **documented exception** (recorded in the canon's register of sites, 2027-01-02). The census: the body ground is Record paper and the body text Record ink, and the menu overlay's ground is the Record pair as a gradient (`#fdfaf1` → `#f7f1e1`) — but the scene itself is a fixed artwork whose light the script paints phase by phase, canvas included, so inverting the canvas would fight the day cycle; and the menu leaf's text is a manuscript palette of its own (ink `#2e2418`, gloss `#57452a`, secondary `#6b5836`, rubric `#9e2b25`, lapis and gold initial), not Record-token text, so the scheme's by-role mapping has nothing sound to take hold of. The Record night scheme is therefore not applied here, and no `prefers-color-scheme` block is to be added without a ruling.

Design changes are made in this file first, then in code.
