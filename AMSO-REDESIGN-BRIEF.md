# AMSO Redesign Brief

**Project:** Association of Mathematical Sciences and Optimization (AMSO) — public website redesign
**Reader:** Claude Code, building this in VS Code. This document assumes no memory of any prior conversation, screenshot, or chat — every decision needed to build is written out in full below.
**Status of this document:** Sections are added one at a time. If a section is missing from this file, it has not been written yet — do not build ahead of what is here.
**Revision note:** This version replaces the first draft. It names the 3 signature moments, commits to literal first-screen copy, gives example equation labels, and resolves 10 problems found in a formal review. Every fix is folded directly into the text below rather than listed separately — nothing here is marked "unchanged."

---

## 0. What AMSO is (context the builder needs)

AMSO is a Nigerian academic association that grew out of the Mathematical Analysis and Optimization Research Group (MANORG) in the Department of Mathematics, University of Lagos. It runs the ICAPTA/ICMSO annual conference series and publishes the IJMSOTA journal. Its existing site has these pages: Home, About, Conferences, Journal, Archive (manuscript submission), Membership, Contact, and a token-protected Admin page. It is built as plain HTML, CSS and JavaScript (no framework, no build step), deployed on Cloudflare Pages, with Cloudflare Pages Functions as its backend, a D1 (SQLite) database, and an R2 bucket for manuscript file storage. A copy of the same static files is also uploaded, separately and manually, to a university server at `amso.unilag.edu.ng`; because that server has no backend of its own, the JavaScript on every page calls the Cloudflare-hosted API across origins rather than using a relative path. This redesign must not break that arrangement.

---

## 1. Vision

### Visitors, in priority order, and what each came to do

1. **Professors, researchers and institutional evaluators.** They are judging whether AMSO is a credible, serious academic body worth their time, their students' time, or their institution's partnership. This is the single most important audience this redesign must win over — the entire visual and technical quality bar is set by this group, not by the most frequent visitor.
2. **Prospective and current AMSO members.** Researchers and practitioners deciding whether to join, checking conference history, or reading about leadership and affiliated groups (MANORG, MAARG).
3. **Conference participants.** People who already know AMSO and are here for practical reasons: conference dates, the registration link, submitting a manuscript.
4. **Students and early-career researchers.** Considering membership or submitting their first paper; need the site to feel approachable, not just imposing.
5. **The secretariat (admin users).** Internally reviewing manuscripts and managing the conference archive. Not a design priority — their pages must be calm, fast, and boring on purpose (see Section 5).

### The feeling at the top, middle, and end of the home page

- **Top (first screen):** Quiet confidence and intrigue. The visitor should know what AMSO is within two seconds, and notice in the same instant that something on the page is alive and about to move.
- **Middle (every section between the first and last):** Rigor and depth. Each point where the scroll settles should feel like arriving somewhere specific — a particular conference, a particular idea — not like scrolling past generic marketing copy. The cumulative feeling is one of mounting evidence: this organisation has a real, substantial history.
- **End (the "Join AMSO" section):** Resolution and invitation. The motion that has run the whole page finally stops. That stillness — not a burst of animation — is what cues the visitor to act.

### The creative concept, in one paragraph

The home page is built around a single continuous curve, drawn thin and exact like a graph in a lecturer's notebook, running the full height of the page. A small point of light descends along this curve as the visitor scrolls, searching for the lowest point of a function — which is literally what optimization means. Each section of the page is a basin in that curve: a place where the point slows, dips, and briefly rests before climbing out and continuing on to the next section. Faint, hand-set equation labels beside the curve name what is being minimized at each basin, in plain prose rather than fake code — for example, *"minimizing the distance between Nigerian mathematicians and global research"* beside the About basin, or *"a decade of conferences, each one narrowing the gap between an idea and a room that understands it"* beside the Conferences basin — tying the motion directly to AMSO's actual academic subject rather than to decoration borrowed from anywhere else. (These three are representative examples; the complete, final set — one per home page scene — is fixed in Section 3, once every scene is named.) The curve finally bottoms out, for good, at the Join AMSO section, beside the label *"the global minimum: where searching ends and belonging begins."* This concept is called **Descent** throughout this document.

### The first screen, written out in full

So "unforgettable" is checkable rather than a hope, the first screen's actual content is:

- **Headline** (Playfair Display 700, 64px desktop / 44px phone): "Every Problem Has a Lowest Point."
- **Subheadline** (Inter 400, 17px desktop / 16px phone, directly beneath): "AMSO is the Association of Mathematical Sciences and Optimization — the community of Nigerian and West African researchers finding it."
- **Primary button**: "Begin the Descent" — scrolls the page down by one viewport height, starting the story.
- **Skip control** (resolves the "always visible way to skip the story" rule): fixed to the top-right corner of the first screen at all times, reading "Skip the story →", Inter 500, 13px, color `rgba(255,255,255,0.7)` rising to solid white on hover, underlined on hover using the same left-to-right sweep already defined for nav links. Activating it jumps straight to the About page — not to a lower point on the same animated home page — so a professor with no patience for animation reaches credibility-establishing content immediately.

### The 3 signature moments

Every other animation on the site (Section 4) must stay quieter than these three, so that these are the ones a visitor remembers and describes to someone else afterward.

1. **The Opening Descent.** The moment the first screen is scrolled past: the curve does not appear pre-drawn and waiting — it draws itself into existence stroke by stroke, keeping pace with the visitor's own scroll input, and the point of light is born at its exact tip as it is drawn. This is the visitor's first physical proof that their scrolling, specifically, is what is driving the page.
2. **The Conference Basin Cascade.** On the Conferences scene, the curve does not dip once — it ripples through a short, rapid series of connected basins, one per past AMSO conference, each one briefly flashing its year as the point passes through it, like flipping through a stack of index cards at speed. This is the one moment of rhythm and repetition on an otherwise slow, deliberate page.
3. **The Settling.** The point's arrival at Join AMSO is the opposite of every other "ending animation" — instead of a final burst of motion, everything on the page stops at once, in the same instant: the curve stops drawing, the point stops moving, any background motion freezes. Only after a full 400ms of total stillness does the Join button's gold fill animate in. Stillness, not motion, is the climax.

### Five things the site must always do

1. Show the AMSO name, logo, and the one-line statement of what AMSO is (the headline and subheadline above) within 1 second on a mid-range Android phone on 3G/4G — before any animation code has even finished loading.
2. Keep every factual piece of text (conference dates, officer names, the journal's name, fees) pulled from the database or written here exactly as given — animation may move text, but never obscures it below readable contrast or alters its wording.
3. Offer the "Skip the story" control described above, always visible from the first scroll pixel, and fall back to the same plain, non-animated presentation automatically under reduced-motion settings or if JavaScript fails.
4. Keep body text at a WCAG AA contrast ratio (at least 4.5:1 for normal text, 3:1 for large text) against whatever is behind it, at every point in the scroll — including every point along the Deep Navy Wash gradient, which must be checked explicitly once Section 3 fixes where text sits against it (tracked as a required check in Section 8).
5. Keep the existing Cloudflare Pages Functions, D1 schema, and R2 behaviour working exactly as already built. This redesign is a rewrite of the public-facing presentation layer only — it must never change API routes, database columns, or how the cross-origin setup for `amso.unilag.edu.ng` works.

### Five things the site must never do

1. Never gate the Conferences, Journal, Archive, Membership, or Contact pages behind the animated story — they must stay directly reachable from the navigation menu at all times, from any page.
2. Never show a loading screen for longer than 2 seconds, and never one with no progress indication at all.
3. Never reuse Cardtonic's character design, illustration style, color palette, or any of its wording — everything here must be original to AMSO.
4. Never let a section-local animation (a reveal, a counter, a basin settling) keep running, or keep its event listeners attached, once its section has been scrolled past. This rule does not apply to the Descent curve and point themselves, which are a single continuous rendering spanning the whole page by design, not a per-section effect — they are explicitly exempt, and must keep running for as long as the home page is open.
5. Never require JavaScript to read the site's core content. With JavaScript disabled, every page must still present full, correctly ordered text — this is progressive enhancement, not a JavaScript-only shell.

---

## 2. Visual system

### Colors

The existing codebase already defines a color system as CSS custom properties in `assets/css/style.css` under `:root`. Keep every existing name and value exactly as is, and add the new ones listed below. Do not rename or re-hex anything already in use — pages not touched by this redesign (Journal, Membership, Contact, Admin) still depend on the current values.

**Existing (keep unchanged):**

| Token | Hex | Name | Purpose |
|---|---|---|---|
| `--navy-950` | `#071a33` | Ink Navy | Deepest background, used at the extreme ends of dark gradients |
| `--navy-900` | `#0a2540` | Deep Navy | Primary dark background; header bar; dark section backgrounds |
| `--navy-800` | `#123a68` | Slate Navy | Secondary dark surfaces; card backgrounds on dark sections; primary body text color used on gold |
| `--navy-700` | `#1a4d84` | Steel Navy | Gradient endpoint; hover state accents on dark backgrounds |
| `--gold-500` | `#c9972c` | AMSO Gold | Primary accent; primary button background; the Descent point's core accent color |
| `--gold-600` | `#b5872a` | Deep Gold | Hover/pressed state of gold elements |
| `--gold-100` | `#f6ecd6` | Parchment Gold | Light tinted backgrounds; icon chip backgrounds |
| `--red-700` | `#9c2129` | Signal Red | Error states; destructive actions (e.g. Delete) |
| `--ink` | `#1c2530` | Ink | Primary body text on light backgrounds |
| `--ink-soft` | `#4a5568` | Soft Ink | Secondary / muted text on light backgrounds |
| `--paper` | `#ffffff` | Paper | Card and page backgrounds on light sections |
| `--bg` | `#f5f7fa` | Mist | Page background on light sections |
| `--line` | `#e2e6ec` | Hairline | Borders and dividers on light backgrounds |

**New, to add:**

| Token | Hex / value | Name | Purpose |
|---|---|---|---|
| `--success-600` | `#1e7a3c` | Confirm Green | Success states site-wide (formalizes a color already used inline in `archive.js`) |
| `--success-100` | `#e9f7ef` | Confirm Green Light | Success message backgrounds |
| `--error-100` | `#fbeaec` | Signal Red Light | Error message backgrounds (pairs with existing `--red-700`) |
| `--curve-line-dark` | `rgba(201, 151, 44, 0.35)` | Curve Trace (dark) | The thin Descent curve stroke, drawn over dark/navy sections |
| `--curve-line-light` | `rgba(10, 37, 64, 0.25)` | Curve Trace (light) | The thin Descent curve stroke, drawn over light/paper sections |
| `--curve-grid-dark` | `rgba(255, 255, 255, 0.06)` | Grid Whisper (dark) | Faint graph-paper grid lines behind the curve on dark sections |
| `--curve-grid-light` | `rgba(10, 37, 64, 0.05)` | Grid Whisper (light) | Faint graph-paper grid lines behind the curve on light sections |
| `--point-core` | `#ffe9b3` | Point Core | The hot, near-white center of the travelling Descent point |
| `--point-glow` | `rgba(201, 151, 44, 0.55)` | Point Glow | The soft halo surrounding the Descent point |

### Gradients

| Name | Definition | Direction | Used on |
|---|---|---|---|
| Deep Navy Wash | `linear-gradient(160deg, #071a33 0%, #123a68 55%, #1a4d84 100%)` | 160° (top-left to bottom-right) | Hero background, page-hero banners, and every dark "basin" section background |
| Point Glow Radial | `radial-gradient(circle, #ffe9b3 0%, rgba(201,151,44,0.55) 40%, rgba(201,151,44,0) 70%)` | Radial from center | The halo rendered behind the travelling Descent point, at every position along the curve |
| Section Handoff | `linear-gradient(180deg, #f5f7fa 0%, #071a33 100%)` | 180° (top to bottom) | The 140px-tall blend zone used wherever a light content section meets the next dark basin section |

Because this gradient's lightness changes substantially from one end to the other, any fixed-color text placed over it must be checked at the specific point it sits, not assumed safe from one spot-check — this is tracked explicitly as a required pass in Section 8, once Section 3 fixes exactly where text sits against it.

### Fonts

Keep the two fonts already loaded via Google Fonts in every page's `<head>` (`Playfair Display` for headings, `Inter` for body text) — both are free and already correctly licensed and linked. Add one more, for the Descent concept's equation labels and any other technical/numeric detail (axis ticks, file metadata in Admin): **JetBrains Mono**, also free and available on Google Fonts. Add it to the existing Google Fonts `<link>` on every page:

```
https://fonts.googleapis.com/css2?family=Playfair+Display:wght@600;700&family=Inter:wght@400;500;600;700&family=JetBrains+Mono:wght@400;500&display=swap
```

| Role | Font | Weight | Phone size | Desktop size | Line height |
|---|---|---|---|---|---|
| H1 | Playfair Display | 700 | 44px | 64px | 1.15 |
| H2 | Playfair Display | 700 | 30px | 42px | 1.2 |
| H3 | Playfair Display | 600 | 22px | 26px | 1.25 |
| Body | Inter | 400 | 16px | 17px | 1.65 |
| Small / meta | Inter | 500 | 13px | 14px | 1.5 |
| Equation label | JetBrains Mono | 400 | 13px | 15px | 1.4, letter-spacing 0.02em |

Mathematical register, decided: equation labels and any other on-page reference to the Descent concept use precise terminology — "local minimum" for an intermediate basin, "global minimum" for the final one at Join AMSO — rather than simplified language. The primary audience named in Section 1 is professors and researchers; using the term correctly earns their respect, and using it incorrectly or avoiding it both cost credibility with exactly the audience that matters most.

### Spacing, radius, borders, shadows

**Spacing scale** (base unit 8px): `4, 8, 12, 16, 24, 32, 48, 64, 96, 128` pixels. Use only values from this scale for margin, padding, and gap — never an arbitrary number.

- Normal content section vertical padding: 48px on phone, 80px on desktop (existing `.section` class already uses something close to this — align it to these exact values).
- Descent "basin" scene vertical padding: 64px on phone, 120px on desktop (taller, to give the scroll-driven animation room to play out).

**Corner radius:**
- Buttons and chips: 999px (pill) — unchanged from the existing system.
- Cards and standard images: 10px — unchanged.
- Large media (hero panels, the home page's full-bleed Descent illustration area): 16px.
- Form inputs: 8px — standardize every `.field-input` to this value (some currently vary slightly).

**Borders:**
- Light sections: `1px solid var(--line)`.
- Dark sections: `1px solid rgba(255, 255, 255, 0.14)`.

**Shadows:**
- `--shadow-sm` (existing): `0 2px 10px rgba(10, 37, 64, 0.07)` — default card elevation.
- `--shadow` (existing): `0 10px 30px rgba(10, 37, 64, 0.09)` — hovered card elevation.
- `--shadow-lg` (new): `0 24px 60px rgba(7, 26, 51, 0.18)` — used once, for the moment the Descent point settles at the Join AMSO card (The Settling, above).

**Icon style:** Replace every emoji currently used as a section icon (for example the 📍, 🎓, 🤝 characters on the About and Membership pages) with custom line icons: 1.5px stroke weight, 24×24px viewbox, no fill, rounded line caps, hand-authored as inline SVG directly in the page's HTML. Do not add an icon font or icon library dependency of any kind — the project's no-build-step constraint and the instruction not to borrow visual material from elsewhere both rule it out. Emoji read as informal and undermine credibility with the professor/researcher audience named as the top priority in Section 1 — this replacement is a firm decision, not optional.

**Image treatment:**
- Leadership photographs: keep the existing circular crop and 1px border treatment. Add one new hover behavior on the About page only: on hover, the photo transitions from full color to a navy-toned filter and back, over 250ms, ease-in-out, using `filter: grayscale(1) sepia(0.3) hue-rotate(170deg)`. This value is a calculated estimate, not a guarantee — once built, check it visually against the actual leadership photos and adjust the `hue-rotate` degree value if the result skews purple or teal rather than navy.
- Conference flyer images: keep the existing 10px radius and 1px border. Add a small decorative mark in the top-left corner: a 16px gold (`--gold-500`) line-drawn right-angle bracket (like a graph's axis corner), offset 8px inward from the image's top-left corner, drawn in front of the image. This is the one recurring motif that visually ties flyer images back to the Descent graph-paper language.

### Components in every state

The codebase's existing component classes are `.btn` (with modifiers `.btn-primary`, `.btn-outline`, `.btn-outline-invert`, `.btn-ghost`, `.btn-sm`), `.card`, `.field-input`/`.field-label`, `.nav-links`. Extend them exactly as follows — do not introduce parallel/duplicate class names.

**Buttons (`.btn` and all modifiers):**
- Normal: as currently defined per modifier.
- Hover: as currently defined (existing lift/color-shift transitions) — unchanged.
- Keyboard focus (new — does not currently exist and must be added): `outline: 2px solid var(--gold-500); outline-offset: 2px;` on `:focus-visible` only (never on `:focus` from a mouse click).
- Pressed: the existing "Converge" contracting-ring click effect already covers this — no change needed.
- Disabled (new): `opacity: 0.5; cursor: not-allowed; pointer-events: none;` — no hover transform, no Converge ripple.
- Loading (new): add class `.btn-loading`, applied for the duration of every in-flight network request triggered by a button: manuscript submission (Archive), the contact form (Contact), admin approve/reject (Admin), and conference create/update/delete (Admin). Label text opacity drops to 0. A centered 16px-diameter ring appears (`border: 2px solid currentColor; border-top-color: transparent; border-radius: 50%;`), spinning via `animation: btn-spin 0.6s linear infinite` (`@keyframes btn-spin { to { transform: rotate(360deg); } }`). Under reduced motion, replace the spinner with a static, non-animated ellipsis ("…") instead.

**Form fields (`.field-input`):**
- Normal: as currently defined.
- Hover: border color darkens to `var(--ink-soft)`.
- Focus: `outline: 2px solid var(--gold-500); outline-offset: 1px;` and border color becomes `var(--gold-500)`.
- Error (new): border color `var(--red-700)`, plus a 3px solid `var(--red-700)` left border accent, plus a line of helper text below the field in 13px Inter 500, color `var(--red-700)`.
- Disabled: background `var(--bg)`, cursor `not-allowed`, text color `var(--ink-soft)`.
- Loading (file upload fields only, new): a 2px-tall bar in `var(--gold-500)` beneath the field, filling left-to-right over the real upload duration (driven by the `XMLHttpRequest` or `fetch` upload-progress event, not a fake timer).

**Cards (`.card`):**
- Normal, hover: as currently defined (existing lift + shadow transition) — unchanged.
- Keyboard focus (new, only for cards that are themselves links, e.g. a future clickable conference-archive card): `outline: 2px solid var(--gold-500); outline-offset: 2px;` on `:focus-visible`.
- Pressed (new, only for clickable cards): `transform: scale(0.98); transition: transform 0.1s ease;`

**Menus / nav links (`.nav-links a`):**
- Normal, hover: as currently defined (existing left-to-right underline sweep from the "Converge" update) — unchanged.
- Keyboard focus (new): `outline: 2px solid var(--gold-500); outline-offset: 3px;` on `:focus-visible`.
- Mobile menu open/close: as currently defined — unchanged.

### Addendum: no decorative mascot illustration

Added after reviewing an early prototype of the Home page's opening scenes, which used flat, brightly-colored cartoon illustration (a large pencil, a blue "∞" character, blocky "π" letters, a worm/snail shape, carts drawn with small faces) alongside the actual diagrams. That reads as a children's-education or consumer-app illustration style, which is exactly the genre this document's Vision and Visual System sections already rule out — it undercuts credibility with the professor/researcher audience without adding any mathematical meaning.

The rule, stated plainly so it isn't reintroduced by accident: every graphic on the Home page must be either (a) the curve/point system itself, or (b) a diagram that is directly demonstrating the mathematics being discussed in that scene (for example, comparing a straight, steep, and curved path's descent time, with a small labeled legend). Nothing decorative is added purely for charm or whimsy — no mascot characters, no toy-block lettering, no faces on any illustrated object, no ornaments that don't carry information. Where a diagram like the slide-comparison needs simple supporting shapes (carts, a start/end marker), they are drawn as plain, thin-stroke line art in the palette already defined above, not as flat, brightly-colored cartoon objects — the same restraint already specified for the curve and basin system applies to every other graphic on the page, not only to those two.

---

## 3. Home page storyboard

### How scroll position is measured, for every scene below

Each scene is one `<section>` element. Its scroll-through progress is measured the same way throughout: 0% is the instant the section's top edge reaches the bottom of the viewport (the section is just beginning to enter view); 100% is the instant the section's bottom edge reaches the top of the viewport (the section is just finishing leaving view). This is a fraction of that section's own height plus one viewport height — not a fixed pixel count — so the same description holds true on a short phone screen and a tall desktop monitor alike. This single mechanism drives every "0/25/50/75/100%" breakdown below; it is not re-explained per scene.

The Descent curve and point are a single `<svg>` (or `<canvas>`, decided in Section 7) element fixed in a layer behind all section content, spanning the full scrollable height of the home page. Its path is recalculated once on load and on resize, not on every scroll event, for performance. The point's position along that path is a direct, continuous function of total page scroll fraction (0 at the very top of the page, 1 at the very bottom) — it never jumps or eases on its own; it only ever moves because the visitor is scrolling. Nothing about the curve or point is described again at the mechanism level in the scenes below — only what each scene's particular basin shape looks like and does.

### Scene 0 — The Opening

**Purpose:** Prove, in the first two seconds, that AMSO is a serious mathematical body — and that this page responds physically to the visitor's own hand.

**Headline:** "Every Problem Has a Lowest Point."
**Subheadline:** "AMSO is the Association of Mathematical Sciences and Optimization — the community of Nigerian and West African researchers finding it."
**Primary button:** "Begin the Descent" (scrolls down by exactly one viewport height).
**Skip control:** "Skip the story →", fixed top-right, as specified in Section 1.

**Desktop layout:** Full-viewport-height section. Headline and subheadline left-aligned, vertically centered, occupying the left 55% of the width, max-width 640px. The curve's very first short segment is visible on the right 45%, rendered small and still (not yet drawn in) — a single short, flat stroke with one faint grid line behind it, establishing the graph-paper language before any motion starts. AMSO logo and wordmark sit in the header bar above, as on every page.

**Phone layout:** Full-viewport-height section, single column. Logo/header first, then headline, then subheadline, then the primary button, each stacked with 24px gaps. The curve's first segment is a thin horizontal strip beneath the button, 64px tall, rather than a side panel — there is no room for a side-by-side layout at phone width.

**Background / middle / foreground:** Background is the Deep Navy Wash gradient, full-bleed. Middle layer: the faint Grid Whisper graph-paper lines (dark variant), spaced 32px apart, covering the whole section at 6% opacity. Foreground: headline, subheadline, button, skip control, and the short still curve segment.

**0%:** The section fills the viewport exactly; nothing has scrolled yet. The curve segment is static, undrawn beyond its short starting stroke. No point is visible yet — it has not been born.
**25%:** The visitor has started scrolling. The curve begins drawing itself, extending rightward and slightly downward, at a rate tied directly to scroll position (not time). The point of light is born at the exact tip of the growing line, matching the "Opening Descent" signature moment in Section 1.
**50%:** The curve has drawn roughly half of this scene's total path and begun its first downward bend. The point continues at the tip. Headline and subheadline begin a slow parallax drift upward at 20% of scroll speed (slower than the page itself), so they recede gently rather than snapping away.
**75%:** The headline/subhead have mostly scrolled past. The curve's bend steepens, visibly heading toward the first basin (Scene 2, Who We Are). The grid lines begin a slow fade from the dark variant toward the light variant, anticipating the background's own transition.
**100%:** The curve has handed off fully into the next scene's shape; the background has completed its transition via the Section Handoff gradient into the lighter tone used from Scene 1 (The Climb) onward.

**Transition into next scene:** A 140px-tall Section Handoff gradient blend zone, as defined in Section 2, carries the background from Deep Navy Wash to the lighter tone of Scene 1.

### Scene 1 — The Climb (stats interstitial)

**Purpose:** A brief, numeric breath after the opening — proof by the numbers, not yet by argument. This is deliberately a small rise in the curve, not a dip, since nothing is being minimized here — it is evidence accumulating before the first real basin.

**Content (reused from the existing site, unchanged facts):** four figures, presented one at a time as the point passes beneath each: "10 Annual Conferences Hosted", "2 Affiliated Research Groups", "3+ Countries Represented", "1 Peer-Reviewed Journal (IJMSOTA)".

**Desktop layout:** A single row of four cards, evenly spaced, centered, sitting directly beneath the path of the curve. **Phone layout:** the same four cards stacked two-by-two in a 2×2 grid, with the curve passing behind the grid as a simplified short diagonal rather than visiting each card individually (see "phone version" rule in Section 4 — the per-card curve visit is a desktop-only flourish).

**Background / middle / foreground:** Background shifts to `var(--bg)` (Mist), flat, no gradient — the first fully light section on the page. Middle: nothing (no grid lines in this scene; the climb is brief and uncluttered by design). Foreground: the four stat cards and the curve passing over them.

**0%:** The four cards are visible but each number reads "0". The curve enters from the top-left, mid-climb.
**25%:** The point reaches the first card ("10 Annual Conferences Hosted"); that card's number counts up from 0 to 10 over the point's dwell time at that card (roughly the scroll distance of one card-width), using the easing already defined for stat counters in the existing codebase.
**50%:** The point has moved to the second card; its number counts up. The first card's number stays settled at its final value — it does not reset or re-animate.
**75%:** The point reaches the third and fourth cards in quick succession (they are closer together, since "3+" and "1" are both short, single-glance figures).
**100%:** All four numbers are settled at their final values. The curve has completed its short climb and begins its descent into Scene 2.

**Transition into next scene:** No gradient blend needed (both this scene and the next share the light `var(--bg)` background) — the only transition is the curve itself bending from climbing to descending.

### Scene 2 — Basin: Who We Are

**Purpose:** Establish AMSO's structure and legitimacy — that it is not an isolated effort but a coordinated one, grown out of a real university department.

**Headline (revised from the existing "A Community Built on Research & Collaboration" to fit the Descent framing while keeping every fact identical):** "A Minimum Found Together"
**Subheadline (fact unchanged from the existing site):** "AMSO grew out of the Mathematical Analysis and Optimization Research Group (MANORG) at the University of Lagos, and now works in close partnership with the Mathematical Analysis and Applications Research Group (MAARG) and national and international mathematics institutes."
**Equation label, beside the basin's lowest point:** "minimizing the distance between Nigerian mathematicians and global research"
**Three cards (facts unchanged from the existing site):** "AMSO" (the professional body coordinating conferences, membership, publications and outreach), "MANORG & MAARG" (the two research groups driving the research agenda), "Partner Institutions" (National Mathematical Centre Abuja, IMSP Benin, the International Mathematical Union).

**Desktop layout:** Headline and subheadline centered, max-width 700px, as on the existing site. The three cards sit in a row beneath, each 32% width with 24px gaps — unchanged from the existing `.grid-3` pattern. The curve dips beneath this row, its lowest point directly under the center card ("MANORG & MAARG"), with the equation label set in JetBrains Mono directly beside that lowest point, 16px to its right.

**Phone layout:** Headline, subheadline, then the three cards stacked full-width with 16px gaps — unchanged from the existing responsive behavior. The curve's dip is simplified to a shallow single bend beneath the stack rather than visiting each card, with the equation label placed once, centered, directly beneath the dip.

**Background / middle / foreground:** Background `var(--bg)`, flat. Middle: Grid Whisper (light variant) at 5% opacity, present for the first time since the page went light, to re-establish the graph-paper language now that the visitor is in the first real basin. Foreground: headline, subheadline, the three cards, the curve, and the equation label.

**0%:** The section has just entered; the curve is still mid-climb from Scene 1 at the top of this section.
**25%:** Headline and subheadline are centered in the viewport. The curve begins its dip.
**50%:** The three cards are all visible and have each triggered their existing scroll-reveal fade/slide-in (reusing the codebase's current `.reveal` mechanism — this scene does not need a new reveal system). The curve reaches its lowest point beneath the center card; the equation label fades in over 300ms exactly as the point passes it.
**75%:** The cards remain settled; the curve begins climbing back out of the basin, heading toward Scene 3.
**100%:** The basin is fully exited; the equation label has faded back out over 300ms as the point moves away from it (labels are only visible while the point is near them, so the page does not accumulate visual clutter).

**Transition into next scene:** No background change (both scenes are light) — only the curve's shape changes, from climbing out of this basin to immediately beginning the next.

### Scene 3 — Basin: Research Focus

**Purpose:** Demonstrate breadth and technical depth — this is the scene that proves AMSO's seriousness to a visiting mathematician specifically, by naming real sub-fields rather than speaking only in generalities.

**Headline (revised to fit the framing, fact of content unchanged):** "The Shape of the Problem"
**Subheadline (unchanged fact from the existing site):** "Themes drawn from a decade of AMSO/MANORG workshops and conference tracks."
**Equation label:** "searching a wide space before narrowing it"
**Content (unchanged facts, reused exactly from the existing site):** the twelve existing topic chips — Fixed Point Theory, Operator Equations, Optimization Theory & Methods, Evolutionary Algorithms, Machine Learning & AI, Numerical Analysis, Fractional Calculus, Financial & Risk Modeling, Statistics & Data Analytics, Computational Fluid Dynamics, Blockchain/Fintech & Cybersecurity, Operations Research.

**Desktop layout:** Headline and subheadline centered, as existing. The twelve chips flow in the existing wrapping `.chips` layout beneath. The curve does not dip sharply here — it stays nearly level, slightly undulating, visually suggesting a wide, shallow search before the next scene's steeper basin. This is a deliberate contrast to Scene 2's single clear dip.

**Phone layout:** Chips wrap as currently built — unchanged.

**Background / middle / foreground:** Background `var(--bg)`, flat — unchanged from Scene 2, since these two scenes read as one continuous idea (structure, then subject matter) rather than two separate worlds. Middle: Grid Whisper continues at the same 5% opacity. Foreground: headline, subheadline, chips, the near-level curve, equation label.

**0%:** Section enters; curve is level, mid-undulation.
**25%:** Headline/subheadline centered. Chips begin appearing — each chip fades in with a 40ms stagger per chip, left to right, top to bottom (reusing the existing stagger mechanism already in `enhance.js`, not a new one).
**50%:** All twelve chips are visible and settled. The curve's gentle undulation continues beneath them, not tied to individual chips (unlike Scene 2's per-card dip) — this is the one basin where the curve's motion is deliberately decorative rather than literally visiting each item, because twelve items are too many to visit individually without the motion becoming busy.
**75%:** The equation label fades in once, centered beneath the chip cloud, for 300ms, then begins fading out as the curve starts to descend more sharply, signalling the approach of Scene 4's steeper basin.
**100%:** Curve is now clearly angled downward, exiting into the Conference Basin Cascade.

**Transition into next scene:** The background begins shifting from `var(--bg)` to the Deep Navy Wash gradient partway through this scene's final 25%, via the Section Handoff gradient, completing exactly as Scene 4 begins — the page is about to go dark for its most rhythmic moment.

### Scene 4 — The Conference Basin Cascade (Signature Moment 2)

**Purpose:** This is the second signature moment named in Section 1. It proves AMSO's track record through rhythm and repetition rather than a static list, while staying strictly factual.

**Headline:** "Ten Years of Narrowing the Gap"
**Subheadline:** "Held annually since the mid-2010s, the conference has grown from a UNILAG-based workshop into an international gathering."
**Equation label, appearing once per small basin in the cascade, each briefly, in sync with the point's passage:** the conference's year, set large in JetBrains Mono (e.g. "2023", "2022", "2020" ...), not a sentence — this is the one place on the page where the "equation label" convention is a single number rather than a phrase, because the thing being minimized here (time, measured in years passing) is better shown as a date than described in prose.
**Content (facts unchanged, reused from the existing site's Conferences data):** the three existing flagship preview cards — ICMSO 2023 ("Digitized Economy: Challenges and the Imperatives of Mathematical Tools"), ICMSO 2022 ("Financial and Digital Inclusion in Emerging Economies"), Fractional Calculus 2022 ("International Conference on Fractional Calculus and its Applications") — plus a direct link to the full archive on the Conferences page, labelled "See Full Conference History" (unchanged from the existing button).

**Desktop layout:** Headline and subheadline centered, light text on the now-dark background. Beneath, instead of the existing static three-card row, the three conference cards are arranged along the literal path of the curve's cascade — three small connected basins in quick succession, each card sitting at the bottom of its own small dip, 10–15vh of scroll apart from the next. "See Full Conference History" sits as a plain, calm button after the third dip, deliberately undecorated, since the cascade itself is the signature moment and the button should not compete with it.

**Phone layout:** The three basins still happen in sequence, but closer together (each small dip is a shorter scroll distance — roughly 60% of the desktop version's) so the whole cascade completes in a reasonable amount of phone scrolling rather than becoming a long, repetitive gesture.

**Background / middle / foreground:** Background: Deep Navy Wash. Middle: Grid Whisper (dark variant) at 6% opacity, continuing the graph-paper language now that the page is dark again. Foreground: headline, subheadline, the three basin cards, the cascading curve, and the per-basin year labels.

**0%:** Section enters; background has just finished transitioning to dark. Curve is level, about to begin the first of its three quick dips.
**25%:** The point reaches the first basin (ICMSO 2023). Its card fades/slides into view as the point arrives, and "2023" flashes beside the curve in large JetBrains Mono, fading in over 150ms and out over 150ms as the point passes — fast, percussive, matching the "flipping through index cards" description in Section 1.
**50%:** The point has moved through the second basin (ICMSO 2022); same card-reveal-plus-year-flash mechanic, at the same fast tempo.
**75%:** The point completes the third basin (Fractional Calculus 2022); same mechanic. The curve begins climbing out of the cascade.
**100%:** All three cards are settled and visible together as a row (they do not disappear after their individual moment — they remain, so the visitor leaves this scene with the full set in view, not just a memory of a flicker). "See Full Conference History" has faded in, calm and static, no flashing.

**Transition into next scene:** No background change — Scene 5 (Journal) continues on the same dark background, so the two scenes read as one continuous "evidence" sequence (history, then publication) before the final climb to Join AMSO.

### Scene 5 — Basin: Journal

**Purpose:** Establish IJMSOTA as a serious, peer-reviewed outlet — the written, permanent record that results from the conferences just shown.

**Headline (revised framing, facts unchanged):** "Where the Answer Gets Written Down"
**Subheadline (fact unchanged from the existing site):** "IJMSOTA publishes reviewed full papers arising from AMSO conferences and open submissions, covering pure and applied mathematics, optimization, and statistics."
**Equation label:** "minimizing the distance between a result and its record"
**Button (unchanged from the existing site):** "About the Journal", linking to the Journal page.

**Desktop layout:** Two-column, matching the existing `.grid-2` pattern: text and button on the left, a single card on the right reading "Submission Snapshot" with the existing fact ("Abstracts: max 350 words · Formats: MS Word & LaTeX with PDF · Full papers reviewed after conference presentation for journal publication"). The curve passes beneath this pair as a single, calmer, deeper dip than the three quick cascade dips just shown — a deliberate change of pace back to the slow, deliberate rhythm of Scenes 2–3, after Scene 4's rapid rhythm.

**Phone layout:** The two columns stack, text first, then the card — unchanged from the existing responsive pattern.

**Background / middle / foreground:** Background: Deep Navy Wash, continuing from Scene 4. Middle: Grid Whisper (dark variant), continuing. Foreground: headline, subheadline, button, the Submission Snapshot card, the single deep dip, equation label.

**0%:** Section enters; curve is still level from the end of Scene 4's climb-out.
**25%:** Headline/subheadline/button fade/slide in on the left (reusing the existing reveal mechanism). Curve begins its one deep dip.
**50%:** The Submission Snapshot card reaches its settled, revealed state on the right. The curve is at the bottom of its dip; the equation label fades in beside it.
**75%:** The equation label fades back out; the curve begins its final climb — the longest and steepest climb on the page, since it is climbing all the way to the page's single global minimum next.
**100%:** The background begins its last transition, via Section Handoff, toward the dedicated Join AMSO treatment in Scene 6 (which uses a focused, slightly darker and more saturated variant of Deep Navy Wash to feel distinct from every basin before it — see Scene 6).

**Transition into next scene:** Section Handoff blend, completing as Scene 6 begins.

### Scene 6 — The Settling: Join AMSO (Signature Moment 3)

**Purpose:** The page's global minimum. Every basin before this has been a local minimum, a resting point before continuing; this is the one place the point stops moving altogether, and the one place the page asks the visitor to act.

**Headline:** "The Global Minimum"
**Subheadline:** "Every search ends somewhere. For AMSO's community, it ends here — join the researchers who found it."
**Equation label (appears once motion has fully stopped, not before):** "the global minimum: where searching ends and belonging begins"
**Primary button (fact/destination unchanged from the existing site's Join AMSO flow):** "Join AMSO", linking to the Membership page.
**Secondary button (unchanged from the existing site):** "Contact the Secretariat", linking to the Contact page.

**Desktop layout:** Centered, single column, max-width 640px — deliberately the simplest, least busy layout on the entire home page, since stillness rather than composition is doing the work here. The curve's final basin is directly behind this centered text block, its lowest point exactly at the vertical center of the button pair.

**Phone layout:** Identical centered single-column treatment — this scene does not need a different phone layout, since it is already as simple as a layout can be.

**Background / middle / foreground:** Background: a focused variant of Deep Navy Wash — same gradient, but with a soft radial vignette (`radial-gradient(circle at 50% 60%, rgba(201,151,44,0.08) 0%, transparent 55%)`) layered on top, centered on the final resting point, so the eye is drawn there even before the motion stops. Middle: Grid Whisper fades out entirely by 50% through this scene (the graph-paper language recedes once the "problem" has been solved — it would be visual noise once the point has settled). Foreground: headline, subheadline, the two buttons, the curve's final basin, the point at rest, the equation label.

**0%:** Section enters; the curve is completing its long climb-in from Scene 5, still moving.
**25%:** The curve begins its final descent into the global minimum. Headline and subheadline fade/slide in.
**50%:** The point reaches the absolute bottom of the final basin. In the same instant: the curve's draw-on animation halts completely, the point's motion stops completely, and the grid lines finish their fade-out. Nothing on the page is now animating except what happens next.
**75%:** After a full 400ms of total stillness (measured from the instant described at 50%), the "Join AMSO" button's gold fill animates in (a simple left-to-right fill wipe, 300ms, matching the button's existing pill shape), and the equation label fades in beside the point.
**100%:** The scene is fully settled: button filled, label visible, point at rest. This is also the last point in the page where the Descent curve exists at all — the footer beneath has no curve running through it (seeing the curve continue into the footer would contradict the idea that the search has ended).

**Transition into next scene (the footer):** No gradient handoff needed — the footer uses the existing site's current footer background (`var(--navy-950)`, already darker than this scene's gradient) and the curve simply does not extend into it. The transition is the absence of the curve, not a blended visual.

### Footer

Unchanged from the existing site's current footer: the AMSO brand mark and address, the Explore/Affiliates/Contact link columns, and the copyright line. No Descent elements appear here, by design (see 100% state above) — the footer is deliberately the one place on the home page that is calm, static, and purely functional, giving the visitor a clear landing point after the story has concluded.

---

## 4. Animation list

**Shared reduced-motion rule for the whole Descent system** (referenced by several rows below rather than repeated each time): under `prefers-reduced-motion: reduce`, the curve renders fully drawn immediately on load, with no stroke-on animation. The point does not travel with scroll — it appears once, at rest, in the Scene 6 basin only (its "correct", final position), and does not appear anywhere else on the page. Every equation label is simply always visible at normal opacity next to its basin, rather than fading in and out as the point passes. This single fallback is used by every Descent-system row marked "See shared Descent reduced-motion rule" below.

### Home page — the Descent system

| # | Name | Trigger | What moves | Start state | End state | Duration / scroll distance | Easing | Phone version | Reduced-motion version |
|---|---|---|---|---|---|---|---|---|---|
| 1 | **The Opening Descent** *(Signature moment 1 — see detailed description below)* | Scroll, Scene 0 | The curve path draws itself; the point is born at its tip | No curve visible beyond a short static stroke; no point | Curve fully drawn for this scene; point visible at its tip | Tied 1:1 to scroll distance across Scene 0 (roughly 100vh) | Linear (must track scroll exactly, not ease, since it is proof of physical response) | Same mechanic, shorter curve segment (the phone layout's 64px strip) | See shared Descent reduced-motion rule |
| 2 | Point continuous travel | Scroll, whole home page | The point's position along the full curve path | Top of page | Resting in Scene 6's basin | Tied 1:1 to total page scroll fraction (0 to 1) | Linear | Identical mechanic, same path recalculated for phone's narrower viewport | See shared Descent reduced-motion rule |
| 3 | Basin approach/exit (generic, applies to Scenes 2, 3, 5 — Scenes 4 and 6 have their own rows below) | Scroll, within each basin scene | The curve's vertical bend (dip then rise) | Level | Level (after dipping through the basin's low point) | Full scroll-through of the scene (see Section 3's per-scene 0–100% breakdown) | `cubic-bezier(0.65, 0, 0.35, 1)` (matches the nav-underline easing already in the codebase, for visual family resemblance) | Same mechanic, shallower dip depth (60% of desktop depth) to avoid an exaggerated bend on a narrow viewport | See shared Descent reduced-motion rule |
| 4 | Equation label fade in/out (generic, applies to Scenes 2, 3, 5) | The point's proximity to the label's basin low point | Label opacity | 0 | 1, then back to 0 as the point moves away | 300ms in, visible while point is within the basin's lowest 20% of depth, 300ms out | `ease-in-out` | Identical | Always visible, no fade (see shared rule) |
| 5 | Point ambient glow pulse | Continuous, whenever the point is visible | The point's glow opacity (`--point-glow`) | 0.85 | 1.0, breathing back to 0.85 | 2.4s loop, continuous | `ease-in-out` | Identical | Disabled — glow sits at a fixed 0.9 opacity, no pulse |
| 6 | Stat counter count-up (Scene 1, reuses the existing counter mechanism already built in `enhance.js`, now re-triggered by point proximity instead of plain IntersectionObserver) | The point passing beneath each stat card | The displayed number | 0 | The real figure (10, 2, 3+, 1) | 900ms per card, triggered in sequence as the point reaches each | `cubic-bezier` ease-out-cubic (existing) | Identical mechanic | Final number shown immediately, no count-up (existing behavior, kept) |
| 7 | **The Conference Basin Cascade** *(Signature moment 2 — see detailed description below)* | Scroll, Scene 4 | Three small curve dips in quick succession; each conference card revealing; each year flashing | Flat curve, no cards visible | Three cards settled and visible together, curve climbing out | Each of the three dips takes roughly 10–15vh of scroll on desktop, ~60% of that on phone | Linear for the curve position; `ease-out` 150ms in / 150ms out for each year flash | Same mechanic, compressed scroll distance per dip | See shared Descent reduced-motion rule; the three cards are simply shown already revealed, with no cascade |
| 8 | **The Settling** *(Signature moment 3 — see detailed description below)* | Scroll reaching the exact bottom of Scene 6's basin | Curve motion, point motion, grid-line opacity, then the Join button's fill and the final equation label | All still moving/fading as described in Scene 6's 0–50% | All motion stopped; button filled; label visible | The halt itself is instantaneous at the scroll position matching the basin's exact bottom; the button fill that follows is 300ms, beginning 400ms after the halt | Button fill: `ease-out` | Identical mechanic — stillness does not need a "lighter" phone version | The point is already at rest per the shared rule, so there is no halt to perform — the button fill plays once, on that section's first entry into view, rather than waiting for a scroll-triggered halt |

### Site-wide — the shared interaction layer

These already exist in the codebase (`assets/js/enhance.js`, `assets/css/style.css`) and apply across every page, not only Home. They are intentionally quieter than the three signature moments above, so those three stand out as the moments a visitor remembers.

| # | Name | Page(s) | Trigger | What moves | Start state | End state | Duration | Easing | Phone version | Reduced-motion version |
|---|---|---|---|---|---|---|---|---|---|---|
| 9 | Scroll reveal | All | Element enters viewport (IntersectionObserver, 12% threshold) | Opacity, vertical position | `opacity: 0`, translated 28px down | `opacity: 1`, no translation | 700ms, staggered up to 70ms per sibling (capped at 420ms total stagger) | `cubic-bezier(0.16, 1, 0.3, 1)` | Identical | Disabled — elements are simply visible from the start, no fade |
| 10 | Smart sticky nav | All | Scroll direction, past 120px from top | The header bar's vertical position | Visible | Hidden (scrolling down) / visible again (scrolling up) | 300ms | `ease` | Identical | Identical — this is a usability aid, not a decorative animation, so it is not disabled under reduced motion |
| 11 | Nav underline sweep | All | Hover or keyboard focus on a nav link | An underline's horizontal scale | `scaleX(0)`, left-aligned | `scaleX(1)` | 300ms | `cubic-bezier(0.65, 0, 0.35, 1)` | Identical | Identical — small enough not to require disabling |
| 12 | Converge ripple | All | Click on any `.btn` | A ring's scale and opacity, centered on the click point | `scale(1)`, opacity 0.5 | `scale(0.05)`, opacity 0 | 450ms | `cubic-bezier(0.3, 0, 0.2, 1)` | Identical | Disabled — the click still registers, simply with no visual ring |
| 13 | Magnetic pull | All, primary buttons only | Mouse movement over a `.btn-primary` | The button's translation, toward the cursor | No offset | Offset proportional to cursor position (18% of distance from center) | Continuous while hovering; resets on mouse-leave | None (direct 1:1 follow, by design — a magnetic effect should feel immediate, not eased) | Not applicable (no mouse on touch devices; this effect is mouse-only by nature) | Disabled |
| 14 | Page-enter focus-in | All | Page load | Opacity, scale, blur of the hero/page-hero element | `opacity: 0`, `scale(1.015)`, `blur(4px)` | `opacity: 1`, `scale(1)`, `blur(0)` | 650ms | `cubic-bezier(0.16, 1, 0.3, 1)` | Identical | Disabled — the hero is simply visible immediately |
| 15 | Skeleton shimmer loader | Conferences, Archive | Data fetch in progress | A gradient's background position | 100% | 0% | 1.4s loop | `ease` | Identical | Disabled — a static gray bar is shown instead of a shimmering one |
| 16 | **Skeleton-to-content fade (new — fixes a gap in the existing build, which currently swaps instantly)** | Conferences, Archive | Fetch completes | Opacity of the container being swapped | Skeleton at opacity 1 | Skeleton fades to 0 over 150ms, then real content fades in from 0 to 1 over 200ms | 350ms total | `ease-in-out` | Identical | Instant swap, no fade (matches the "disabled" treatment of its sibling animations) |
| 17 | Status message pop-in | Archive (manuscript form), Contact | Form submission resolves (success or error) | Opacity and scale of the message | `opacity: 0`, `scale(0.95)` | `opacity: 1`, `scale(1)` | 350ms | `cubic-bezier(0.34, 1.56, 0.64, 1)` | Identical | Disabled — message simply appears |
| 18 | Mobile nav menu open/close | All | Tapping the hamburger toggle | The menu panel's visibility/position | Closed | Open (existing show/hide toggle — kept as is) | Instant (existing behavior; not currently eased) | — | — | — |
| 19 | Button loading spinner | Archive, Contact, Admin | A triggering fetch is in flight (see the exact action list in Section 2) | A ring's rotation | `rotate(0deg)` | `rotate(360deg)`, looping | 600ms per rotation, loops until the request resolves | Linear | Identical | Replaced by a static, non-animated "…" in place of the spinner |
| 20 | Leadership photo duotone hover | About | Mouse hover over a leadership photo | The photo's color filter | Full color | Navy-toned filter (`grayscale(1) sepia(0.3) hue-rotate(170deg)`) | 250ms | `ease-in-out` | Not applicable (no hover on touch devices — photos simply stay full color on phone) | Identical — this is a color shift, not motion, so it is not disabled |

**Admin pages receive no animation beyond rows 9, 12, 17 and 19 above** (plain scroll reveal on content cards, button click feedback, form status messages, and loading spinners) — this is a deliberate decision, not an oversight. Section 1's rule that admin pages stay "calm and fast" means no new motion is added there beyond what every form/button on the site already gets.

### The three signature moments, in full detail

**1. The Opening Descent.** This is the visitor's very first physical proof that the page is responding to them, specifically, and not simply autoplaying. As the visitor scrolls past the first screen, the curve does not appear already drawn and waiting — it extends in real time, its length at any instant equal to how far the visitor has scrolled, never ahead of and never behind their actual input. The point of light is not a separate element that fades in afterward; it is rendered at the exact tip of the curve as it grows, so visually, the point appears to be drawing the line itself as it moves, rather than riding along a path that already existed. If the visitor scrolls back up, the curve retracts at the same rate, proving the connection is genuinely live rather than a one-way triggered animation. No easing is applied to this relationship — it is a direct, linear function of scroll position — because any easing or delay here would break the exact thing this moment is trying to prove.

**2. The Conference Basin Cascade.** Every other basin on the page is slow and deliberate; this one is deliberately fast and rhythmic, and that contrast is what makes it memorable. The three dips happen in close succession, each taking only 10–15vh of scroll on desktop — short enough that a visitor scrolling at a normal pace experiences them as a quick, satisfying rhythm rather than three separate, disconnected moments. The year label at each dip (2023, then 2022, then 2022 again for the Fractional Calculus conference) flashes in and out quickly — 150ms in, 150ms out — deliberately faster than the 300ms fade used for every other equation label on the page, reinforcing that this scene has its own, quicker tempo. Unlike the equation-label convention everywhere else (a phrase, describing what is being minimized), these labels are bare years, because what is being measured in this one basin is literally the passage of time across a real decade of conferences — the format change is intentional and should not be "fixed" to match the other basins.

**3. The Settling.** This is the only moment on the entire home page where something stops rather than starts. Every other animation in this document is defined by its motion; this one is defined by the absence of motion that follows nine full scenes of near-constant movement. The instant the point reaches the exact bottom of the final basin, three things happen simultaneously, not in sequence: the curve's draw-on animation halts (it is not "finished drawing" gradually — it stops, because by this point in the page it is already fully drawn up to the point's position, and the point itself is what stops), the point's travel halts, and the grid lines — which have been present in some form since Scene 0 — finish fading to zero opacity. The page then holds in complete stillness for 400ms with nothing moving at all, before the Join AMSO button's gold fill animates in. That 400ms of nothing is not an accident or a gap to be minimized — it is the point of the moment, and it must not be shortened or removed even though doing so would make the moment "feel faster."

---

## 5. All other pages

No new pages beyond the 404 page below are being added — every page in the existing site keeps its current purpose. These pages are deliberately not given the Home page's full scroll-driven treatment: each gets exactly one small, static, on-theme visual detail instead, and otherwise stays calm and fast, per Section 1's rule that reading, form and admin pages prioritize speed and clarity over spectacle.

### Home

Covered in full in Section 3. Not repeated here.

### About

**Purpose:** Prove AMSO's legitimacy through its real history, its leadership, and its affiliated institutions.
**Sections in order:** page-hero banner; two-card "Our Mission" / "Our Approach" row; "Our Story" history timeline (ICAPTA 2016–2019, rebranded ICMSO in 2020, international expansion in 2022, formalized as AMSO in 2023 — facts unchanged from the existing site); Leadership (Association Officers and Institutional Hosts cards, plus the existing "Past & Present Presidents" and "Executives for 2022" collapsible sections); Affiliates & Partners (MANORG, MAARG, National Mathematical Centre, IMSP).
**Content:** unchanged from the existing site's facts throughout.
**Layout:** unchanged structurally from the existing build — two-column card rows on desktop, single column on phone.
**Main button:** none required on this page — About is a reading page, not a conversion page; the nav's "Join AMSO" button remains the site-wide call to action.
**Distinctive visual idea:** the history timeline's current plain dot-and-line markers are replaced with a small static graph motif — each year sits on its own short line segment with a single point on it, the segments connecting left to right in a shallow zig-zag (not a smooth curve, and not animated), visually rhyming with the Home page's Conference Basin Cascade without borrowing its motion.

### Conferences

**Purpose:** Present the complete, factual conference history, and let the secretariat extend it through Admin without needing code changes.
**Sections in order:** page-hero banner; "Latest Edition" (fetched live from `/api/conferences`, highest `sort_order`); "Conference History" timeline (remaining conferences, fetched the same way); "What Every AMSO Conference Includes" (three fixed cards: Invited Talks & Keynotes, Hands-On Workshops, Paper Presentation & Publication); a closing banner linking to Contact and Membership.
**Content:** unchanged — this page's content is data-driven from the existing D1 `conferences` table, not hand-written.
**Layout:** unchanged from the existing build.
**Main button:** "Contact the Secretariat" (closing banner), unchanged.
**Distinctive visual idea:** each timeline entry's left-hand marker (currently a plain filled circle) becomes a small line-drawn "v" notch — a minimal single-stroke glyph suggesting a local minimum — rather than a circle. This is the one explicit, deliberate link between this page's static timeline and the Home page's basin language, without introducing any scroll-driven behavior here.

### Journal

**Purpose:** Establish IJMSOTA's scope and submission process as a serious, peer-reviewed outlet.
**Sections in order:** page-hero banner; two-card "Scope" / "Route to Publication" row; "Preparing Your Paper" submission-requirements table; closing callout and "Contact the Secretariat" banner.
**Content:** unchanged from the existing site's facts.
**Layout:** unchanged.
**Main button:** "Contact the Secretariat", unchanged.
**Distinctive visual idea:** the submission-requirements table gains a thin vertical ruler along its left edge, marked with small tick lines at regular intervals like a graph's axis — purely decorative, static, reinforcing the graph-paper language established on Home without adding any new component or behavior.

### Archive

**Purpose:** Let authors submit a manuscript, and let anyone see the publicly approved archive.
**Sections in order:** page-hero banner; two-column layout — submission form on the left, "Approved Submissions" list on the right.
**Content:** unchanged — the form fields and approved-list rendering already exist and are not being redesigned structurally (see Section 6 for the full workflow).
**Layout:** unchanged.
**Main button:** "Submit Manuscript".
**Distinctive visual idea:** each entry in the approved-submissions list shows its status as a tiny three-stop horizontal track (Pending → Approved, since only approved items appear publicly, the track simply shows the point having reached the second, final stop) rather than plain text — a literal, small-scale echo of the Home page's point-on-a-path idea, applied to something the page is already showing, not an added decoration.

### Membership

**Purpose:** Explain why and how to join AMSO, and show current conference fees for reference.
**Sections in order:** page-hero banner; "Membership Benefits" six-card grid; "Conference Registration Fees" table (reference only, sourced from the most recent conference); "Three Simple Steps" to join; closing button.
**Content:** unchanged from the existing site's facts.
**Layout:** unchanged.
**Main button:** "Start with the Secretariat", unchanged.
**Distinctive visual idea:** the "Three Simple Steps" numbered circles (currently plain 1/2/3) sit on a short three-point ascending line, each step slightly higher than the last — a small, static "path toward joining," tying the page's actual call to action directly to the optimization metaphor, again without motion.

### Contact

**Purpose:** Give every real way to reach the secretariat, and let a visitor send a message directly.
**Sections in order:** page-hero banner; two-column layout — secretariat contact list and a message form on the left/right (existing structure); address card with a "Get Directions" link.
**Content:** unchanged — names, emails, and phone numbers stay exactly as already on the site.
**Layout:** unchanged.
**Main button:** "Send Message".
**Distinctive visual idea:** a thin dotted line is drawn from the AMSO logo mark at the top of the contact list down to whichever contact card is currently hovered or focused — a literal "shortest path to reach us," static except for which card it points to, implemented in CSS/SVG with no scroll dependency.

### Admin

**Purpose:** Let the secretariat review manuscripts and manage the conference archive, as fast and as calmly as possible.
**Sections in order:** token entry card; tab switcher (Manuscripts / Conferences); the active tab's content (manuscript review queue, or the conference add/edit form plus list).
**Content:** unchanged — this is the existing build's structure and is not being redesigned.
**Layout:** unchanged.
**Main button:** context-dependent ("Load", "Approve"/"Reject", "Add Conference"/"Save Changes") — unchanged.
**Distinctive visual idea:** deliberately none. Admin's one distinguishing quality is restraint — no curve, no theme, nothing on the page that exists to be looked at rather than used. This is a decision, not an oversight (see Section 1 and Section 4).

### The menu (site-wide navigation)

Unchanged from the existing build: logo and wordmark linking to Home on the left; Home, About, Conferences, Journal, Archive, Membership, Contact as the link list; a "Join AMSO" button and the mobile hamburger toggle on the right. Admin is intentionally never linked from this menu, on any page — it is reached only by its direct URL, as already decided earlier in this project.

### The footer

Unchanged from the existing build, and identical on every page: the AMSO brand mark and address on the left; Explore, Affiliates, and Contact link columns; a closing copyright line. The footer never carries any Descent-system element, on any page, including Home (see Scene 6's 100% state in Section 3) — it is intentionally the one place on the entire site that is purely functional.

### The 404 page (new)

**Purpose:** Handle a broken or mistyped link gracefully, keep the visitor oriented, and stay on-brand without undermining the site's credibility with an overly playful tone.
**Headline:** "No Minimum Found."
**Subheadline:** "The page you're looking for doesn't exist — but AMSO's real content does."
**Primary button:** "Return to AMSO" (Home).
**Secondary button:** "View Conferences".
**Sections in order:** header (unchanged nav); centered message block; the two buttons; standard footer.
**Layout:** centered single column, matching the simplicity of Scene 6's layout on Home (max-width 640px, vertically centered in the viewport above the footer).
**Distinctive visual idea:** a single short, flat line segment (no dip, no basin — there is nothing here to find a minimum of) sits behind the headline, with the Descent point rendered motionless beside it, and one small label in JetBrains Mono reading "undefined" next to the point. This is the one place on the site allowed a small moment of dry wit, since a 404 page is expected to have some personality — but it stays restrained and literate rather than cartoonish, consistent with the credibility rule in Section 1.

---

## 6. Workflows

**Scope decision, stated plainly since it was never confirmed by you:** no login/account system and no online payment processing are being added anywhere in this redesign. The existing site has neither today — conference registration is an external link, and "joining" AMSO is an informational page ending in a contact message, not a checkout. Nothing in the brief you gave me asked for these, so none is invented. If you want either later (a real member login, or in-site paid registration), that is a separate, larger project — flagged again in Section 10 — not something folded in here.

**New backend addition, decided in writing this section:** the Contact form currently opens the visitor's own email app via a `mailto:` link, which silently fails for anyone without a configured mail client — a real risk for the professor audience named as the top priority in Section 1, who may well be on a shared or work computer with no default mail app. This section replaces it with a real server-side submission, matching the pattern already used for manuscripts. This requires one new, small D1 table and one new Function, specified below and carried into Sections 7 and 9.

**Email, decided in writing this section:** the existing backend sends no emails at all today — manuscript submission only writes to the database, and the Contact "form" is only a pre-filled `mailto:` link. Real confirmation emails are added below for manuscript submission, manuscript status changes, and the new contact-message flow, since a workflow with no confirmation is a weak experience for a site meant to impress. This requires a transactional email account, specified in Section 7 and listed again in Section 10.

### Workflow 1 — Becoming a member

AMSO has no online join/checkout flow today, and none is being added. The entire workflow is: a visitor reads the Membership page, then clicks "Start with the Secretariat," which takes them directly into Workflow 4 (Sending a Contact Message) below. There is no separate membership database table, no status, and no distinct form — it is, by design, the same path as contacting the secretariat for any other reason.

### Workflow 2 — Submitting a manuscript

**Visitor steps:**
1. Open the Archive page.
2. Fill in the submission form (fields below).
3. Click "Submit Manuscript."
4. See a loading state on the button (Section 2/4's `.btn-loading` spinner) while the file uploads and the record is created.
5. See the success message, and receive a confirmation email.

**Form fields:**

| Field | Required | Rules |
|---|---|---|
| Manuscript title | Yes | Max 200 characters |
| Author(s) | Yes | Max 300 characters |
| Contact email | Yes | Must match a standard email pattern |
| Related conference | No | One of the fixed list already in the form, or "Not conference-linked" |
| Abstract | No | **Max 350 words** — this limit is already stated elsewhere on the site (the Journal and Conferences pages both say abstracts must be 350 words or fewer) but was not actually enforced in this form before this brief; it is now enforced, client-side and server-side, closing that gap |
| File | Yes | PDF, DOC, or DOCX only; maximum 20MB |
| Website (honeypot) | — | Hidden from real visitors; if filled in, the submission is silently accepted and discarded without being saved, so automated spam tools do not learn the field is a trap |

**Exact messages:**
- Success: "Thanks — your manuscript was submitted and is pending review."
- Error, missing required fields: "Title, authors, email and a file are all required."
- Error, invalid email: "Please provide a valid email address."
- Error, wrong file type: "Only PDF or Word documents (.pdf, .doc, .docx) are accepted."
- Error, file too large: "File is too large — the limit is 20MB."
- Error, abstract too long (new): "Abstract must be 350 words or fewer."
- Empty state (approved list, nothing yet): "No approved manuscripts yet — be the first to submit."
- Loading/fetch-failure state for the approved list: "Couldn't load the archive right now — please refresh."

**Emails sent:**
- To the secretariat's notification address (environment variable `NOTIFY_EMAIL`, set to `icapta@unilag.edu.ng` — see Section 7): subject "New manuscript submitted: [title]", body naming the title, authors, related conference (or "Not conference-linked"), and a direct link to the Admin page.
- To the author, at the email they submitted: subject "AMSO received your manuscript", body confirming the title was received and is pending review, with no promised timeline (none exists to promise).

**What is saved, who sees it, its statuses:** a row in the existing `manuscripts` D1 table (title, authors, email, conference, abstract, file reference, status, submitted date). Status is one of `pending` (default on submission, visible only to the admin), `approved` (visible to the public on the Archive page and included in `/api/manuscripts`), or `rejected` (visible only to the admin, never public). Only the admin can change status (Workflow 5).

**Admin side:** none at the point of submission — the admin is only involved afterward, in Workflow 5.

### Workflow 3 — Conference registration

This stays exactly as it is today, by decision: the "Register for the Conference" link on the Conferences page (and the matching link wherever the current conference's registration form is referenced) continues to point to the organiser's external Google Form. No new backend, no new form, no payment collection is built for this in the current redesign. If a conference edition has no live registration link at the time it is entered into Admin (Section 5/9), the "Register" button is simply omitted from that edition's card rather than linking to a dead or placeholder URL.

### Workflow 4 — Sending a contact message (new backend)

**Visitor steps:**
1. Open the Contact page.
2. Fill in the message form (fields below).
3. Click "Send Message."
4. See a loading state on the button.
5. See the success message, and receive a confirmation copy by email.

**Form fields:**

| Field | Required | Rules |
|---|---|---|
| Full name | Yes | Max 120 characters |
| Email address | Yes | Must match a standard email pattern |
| Message | Yes | Max 2000 characters |
| Website (honeypot) | — | Same silent-discard behavior as the manuscript form |

**Exact messages:**
- Success: "Thanks — your message has been sent. The secretariat will get back to you soon."
- Error, missing required fields: "Name, email and message are all required."
- Error, invalid email: "Please provide a valid email address."
- Error, message too long: "Message must be 2000 characters or fewer."
- Error, send failed (e.g. the email service is unreachable): "Something went wrong sending your message — please try again, or email icapta@unilag.edu.ng directly." (naming the existing real address as a working fallback, not inventing a new one)

**Emails sent:**
- To `NOTIFY_EMAIL` (`icapta@unilag.edu.ng`): subject "New contact message from [name]", body containing the full message text and the sender's email as the reply-to address, so the secretariat can simply hit Reply.
- To the sender, at the email they gave: subject "AMSO received your message", body confirming their message was received, with a copy of what they wrote.

**What is saved, who sees it, its statuses:** a new D1 table, `messages` (id, name, email, message, status, submitted date). Status is one of `new` (default), `read`, or `archived`. Only the admin can see this table, in a new third Admin tab (Messages), alongside the existing Manuscripts and Conferences tabs.

**Admin side:** open Admin, load with the token, switch to the Messages tab, see every message newest-first with its status. Clicking a message marks it `read`. An "Archive" button sets it to `archived` and moves it out of the default view (a toggle reveals archived messages if needed). No email is sent to anyone as a result of this admin action — it is a private triage step.

### Workflow 5 — Admin: reviewing manuscripts and managing conferences

**Reviewing manuscripts — admin steps:**
1. Open Admin, paste the token, click "Load."
2. See every submission, newest first, with its title, authors, email, related conference, current status, file name, and abstract if given.
3. Click "Approve" or "Reject."
4. The list reloads automatically to reflect the change.

**Exact messages:** "Loading…" while authenticating; "Token OK." once loaded; "Invalid token." if the token is wrong; "Failed to load." on any other failure; "No submissions yet." as the empty state.

**What changes:** the manuscript's `status` column updates to `approved` or `rejected`. An approved manuscript immediately becomes visible on the public Archive page and downloadable; a rejected one is never shown publicly. **New, decided here:** the author also receives an email when their status changes — subject "Update on your AMSO manuscript submission", body stating the title and the new status in plain language ("Your manuscript, '[title]', has been approved and is now part of the public AMSO archive." or "...has not been accepted for the public archive at this time."). This did not exist before this brief and closes a real gap — currently an author who submits has no way to find out what happened to their paper except by asking.

**Managing conferences — admin steps:**
1. From the same Admin page, switch to the Conferences tab.
2. To add one: fill in the form (edition label, theme/title, start/end date, venue, description, optional image URL, sort priority) and click "Add Conference."
3. To edit one: click "Edit" on an existing entry, which fills the same form with its current values and changes the button to "Save Changes."
4. To remove one: click "Delete," confirm the browser dialog ("Delete '[title]'? This cannot be undone."), and the entry is gone immediately.

**Exact messages:** "Saving…" while a create/update request is in flight; "Saved." on success; the raw error text returned by the server on failure (e.g. "Edition and title are required."); "No conferences yet." as the empty state.

**What changes, who sees it:** conferences have no draft/review status — unlike manuscripts, anything the admin adds or edits here is live on the public Conferences page immediately, because the admin is the trusted author of this data, not reviewing something a stranger submitted. The one with the highest "sort priority" value shows as the current "Latest Edition" everywhere it's featured (Conferences page and Home's Conference Basin Cascade).

---

## 7. Technical plan

### Keep the current stack, unchanged in kind

Keep plain HTML, CSS and JavaScript, Cloudflare Pages, Pages Functions, D1 and R2 — do not introduce a frontend framework (React, Vue, etc.) or a build step of any kind. Two reasons, both concrete: first, the Descent curve-and-point system does not need one — it is a scroll-position-to-path-length calculation using the browser's native SVG `getPointAtLength()` method, which is a few dozen lines of vanilla JavaScript, not a problem a framework exists to solve. Second, and more importantly, `amso.unilag.edu.ng` is a plain static file host with no build pipeline of its own — the files uploaded there via WinSCP must already be the exact, final, browser-ready HTML/CSS/JS, with nothing to compile. Introducing a framework or bundler here would mean every future update requires a separate build-and-export step before upload, adding real risk of the two deployments (Cloudflare and the university server) drifting out of sync. Keep the one-file-is-the-file simplicity.

### Animation and 3D libraries: none are added

No animation library (GSAP or otherwise) and no 3D/WebGL library (Three.js or otherwise) are introduced anywhere in this redesign. This is a decided answer, not a deferral:

- **No 3D library**, because Direction A ("Descent") is deliberately a 2D, graph-paper aesthetic — flat, thin-stroke, exact — which is both the more credible visual language for the professor/researcher audience named in Section 1, and considerably lighter to load and run than any WebGL scene would be on the ordinary Android phone named in Section 8's performance target.
- **No animation library**, because every animation specified in Section 4 — the curve draw, the point's position, the basin dips, the reveals, the counters — is a direct, deterministic function of scroll position or a simple CSS transition/keyframe, none of which benefit from a scroll-animation library's main value (easing and interpolating between arbitrary keyframes on a timeline). A library like GSAP plus its ScrollTrigger plugin adds on the order of 60–90KB of minified JavaScript before a single line of this site's own animation code runs — a real cost against the phone/slow-data budget in Section 8, for capability this project does not need.

The existing `assets/js/enhance.js` already demonstrates that this approach works (scroll reveals, smart nav, stat counters, the Converge interaction language) — the new Descent system in `assets/js/descent.js` (a new file; see Section 9 for when it is built) follows the same pattern: vanilla JavaScript, `IntersectionObserver` and `requestAnimationFrame`, no dependency.

### Database changes, with existing data kept safe

One new table is added: `messages` (id, name, email, message, status, submitted date), for Workflow 4 (Section 6). It is created with `CREATE TABLE IF NOT EXISTS`, exactly like the existing `conferences` table was added without disturbing `manuscripts`. No `ALTER TABLE`, no `DROP TABLE`, and no data-modifying statement of any kind is run against the existing `manuscripts` or `conferences` tables anywhere in this redesign — their schemas, and every row already in them, are untouched. The new table is added via a new file, `migration-messages.sql`, following the same one-time-run-in-the-D1-Console pattern already established by `migration-conferences.sql`.

### Security

**Admin authentication — one real change.** Today, `ADMIN_TOKEN` is checked from a URL query parameter (`?token=...`). This works, but a token living in a URL is a real, specific weakness: it can end up in browser history, in server access logs, and in the `Referer` header if the Admin page ever linked to an external site while the token was still in the address bar. The fix: move the token into an HTTP request header instead. Every Admin fetch call sends `Authorization: Bearer <token>` as a header rather than appending `?token=...` to the URL, and every Function's `authorized()` check reads `request.headers.get("Authorization")` instead of the URL's search params. This is a modification to code that already exists and already works, not a rewrite — each of `functions/api/admin/manuscripts.js`, `functions/api/admin/conferences.js`, and `functions/api/admin/conferences/[id].js` needs this one change to its `authorized()` function, and `admin.html`'s fetch calls need the header added. The token itself continues to live in the browser's `sessionStorage` exactly as it does today (acceptable for a single-secretariat tool — it clears when the tab closes), and `Access-Control-Allow-Origin: *` on the API remains safe to keep exactly as configured today, since this is a bearer token read explicitly from a header, never an ambient credential like a cookie that a wildcard origin could silently ride along with.

**Not added, and why:** a CAPTCHA service (e.g. Cloudflare Turnstile) on the manuscript and contact forms. The existing honeypot field already in both forms is a reasonable, zero-dependency first line of defense, and there is no evidence of an actual spam problem to justify adding a new service and a new secret key for it. If spam becomes a real, observed problem after launch, Turnstile is a small, well-scoped future addition — not something to build speculatively now. Similarly, no login rate-limiting system is added: the actual risk this protects against (someone guessing a long, random `ADMIN_TOKEN` by brute force) is already adequately mitigated by the token simply being long and random, and building real rate-limiting infrastructure (Cloudflare Durable Objects, or an external service) for a single-secretariat internal tool would be disproportionate complexity against the actual threat.

**Uploads.** File-type and size validation (PDF/DOC/DOCX only, 20MB maximum) already exists and is already enforced on the server, inside the Function itself — not only in the browser, which could be bypassed. Confirmed correct as already built; no change needed.

**Personal data.** Names, emails and abstracts submitted through the manuscript and contact forms are personal data. Confirmed as already correctly scoped in the existing code: the public `/api/manuscripts` endpoint returns only `id, title, authors, conference, file_name, submitted_at` — it does not return email or abstract text to the public. Only the token-protected `/api/admin/manuscripts` endpoint returns the full record, including email. The new `messages` table follows the same rule: no public endpoint ever reads from it — it is admin-only from the start.

### Services needing an account, a payment, or a secret key from you

- **A transactional email account**, for every email specified in Section 6 (manuscript confirmation and status updates, contact message notification and confirmation). Recommended: **Resend** — it has a generous free tier for a low-volume academic site, and its API is a single plain HTTP request, which fits the no-build-step, no-SDK-dependency constraint exactly (no npm package to install, just a `fetch()` call from inside a Pages Function). You will need to create a Resend account, verify a sending domain (or use their default while `amso.unilag.edu.ng`'s own domain is being verified, as a temporary fallback), and provide the API key as a new Cloudflare Pages environment variable, `RESEND_API_KEY`, alongside the existing `ADMIN_TOKEN`.
- **Nothing else new.** The Descent system, the 404 page, and every other item in this document run entirely on the Cloudflare account, D1 database, and R2 bucket you already have — no new Cloudflare product, and no payment processor (not needed, since Workflow 3 confirms conference registration stays external and no payment flow is being built).

---

## 8. Quality targets

### Speed targets

Test configuration: Chrome DevTools or Lighthouse, mobile device emulation, "Slow 4G" throttling (a standard, reproducible profile — roughly 1.6Mbps down, 750Kbps up, 400ms round-trip latency), on a mid-tier device CPU throttling profile (4x slowdown), matching an ordinary Android phone on mobile data rather than the developer's own machine.

| Metric | Target | Applies to |
|---|---|---|
| First Contentful Paint | Under 1.8s | Every page |
| Largest Contentful Paint | Under 2.5s | Every page |
| Total Blocking Time | Under 200ms | Every page |
| Cumulative Layout Shift | Under 0.1 | Every page |
| Total transferred page weight, first load | Under 1.2MB | Home (the heaviest page, due to the Descent system and its imagery) |
| Total transferred page weight, first load | Under 400KB | Every other page |

**What loads first:** the raw HTML document already contains the header, the hero headline, subheadline, and buttons as real text in the markup — none of this is injected by JavaScript, and none of it waits for a font or a script to become visible. Google Fonts continue to load with `font-display: swap` (already the case today), so text appears immediately in a fallback system font and swaps to Playfair Display/Inter/JetBrains Mono once loaded, rather than staying invisible while fonts download. The Descent curve's SVG element is empty in the raw HTML and is only populated with its path data by JavaScript after the page's critical text has already rendered — the curve is secondary content, never a blocker.

### What appears if JavaScript fails

The Descent curve and point are both created entirely by JavaScript — neither exists in the raw HTML at all. With JavaScript disabled or blocked, the Home page is simply a normal, static page: every scene's headline, text, and buttons appear in plain, ordinary document flow, in the same reading order described in Section 3, with standard spacing instead of basin dips, and with no curve, no point, and no equation labels anywhere. This is not a degraded experience to apologize for — it is a complete, readable page, exactly as Section 1's "never require JavaScript" rule requires. No 3D is used anywhere on the site, so there is no separate 3D-failure case to design for.

### Accessibility

- **Contrast:** every page must score 100 on Lighthouse's Accessibility audit, and must pass a manual spot-check with axe DevTools on each of the 7 home-page scenes specifically (the one place contrast is checked against a changing background rather than a fixed one, per the note already flagged in Section 2).
- **Keyboard use:** every interactive element — every nav link, every button, every form field, and the "Skip the story" control — must be a real, semantic `<a>`, `<button>`, or form element, never a `<div>` or `<span>` with a click handler attached. Tab order must follow the visual reading order on every page, and every element must be operable with Enter or Space, not only a mouse click.
- **Screen readers:** the Descent curve, the point, and every equation label are decorative and thematic, not informational, and must be marked `aria-hidden="true"` so a screen reader user is never read a fragment like "undefined" or a bare year out of context. The actual content of each scene (headline, subheadline, body text) must remain in normal DOM reading order — visual repositioning for the basin layout must be done with layout properties that do not alter source order, so a screen reader experiences the page as a normal, linear document matching Section 3's text, just without the visual motion.
- **Reduced motion:** fully specified already in Section 2 and Section 4 — every animation on the site has a stated reduced-motion fallback; nothing further is needed here beyond confirming it during testing.

### Search engines and social sharing

- Every existing page keeps its current, already-correct `<title>`, meta description, and Open Graph/Twitter Card tags (added in earlier work) — unchanged.
- The new 404 page gets its own title, "Page Not Found | AMSO", and must be saved as a file named exactly `404.html` at the site's root — Cloudflare Pages automatically serves this file, with a real HTTP 404 status code, for any unmatched URL. A nice-looking error page that still returns status 200 would be invisible to search engines as an error and must be avoided.
- The Home page gets one new, dedicated social-sharing image, replacing the logo-based one it currently shares with every other page: a static 1200×630px PNG showing the Descent curve and point alongside the headline "Every Problem Has a Lowest Point," saved as `assets/img/og-home.png`. Every other page continues using the existing logo-based social image, unchanged.

### Screen sizes and browsers to test

| Category | Sizes / browsers |
|---|---|
| Phone | 360×800 (a typical budget Android width) and 390×844 (a typical larger/iPhone-class width) |
| Tablet | 768×1024 |
| Desktop | 1280×800, 1440×900, and 1920×1080 |
| Browsers | Chrome (latest, both Android and desktop), Safari (latest, both iOS and macOS), Firefox (latest, desktop), and **Samsung Internet** (latest) — included deliberately rather than as an afterthought, since Samsung devices with Samsung Internet as the default browser are common among the Nigerian and West African audience named as this site's core audience in Section 1 |

---

## 9. Build order

### Stage 0 — Prototype: the Opening scene, standalone (approval required before anything else is built)

**What gets built:** Scene 0 only (The Opening, Section 3), as its own isolated page — the headline, subheadline, primary button, skip control, and the full Opening Descent signature moment: the curve drawing itself in sync with scroll, the point being born at its tip. Built with the new visual-system tokens from Section 2 (colors, fonts, the Deep Navy Wash gradient). Nothing else on the site is touched yet — not the rest of the home page, not any other page.

**How to check it is finished:** open the prototype on a real or emulated phone (390×844) and on desktop (1440×900); scroll slowly and confirm the curve's drawn length tracks scroll position exactly, including scrolling back up to confirm it retracts; confirm the skip control is visible immediately and reachable by keyboard Tab; confirm the page is still fully readable with JavaScript disabled; confirm a reduced-motion browser setting shows the fully-drawn curve with a stationary point and no animation.

**What you must approve:** whether this single scene feels like the "unforgettable first screen" described in Section 1, before any further stage begins. This is the one mandatory stop-and-check point in the whole build — every later stage assumes this one was approved as-is, or approved with specific, named changes.

### Stage 1 — Visual system foundations, site-wide

**What gets built:** the new and changed parts of Section 2 applied across every existing page: the new CSS color tokens and JetBrains Mono font load; standardized 8px form-input radius; the new keyboard-focus, disabled, and loading states for buttons, form fields, cards, and nav links; every emoji icon replaced with a hand-authored inline SVG line icon; the new skeleton-to-content fade (Section 4, row 16). None of this depends on the Descent system, so it can be built and shipped independently and immediately improves every page, including the ones with no new Descent content at all (Journal, Membership, Contact, Admin).

**How to check it is finished:** Tab through every page using only the keyboard and confirm a visible gold focus ring appears on every interactive element; trigger a loading state on at least one button on Archive, Contact, and Admin and confirm the spinner (or, under reduced motion, the static ellipsis) appears; confirm no emoji characters remain anywhere on the site; confirm the Conferences and Archive pages' loading-to-loaded transition now fades rather than swapping instantly.

**What you must approve:** nothing requires your approval at this stage specifically — it is a direct implementation of decisions already made and approved in Sections 1–2 of this document.

### Stage 2 — The rest of the home page

**What gets built:** Scenes 1 through 6 (Section 3), completing the full Descent system: The Climb, the Who We Are and Research Focus basins, the Conference Basin Cascade (signature moment 2), the Journal basin, and The Settling (signature moment 3). This stage only begins once Stage 0 is approved, since it reuses and extends that same curve-and-point mechanism rather than building a second one.

**How to check it is finished:** scroll the complete home page start to finish on phone and desktop and confirm every scene matches its Section 3 description at the 0/25/50/75/100% checkpoints; confirm the three signature moments are visibly, meaningfully different from each other and from the quieter basin transitions, per Section 4; confirm every equation label appears and fades at the correct point and is marked `aria-hidden`; confirm the whole page still meets the Section 8 speed targets with the complete Descent system in place, not just the Stage 0 prototype's lighter version.

**What you must approve:** the complete home page experience, end to end, before Stage 3 begins.

### Stage 3 — Every other page's distinctive detail, plus the 404 page

**What gets built:** the one distinctive static visual idea specified for each of About, Conferences, Journal, Archive, Membership, and Contact in Section 5, and the new 404 page built from scratch.

**How to check it is finished:** visit each page and confirm its one distinctive detail is present and matches its Section 5 description exactly, with nothing added beyond what is specified there (these pages must stay calm and fast, per Section 1); visit a deliberately broken URL on the live site and confirm the 404 page appears with a real HTTP 404 status (checked via browser DevTools' Network tab, not just by how the page looks).

**What you must approve:** quick visual confirmation of each page's one new detail — this stage is low-risk and narrow in scope, so a single combined review across all pages is reasonable rather than one approval per page.

### Stage 4 — New backend: messages, email, and the admin auth fix

**What gets built:** the `messages` D1 table (via `migration-messages.sql`); the new `functions/api/contact.js` Function handling the Contact form's server-side submission; the new admin Messages tab; Resend integration for all emails specified in Section 6 (manuscript confirmation and notification, status-change notification, contact confirmation and notification); the 350-word abstract word-count validation on the Archive form; and the admin-token security fix from Section 7 (moving from a URL query parameter to an `Authorization` header).

**How to check it is finished:** submit a real test manuscript and confirm both the author and the secretariat notification address receive the correct emails with the correct wording from Section 6; submit a real test contact message and confirm the same; approve and reject a test manuscript from Admin and confirm the status-change email arrives with the correct wording; confirm the existing `manuscripts` and `conferences` tables and their data are completely unaffected by this stage (query them directly in the D1 console before and after, and confirm the row counts and contents match); confirm the Admin page still works correctly after the token is moved to a header, including a deliberate test with a wrong token to confirm it is still rejected.

**What you must approve:** that you have created the Resend account and provided the `RESEND_API_KEY` (this stage cannot be completed without it — see Section 10); after that, a review of the actual received test emails, to confirm their wording matches what you expect before this stage is considered done.

### Stage 5 — Quality pass

**What gets built:** nothing new — this stage is entirely verification against Section 8: a Lighthouse run on every page against the stated speed targets; a full keyboard-only pass through every page; an axe DevTools accessibility check on all 7 home-page scenes specifically; manual testing across every screen size and browser listed in Section 8's matrix, including Samsung Internet specifically; confirmation that the reduced-motion fallback is correct for every animation in Section 4's table, not only the three signature moments.

**How to check it is finished:** every numeric target in Section 8 is met, in writing, with the actual measured numbers recorded against each target rather than a pass/fail judgment call.

**What you must approve:** the final measured numbers, before Stage 6.

### Stage 6 — Deployment

**What gets built:** nothing new — this stage is pushing the finished work live: push to the GitHub repository (triggering Cloudflare Pages' automatic deploy); run `migration-messages.sql` in the D1 console; set the new `RESEND_API_KEY` and the updated `ADMIN_TOKEN`-related environment variables in the Cloudflare Pages project settings; re-upload the complete, current set of static files to `amso.unilag.edu.ng` via WinSCP, exactly as done for every previous update to that server.

**How to check it is finished:** load both `amso-website-project.pages.dev` and `amso.unilag.edu.ng` side by side and confirm they are identical; confirm the cross-origin API calls from the university-server copy still succeed (the existing CORS setup from the pre-Descent work is unaffected by anything in this document and needs no changes).

**What you must approve:** final sign-off that both live URLs are correct and match, which ends the build.

---

## 10. Missing items

### Every [TO CONFIRM] fact

None. Checked directly against the whole document before writing this section (`grep -n "TO CONFIRM"` against the file returns nothing). Every fact used anywhere in Sections 1–9 is one of two things: already real, existing content from the live site (conference history, journal description, stats, officer names, contact details), or an explicit decision I made myself where you left a question open, stated as a decision rather than a placeholder — per your own instruction to decide rather than leave options open. The open decisions that are still worth your explicit yes/no, rather than facts I invented, are listed below instead.

### Questions only you can answer

Carried forward and consolidated from earlier sections, plus one new one:

1. Does "Begin the Descent" read right as the primary button label, or is a plainer "Explore AMSO" better for a first-time professor visitor? (Section 1)
2. Is it correct that "Skip the story" should jump straight to the About page, rather than further down the same home page? (Section 1)
3. **The biggest one:** Section 6 decided, because it was never asked for, that no member login/account system and no online payment processing are being added anywhere in this redesign — conference registration stays an external link, and "joining" stays an informational page ending in a contact message. If this assumption is wrong and you actually do want either of those, say so now — both are substantial, separate pieces of work, not a small addition to an existing stage.
4. Are you comfortable creating a Resend account and providing an API key (Section 7), or would you prefer a different transactional email provider, or no automated email at all (in which case Stage 4's email portions are simply dropped, and manuscript/contact submissions remain database-only, as they are today)?

### Files, photos, and accounts you need to provide

- **Dr./Prof. Fasina's photo**, for the About page's "Past & Present Presidents" section — flagged as missing since earlier work on this project and still not provided; the existing `onerror` handling means the page does not break without it, but the photo is absent from the live site right now.
- **A Resend account and its API key**, set as the `RESEND_API_KEY` environment variable in the Cloudflare Pages project — required for every email in Section 6; without it, Stage 4 cannot be completed as specified (see the fallback below if you'd rather not set this up).
- Nothing else. No new logos, no new brand assets, and no new written copy are needed from you — every piece of copy in Sections 1, 3, and 5 was written as part of this document, and the logo/photos/buttons already in use are kept exactly as they are, per your original instruction.

**Builder-created, not needed from you:** the new Home page social-sharing image (`assets/img/og-home.png`, Section 8) is generated during the build itself and shown to you for approval alongside Stage 2 — it does not need to be supplied in advance.

### Biggest risks, and a simpler fallback for each

1. **Risk:** the scroll-driven curve system could feel janky on a genuinely low-end Android phone, even though it is deliberately lightweight (no 3D, no animation library). **Fallback:** if Stage 5's real-device testing shows this, reduce the Descent system to only the two scroll-tied signature moments that bookend the page — The Opening Descent and The Settling — and make every basin in between a simple CSS fade/reveal with no live curve-following, which is far cheaper to compute and still keeps the two moments that matter most.
2. **Risk:** email sending (Resend) fails, is misconfigured, or you decide not to set it up. **Fallback:** every email in Section 6 is built to fail gracefully — if `RESEND_API_KEY` is missing or a send fails, the manuscript or contact record is still saved to the database and the visitor still sees their normal success message; only the email itself is silently skipped and logged for the admin to notice, rather than the whole submission failing. Email is an enhancement on top of a workflow that already works without it, not a new dependency the workflow requires.
3. **Risk:** the Cloudflare deployment and the manually-uploaded `amso.unilag.edu.ng` copy drift out of sync over time, since one updates automatically on every push and the other requires a manual WinSCP upload. **Fallback, available now:** Stage 6's side-by-side check catches this at each deployment. **Simpler fix, worth considering separately, later:** ask the university's IT team whether `amso.unilag.edu.ng` can instead be pointed at the Cloudflare Pages deployment via DNS, which would remove the manual upload step entirely — this is optional, out of scope for this redesign, and not something to pursue unless the manual process becomes a real recurring problem.
4. **Risk:** moving the admin token from a URL parameter to a request header (Section 7) means any bookmarked Admin link with `?token=...` in it stops working. **Fallback:** this has low real impact — the token already has to be re-entered in a fresh browser tab today, since it is only kept in `sessionStorage` — but it is worth knowing before Stage 4, not discovering afterward.
5. **Risk:** the equation-label wording (Sections 1 and 3) reads as too whimsical to some reader, despite the reasoning in this document. **Fallback:** the labels are a thin, separate layer on top of the curve mechanism, not fused into it — the wording can be swapped for plainer captions at any time without touching any animation code.

### Final completeness check

Before closing this document: every page named anywhere in this brief (Home, About, Conferences, Journal, Archive, Membership, Contact, Admin, and the new 404) is fully described in Section 3 or Section 5; every animation named anywhere (including all 3 signature moments and the 17 quieter ones) is in Section 4's table; every workflow named in your original request (becoming a member, submitting a manuscript, conference registration, sending a contact message, and admin review of manuscripts and conferences) is fully specified in Section 6; and every button given a label anywhere in this document is consistent with where that same button is described in Section 3 or Section 5. Nothing has been left for a later section that was supposed to be covered in an earlier one.

---

*(End of document. AMSO-REDESIGN-BRIEF.md is now complete, Sections 1–10.)*
