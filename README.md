# Modern CSS Landing Pages

Three landing pages written in **plain HTML and CSS**, each built to show off modern CSS features that now work in every major browser. No frameworks, no build step and almost no JavaScript.

**Live demo:** enable GitHub Pages for this repo (Settings → Pages → Deploy from branch → `main` / root) and open `index.html`.

| Page | Style | Modern CSS features |
|------|-------|---------------------|
| [Pulse Analytics](pulse-analytics/) | Dark SaaS product page | Container queries, `:has()` pricing toggle, scroll-driven reveal animations, `oklch()` and `color-mix()`, exclusive `<details name>` accordion |
| [Ember & Oak](ember-oak/) | Warm restaurant page | Popover API with `@starting-style` enter/exit transitions, `:has()` menu tabs, `subgrid`, `light-dark()` colour scheme, scroll-snap gallery |
| [Stride Fitness](stride-fitness/) | Bold mobile-app page | `@property` animated progress rings, `scroll()` reading progress bar, container query units (`cqi`), CSS counters, bento grid |

## What each feature does here

- **Container queries**: the dashboard mock-up switches from one to three columns based on *its own* width, not the screen's.
- **`:has()`**: the Monthly / Yearly switch and the restaurant menu tabs are plain radio buttons. CSS reads which one is checked and shows the right content, so no JavaScript is needed.
- **Scroll-driven animations**: feature cards fade up as they enter the viewport, and the fitness page has a progress bar tied to scroll position. Both are wrapped in `@supports` and respect `prefers-reduced-motion`.
- **Popover API + `@starting-style`**: the "Book a table" sheet opens and closes with a smooth transition, closes on <kbd>Esc</kbd> or outside click, and needs zero JavaScript.
- **`subgrid`**: dish titles, descriptions and prices line up across every card even when text lengths differ.
- **`@property`**: registering `--p` as a number lets a `conic-gradient` progress ring animate smoothly.
- **`light-dark()`**: the restaurant page follows the visitor's light or dark system setting from one set of colour variables.
- **Native CSS nesting** is used throughout instead of a preprocessor.

## Accessibility

- Semantic landmarks (`header`, `nav`, `main`, `footer`) and real form controls
- Visible `:focus-visible` styles on every interactive element
- Motion is reduced or removed when `prefers-reduced-motion` is on
- Colour contrast checked on text and buttons

## Run locally

Just open `index.html` in a browser, or serve the folder:

```bash
npx serve .
```

## Browser support

Tested in current Chrome, Edge, Firefox and Safari. Features that are newer (scroll-driven animations, `@starting-style`) are progressive enhancements: browsers without them still show the full page, just without the animation.

---

All brands on these pages are fictional and made for this demo.
