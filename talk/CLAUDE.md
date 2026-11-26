# Talk slides — CLAUDE.md

The talk is a single self-contained HTML file: `talk/index.html`. No build step, no framework — edit it directly and reload in the browser.

Preview via the project's dev server (port 8731):
```
python3 -m http.server 8731
```
Then open `http://localhost:8731/talk/`.

---

## Architecture

**All CSS and JS is inline** in `index.html`. The deck is a full-viewport flex container (`.deck > .track > .slide`). Navigation moves the track with `transform: translateX(-N * 100%)`.

```
.deck            — overflow:hidden, full viewport
  .track         — flex row, transitions on transform
    .slide×5     — flex:0 0 100%, full height
```

**Transition:** `0.45s cubic-bezier(0.65, 0, 0.35, 1)` push. An `isAnimating` flag (reset after 460ms) prevents rapid-fire skipping.

**Navigation inputs:**
- Keyboard: `←` `→` `↑` `↓` `Space` `PageUp/Down` `Home` `End`
- Touch: swipe horizontally, threshold 40px, ignored if vertical swipe dominates
- Click: left/right 20% tap zones (`.tap-prev` / `.tap-next`)
- Dots: `.nav-dots` → `goTo(i)` on click

**UI chrome (all `position:fixed`):**
- `.progress-bar` — 2px top bar, width = `(slide+1)/total * 100%`
- `.counter` — top-right, e.g. `1 / 5`
- `.nav-dots` — bottom-centre dot row
- `.key-hint` — bottom-left keyboard hint, hidden on mobile

---

## Design tokens (CSS custom properties on `:root`)

```css
--bg:            #0A0A0A   /* near-black background */
--panel:         #121212
--ink:           #F5F3EF   /* off-white text */
--ink-dim:       #9A9A9A   /* secondary text */
--ink-faint:     #6A6A6A   /* tertiary / rules */
--rule:          #242424   /* divider lines */

/* Category accent colours */
--cat-output:         #3D8BFF   /* Output Risks */
--cat-process:        #FFD100   /* Process Distortion */
--cat-overtrust:      #FF6B00   /* Overtrust */
--cat-deskilling:     #FF3B30   /* Deskilling */
--cat-accountability: #B8B8AE   /* Accountability */

--font-display: "Big Shoulders Display", Impact, sans-serif
--font-body:    "JetBrains Mono", ui-monospace, monospace
```

Sizes use `clamp(min, fluid, max)` throughout so the deck scales from phone to projector without media queries (except for the closing slide's column/row flip at 639px and hiding the key-hint on mobile).

---

## Hazard stripe

Each slide starts with a `.stripe` div. The colour is set per-slide via `--accent`:

```html
<div class="stripe" style="--accent: var(--cat-process)"></div>
```

Default `--accent` falls back to `var(--ink)` (white). The stripe is `10px` tall (6px on mobile).

---

## Moth mark (Slide 1)

The moth on the title slide is an `<img>` tag pointing at the **local** `moth-icon.svg` (a copy inside the `talk/` folder). The SVG has an opaque background rect, so a CSS mask approach does **not** work (the rect makes the entire mask area solid). Use `<img>` only.

```html
<img class="moth-mark" src="moth-icon.svg" role="img" alt="AI Traps moth mark">
```

---

## Spectrum layout (`.slide--spectrum`)

A horizontal spectrum line with labelled emoji dots. Used for the audience "where do you stand?" slides (slides 2–3).

### HTML structure

```html
<section class="slide slide--spectrum">
  <div class="stripe" style="--accent: var(--cat-output)"></div>
  <div class="slide__body">
    <h2 class="slide-heading">Slide heading</h2>
    <div class="spectrum">
      <div class="spectrum__track"></div>
      <div class="spectrum__point" style="--pos: 0%">
        <div class="spectrum__dot">🤮</div>
        <span class="spectrum__label">Anti-AI</span>
      </div>
      <!-- repeat for each point -->
    </div>
  </div>
</section>
```

Each `.spectrum__point` is absolutely positioned along the track via `--pos` (0%–100%). The dot sits centred on the line; the label hangs below.

### Key CSS

```css
.spectrum__point {
  position: absolute;
  top: 50%;
  left: var(--pos);
  transform: translateX(-50%);
  display: flex;
  flex-direction: column;
  align-items: center;
}
.spectrum__dot {
  width: 72px; height: 72px;
  margin-top: -36px;          /* centres dot on the track line */
  border-radius: 50%;
  background: var(--bg);
  border: 2px solid var(--ink);
  display: flex; align-items: center; justify-content: center;
  font-size: 48px; line-height: 1;
}
```

### Instant reveal transitions

Slides 2→3 (spectrum with 2 points → spectrum with 4 points) use an **instant** (no-animation) transition so the line appears to gain points rather than the whole slide sliding in. This is handled in `goTo()` via a `noAnim` flag.

---

## Progressive reveal slides

Some consecutive slides show the same content with more items revealed. Transitions between them are instant (no slide animation). Currently used for:

- **Bio slides (3 slides):** 2016–2020 only → 2016–2023 → full timeline
- **Spectrum slides (2 slides):** 2 endpoints → 4 points

### Instant transition logic in `goTo()`

```js
const noAnim = (current === 1 && index === 2) || (current === 2 && index === 1)
            || (current === 3 && index === 4) || (current === 4 && index === 3)
            || (current === 4 && index === 5) || (current === 5 && index === 4);

if (noAnim) track.style.transition = 'none';
track.style.transform = `translateX(${-index * 100}%)`;
if (noAnim) {
  requestAnimationFrame(() => { track.style.transition = ''; isAnimating = false; });
} else {
  setTimeout(() => { isAnimating = false; }, 460);
}
```

Update the `noAnim` pairs whenever reveal slides are added or reordered.

---

## Bio timeline reveal

The bio is split across 3 slides. Items not yet revealed show a **dimmed year only** (no event text):

```html
<!-- Dimmed / not-yet-revealed item -->
<div class="timeline-item">
  <span class="timeline-year" style="opacity:0.3">2025</span>
  <span class="timeline-event"></span>
</div>

<!-- Visible item -->
<div class="timeline-item">
  <span class="timeline-year">2025</span>
  <span class="timeline-event">AI-powered art installation collab for Kochi Biennale</span>
</div>
```

**Important:** `align-items: flex-start` (not `baseline`) on `.timeline-item`, with matching `font-size` and `line-height` on both `.timeline-year` and `.timeline-event`, keeps year positions stable across reveal slides regardless of whether the adjacent event text is present.

---

## Background paintings on quote slides

Three quote slides have full-width background paintings at 30% opacity. The image sits behind the text using z-index stacking.

### HTML structure

```html
<section class="slide slide--quote">
  <div class="stripe" ...></div>
  <div class="slide-bg">
    <img src="images/blacksmith.jpg" alt="" aria-hidden="true"
         style="transform: translateY(10%)">  <!-- optional vertical offset -->
  </div>
  <p class="slide-bg-attr">Woodcut by Jost Amman (1568)</p>
  <div class="slide__body">
    <!-- quote content -->
  </div>
</section>
```

### Key CSS

```css
.slide--quote .slide-bg {
  position: absolute; inset: 0;
  display: flex; align-items: center;
  pointer-events: none; z-index: 0;
}
.slide--quote .slide-bg img {
  width: 100%; height: auto;
  display: block; opacity: 0.3;
}
/* text must be above the image */
.slide--quote .slide__body { position: relative; z-index: 1; }

.slide--quote .slide-bg-attr {
  position: absolute;
  bottom: clamp(1rem, 2.5vh, 1.75rem);
  right: clamp(1rem, 2.5vw, 2rem);
  font-family: var(--font-body);
  font-size: 0.7rem;
  color: #fff; opacity: 0.5;
  z-index: 1; letter-spacing: 0.04em;
}
```

Use `style="transform: translateY(N%)"` on the `<img>` to shift the image vertically per slide (positive = down). Current offsets: blacksmith 0%, prince +10%, tailor +10%.

---

## Quote attribution colours

Quote author name uses `color: #CCC`; source/publication uses `color: #BBB` (slightly dimmer). Apply inline on the relevant `<span>` elements inside `.quote-attr`.

---

## Authoring workflow — outline.md → index.html

`outline.md` is the **source of truth** for slide content. Write slides there, then ask Claude to sync to `index.html`.

### outline.md format

Each slide is separated by `---`. The heading line carries layout and accent tags:

```markdown
---
# Slide heading [layout: name] [accent: token]
Body content…
```

- **`[layout: name]`** — which slide template to use (see table below)
- **`[accent: token]`** — stripe colour; one of `ink`, `output`, `process`, `overtrust`, `deskilling`, `accountability` (maps to the CSS custom properties)

### Available layouts

| `[layout: X]` | HTML class | Description |
|---|---|---|
| `title` | `.slide--title` | Big hero title, moth mark, subtitle, byline |
| `bio` | `.slide--bio` | Heading + timeline list (year, event, optional `current` marker) |
| `spectrum` | `.slide--spectrum` | Heading + horizontal spectrum line with emoji dots |
| `quote` | `.slide--quote` | Full-bleed blockquote with attribution |
| `overview` | `.slide--overview` | Intro text + multi-row list (`name \| tagline \| count`) |
| `section` | `.slide--section` | Category name + large accent stripe — section transition slide |
| `content` | `.slide--content` | Heading + body text / bullet points |
| `columns` | `.slide--columns` | Heading + 2/3/4 equal columns, each with title and body |
| `closing` | `.slide--closing` | URL, social handles, QR code |

### overview rows

Use pipe notation in the outline — Claude converts each row to a `.layer-row`:

```
- Output Risks | What comes out is compromised. | 3
```

### columns layout

Add `[cols: 2]`, `[cols: 3]`, or `[cols: 4]` to control the grid. Each `###` heading starts a new column:

```markdown
# Output Risks [layout: columns] [accent: output] [cols: 3]

### Hallucination
AI confidently states things that are factually wrong.

### Homogenisation
Outputs converge on the same average style.

### Hidden Bias
Training data encodes biases that surface invisibly.
```

The column top-border picks up `--accent` automatically (same colour as the stripe). On narrow screens: 3–4 cols collapse to 2, then to 1 at very small widths.

The HTML structure Claude generates from this:

```html
<section class="slide slide--columns">
  <div class="stripe" style="--accent: var(--cat-output)"></div>
  <div class="slide__body">
    <h2 class="slide-heading">Output Risks</h2>
    <div class="col-grid" data-cols="3" style="--accent: var(--cat-output)">
      <div class="col-item">
        <h3 class="col-title">Hallucination</h3>
        <p class="col-body">AI confidently states things that are factually wrong.</p>
      </div>
      <!-- repeat for each ### -->
    </div>
  </div>
</section>
```

### spectrum layout

Each row is `emoji Label | position%`. Position is a percentage along the track (0% = left, 100% = right):

```markdown
# Where do you stand on the AI spectrum? [layout: spectrum] [accent: ink]
- 🤮 Anti-AI | 0%
- 😍 Pro-AI | 100%
```

Add `[reveal]` to mark this slide as the second in an instant-transition reveal pair (the previous slide should have fewer points and the same heading).

### bio timeline

List items become `.timeline-item` rows. Mark the current/last item with `(current)`. For progressive reveal slides, add `[reveal: N/total]` and use `(dimmed)` for items not yet shown:

```
- 2026 (current): Conducted AI workshops & lead AI adoption at work
- 2025: (dimmed)
```

Consecutive bio reveal slides (and spectrum reveal pairs) use instant transitions — update the `noAnim` pairs in `goTo()` when these slide indices change.

### quote with background image

Add `[bg: filename.jpg]` to place a painting behind the quote at 30% opacity. Use `[bg-offset: N%]` to shift the image down from centre (positive = down):

```markdown
# "Quote text." [layout: quote] [accent: process] [bg: blacksmith.jpg]
— Author (Source, Year)
Painter credit: Woodcut by Jost Amman (1568)
```

The `Painter credit:` line becomes the `.slide-bg-attr` attribution text in the bottom-right corner.

### Syncing to index.html

After editing `outline.md`, ask: **"sync outline to index.html"**. Claude will:
1. Add/remove/reorder `<section>` slides to match the outline
2. Update `const TOTAL` in the `<script>`
3. Update the `.nav-dots` button count

---

## Adding a slide manually

1. Add a `<section class="slide slide--yourname">` inside `.track`.
2. Put a `.stripe` div at the top (set `--accent` to a category colour or `var(--ink)`).
3. Add a `.slide__body` div with your content inside.
4. Update `const TOTAL` in the `<script>` to the new count.
5. Add a matching `.dot` button inside `.nav-dots`.

---

## OG image

The source for the social-preview thumbnail is `playground/og-image.html` — a fixed 1200×630 HTML page with the same stripe/moth/title design but yellow accents. To regenerate `og-image.png` after edits:

```
# From project root (server must be running on 8731)
cd /path/to/scratchpad
node capture-og.mjs   # uses playwright; run npm install playwright first if missing
```

The capture script points to `http://localhost:8731/playground/og-image.html` and writes `og-image.png` to the project root.
