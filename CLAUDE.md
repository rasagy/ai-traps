# AI Traps — CLAUDE.md

@README.md

---

## Folder structure

```
/
├── index.html          # Main website — the AI Traps reference site
├── data/
│   ├── content.json    # Source of truth for all 16 traps
│   ├── moth-icon.svg   # Favicon / moth mark SVG
│   └── Moth-reference.svg
├── css/
│   ├── tokens.css      # Design tokens (colours, type scale)
│   ├── layout.css      # Page / section layout
│   └── components.css  # UI components (cards, detail panels, refs)
├── js/
│   └── enhance.js      # Progressive-enhancement JS (hash nav, copy button)
├── talk/               # Talk slides — separate sub-project
│   ├── CLAUDE.md       # Talk-specific contribution guide
│   ├── index.html      # Current talk slides
│   ├── outline.md      # Talk outline (source of truth for slides)
│   └── ddn-2026-10-23/ # Archived v2 talk
├── v1/                 # Archived v1 site
├── references/         # Research docs, build specs, per-trap deep content
│   └── deep-content/   # One .md per trap (e.g. AC-01.md, DS-02.md)
├── playground/         # Experiments (not deployed to production)
├── inspiration/        # Design inspiration assets
├── og-image.png        # Open Graph / social preview image
├── .nojekyll           # Tells GitHub Pages to skip Jekyll processing
└── README.md
```

No build step, no package.json, no framework. The site is vanilla HTML/CSS/JS, served directly from GitHub Pages.

To preview locally:
```
python3 -m http.server 8731
```
Then open `http://localhost:8731/`.

---

## How `index.html` is structured

The file is self-contained: it embeds an SVG sprite in `<defs>`, then renders the full site in one HTML document.

### SVG sprite (top of `<body>`)

An `<svg>` element with `display:none` holds all icon symbols:
- `#moth-mark` — moth logo
- `#warn-triangle` — filled warning triangle used in category headers and detail panels
- `#arrow-ne`, `#arrow-w`, `#arrow-e` — directional arrows
- `#icon-copy` — copy-link button icon
- `#icon-{trap-id}` — one pictogram per trap (e.g. `#icon-aesthetic-homogenisation`)

### Site header

Sticky nav with the site title and five category anchor links (01–05). Each link carries a coloured swatch dot.

### Category sections

One `<section id="{category-slug}" class="cat-section">` per category (5 total). Each section contains:

1. **Category header** — stripe, warning triangle, layer number, category name, tagline
2. **Card grid** — one `.trap-card` per trap in that category
3. **Detail articles** — one `.trap-detail` per trap, inline after the grid

### Trap card

```html
<a href="#{trap-id}" class="trap-card">
  <div class="trap-card__inner">
    <div class="trap-card__top">
      <span class="trap-card__code">OR-01</span>
      <div class="trap-card__icon"><svg aria-hidden="true" focusable="false"><use href="#icon-{trap-id}"/></svg></div>
    </div>
    <p class="trap-card__title">Trap Title</p>
    <p class="trap-card__short">One-line description.</p>
  </div>
  <div class="trap-card__arrow" aria-hidden="true"><svg><use href="#arrow-ne"/></svg></div>
</a>
```

### Trap detail panel

Each detail panel is a full-height overlay, opened by its hash (`#{trap-id}`), closed by clicking the backdrop or pressing Escape. It lives inside the same `<section>` as its category.

```html
<article id="{trap-id}" class="trap-detail" role="dialog" aria-labelledby="title-{code-lowercase}">
  <div class="trap-detail__panel">
    <div class="trap-detail__accent-bar"></div>
    <div class="trap-detail__head">
      <!-- category triangle, code, copy button, close link -->
      <span class="trap-detail__code">OR-01</span>
      <button type="button" class="trap-detail__copy" …>…</button>
      <a href="#{category-slug}" class="trap-detail__close" aria-label="Close">×</a>
    </div>
    <h3 id="title-{code-lowercase}" class="trap-detail__title">Trap Title</h3>

    <!-- 01 / Hazard Identification -->
    <div class="detail-section">
      <p class="detail-section__label">01 / Hazard Identification</p>
      <div class="detail-section__body">…</div>
    </div>

    <!-- 02 / Control Measures -->
    <div class="detail-section detail-section--control">
      <p class="detail-section__label">02 / Control Measures</p>
      <div class="detail-section__body">…</div>
    </div>

    <!-- 03 / References -->
    <div class="detail-section detail-section--refs">
      <p class="detail-section__label">03 / References</p>
      <div class="detail-section__body">
        <a href="URL" class="ref-row" target="_blank" rel="noopener noreferrer">
          <span class="ref-type">TYPE</span>
          <span class="ref-label">Description of work (Author, Year)</span>
          <svg class="ref-arrow" aria-hidden="true" focusable="false"><use href="#arrow-ne"/></svg>
          <span class="sr-only">opens in a new tab</span>
        </a>
        <!-- repeat for each reference -->
      </div>
    </div>

    <!-- Prev / Next navigation -->
    <nav class="detail-nav">
      <a href="#{prev-trap-id}" class="detail-nav-link detail-nav-link--prev">
        <svg …><use href="#arrow-w"/></svg>PREV: PREV TRAP TITLE
      </a>
      <a href="#{next-trap-id}" class="detail-nav-link detail-nav-link--next">
        NEXT: NEXT TRAP TITLE<svg …><use href="#arrow-e"/></svg>
      </a>
    </nav>
  </div>
  <div class="backdrop"></div>
</article>
```

### Reference row details

- `ref-type` — a specific type label, e.g. `Data-driven study`, `Systematic review`, `Book chapter`, `Industry report`
- `ref-label` — description-first format ending with `(Author, Year)`, HTML-escaping `&` as `&amp;`
- The `sr-only` span is required for screen-reader accessibility

---

## `data/content.json` — the source of truth

All trap content lives in `data/content.json`. Every trap has:

```json
{
  "id": "aesthetic-homogenisation",
  "code": "OR-01",
  "title": "Aesthetic Homogenisation",
  "category": "output-risks",
  "short": "Everything starts looking the same.",
  "description": "Hazard identification text…",
  "todo": "Control measures text…",
  "icon": "<svg>…</svg>",
  "references": [
    {
      "type": "Data-driven study",
      "label": "Description of paper (Author, Year)",
      "url": "https://…"
    }
  ]
}
```

**`content.json` and `index.html` are not automatically synced.** After editing `content.json`, the corresponding sections of `index.html` must be updated manually or with a script.

---

## Editing an existing trap

1. **Edit `data/content.json`** — update `description`, `todo`, `short`, `title`, or `references` for the relevant trap.

2. **Sync to `index.html`** — find the `<article id="{trap-id}">` element and update:
   - `.trap-card__short` — the `short` field
   - `.trap-detail__title` — the `title` field (also the `aria-labelledby` heading)
   - `01 / Hazard Identification` body — the `description` field
   - `02 / Control Measures` body — the `todo` field
   - `03 / References` body — replace all `.ref-row` elements to match the new references array
   - Also update the matching `.trap-card__title` and `.trap-card__short` in the card grid above

3. **Typographic conventions** — use curly quotes throughout:
   - `'` → `'` (U+2019) for apostrophes and single quotes
   - `"…"` → `"…"` (U+201C / U+201D) for double quotes

4. **For reference changes only**, it is faster to write a small Python script that uses regex anchored to `<article id="{trap-id}">` to replace just the refs block, rather than editing the HTML directly.

---

## Adding a new trap

Adding a trap requires changes in three places: `content.json`, the SVG sprite in `index.html`, and the trap's card + detail HTML in `index.html`.

### 1. Add to `data/content.json`

Add a new object to the array in the correct category order. Choose the next available code number for that category (e.g. `OR-04` if Output Risks currently ends at `OR-03`).

### 2. Add the SVG pictogram to the sprite

Inside the `<svg>` sprite near the top of `index.html`, add a new `<symbol>`:

```html
<symbol id="icon-{trap-id}" viewBox="0 0 48 48">
  <!-- SVG paths for the pictogram -->
</symbol>
```

The `trap-id` must be the hyphenated slug of the trap title, e.g. `aesthetic-homogenisation`.

### 3. Add the card to the category grid

In the correct `<section id="{category-slug}" class="cat-section">`, add a `.trap-card` anchor inside the `.cat-section__grid`:

```html
<a href="#{trap-id}" class="trap-card">
  <div class="trap-card__inner">
    <div class="trap-card__top">
      <span class="trap-card__code">XX-NN</span>
      <div class="trap-card__icon"><svg aria-hidden="true" focusable="false"><use href="#icon-{trap-id}"/></svg></div>
    </div>
    <p class="trap-card__title">Trap Title</p>
    <p class="trap-card__short">One-line description.</p>
  </div>
  <div class="trap-card__arrow" aria-hidden="true"><svg><use href="#arrow-ne"/></svg></div>
</a>
```

### 4. Add the detail article

After the card grid (still inside the same `<section>`), add the detail `<article>`. Copy an existing article as a template and update:
- `id` → `{trap-id}`
- `aria-labelledby` → `title-{code-lowercase}` (e.g. `title-or-04`)
- The close link `href` → `#{category-slug}`
- Hazard, Control, and References content
- Prev/next links: the new trap's prev points to the trap before it; its next points to the trap after it; also update the prev-trap's next link and the next-trap's prev link

### 5. Update prev/next links around the insertion point

The 16 traps form a single circular sequence across all categories. When inserting a new trap, update:
- The trap immediately before it: change its `detail-nav-link--next` href and label to point to the new trap
- The trap immediately after it: change its `detail-nav-link--prev` href and label to point to the new trap

---

## CSS architecture

- `css/tokens.css` — design tokens: colours (`--cat-output`, `--cat-process`, etc.), type scale, font families
- `css/layout.css` — page skeleton, section layout, header
- `css/components.css` — cards, detail panels, reference rows, nav links

Category accent colours (CSS custom properties on `:root`):
```
--cat-output:         #3D8BFF   /* Output Risks */
--cat-process:        #FFD100   /* Process Distortion */
--cat-overtrust:      #FF6B00   /* Overtrust */
--cat-deskilling:     #FF3B30   /* Deskilling */
--cat-accountability: #B8B8AE   /* Accountability */
```

---

## JS behaviour (`js/enhance.js`)

The site works fully without JavaScript. `enhance.js` adds:
- **Hash navigation** — opens/closes detail panels via `hashchange`; handles deep links on page load
- **Scroll lock** — freezes body scroll while a detail panel is open
- **Focus management** — traps Tab inside the open panel; returns focus to the triggering card on close
- **Click-outside-to-close** — clicking the `.backdrop` or the `<article>` element itself closes the panel
- **Copy-link button** — copies `origin + pathname + #trap-id` to the clipboard; shows a "Copied" label for 1.5 s
- **Keyboard shortcuts** — `Escape` closes; `←` / `→` navigate prev/next traps

---

## Talk slides

The `talk/` folder is a separate sub-project. See [`talk/CLAUDE.md`](talk/CLAUDE.md) for how to edit slides, the `outline.md` authoring workflow, and how to add new slides.
