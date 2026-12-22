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

---

*(End of Sections 1–2, revised. Say "continue" for Section 3: the Home Page Storyboard.)*
