# AI in Geoscience: An Introduction for the Jackson School

Slides for a one-hour, non-technical introduction to artificial intelligence in geoscience research, teaching, and academic work. The talk is for all Jackson School of Geosciences students, staff, and faculty, and assumes no prior AI experience.

The deck is built with [Quarto](https://quarto.org) and [reveal.js](https://revealjs.com), and is published to GitHub Pages on every push to `main`.

## Working on the slides

Install [Quarto](https://quarto.org/docs/get-started/) 1.11.9 or newer; nothing else is required. Then:

```bash
quarto preview      # live-reloading preview in your browser
quarto render       # build the static site into _site/
```

| File | Purpose |
|---|---|
| `index.qmd` | The deck. Each `##` heading starts a slide, and each `#` heading is an orange section divider. |
| `_quarto.yml` | reveal.js settings: 16:9 canvas, footer, slide numbers, logo |
| `assets/theme.scss` | UT/JSG theme: UMAC colors, Libre Franklin, layout rules |
| `assets/title-slide.html` | Title slide template, adding the JSG lockup above the title |
| `assets/img/` | Images: the looping `hydroviewer-globe.webp` (one turn of HydroViewer's default globe, recorded from the live app) and the official JSG lockup (`jsg-logo.png`, white version `jsg-logo-white.png`) |
| `assets/img/logos/` | Small logos (TACC, GitHub, JOSS, Python) for the About me slide |
| `.github/workflows/publish.yml` | Renders on pull requests; renders and deploys to GitHub Pages from `main` |

Slide conventions:

- Speaker notes go in a `::: notes` block. They're shown only in speaker view.
- To hide a slide without deleting it, add `{visibility="hidden"}` to its heading.
- For a vertical box-flow diagram, wrap `:::: flow-step` boxes in a `::::: flow` block. Arrows between boxes are added automatically.
  - Split a box into a left `::: flow-head` and a right `::: flow-body`.
  - In the head, use `{.flow-year}` for the orange label, `{.flow-sub}` for a gray line and `{.flow-note}` for italic small print. In the body, use `{.flow-links}` for a line of links.
  - Add `.current` to highlight a box: `:::: {.flow-step .current}`.
  - Add a `::: flow-media` block after the body for a small image on the right. The About me slide uses one for the HydroViewer globe.
- Use `::: placeholder` for a diagram or screenshot that hasn't been made yet.
- Use a `::: takeaway` block for the one point people should remember from a slide.
- For section dividers, write `# Title {.section-divider background-color="#bf5700"}`.
- For source lines and fine print, use `[text]{.muted}`.

## Presenting

Open the published deck or `_site/index.html`. These keys are useful:

| Key | Action |
|---|---|
| `S` | Speaker view (notes, timer, next slide) |
| `F` | Fullscreen |
| `O` or `Esc` | Slide overview |
| `B` | Black out the screen |

To make a PDF handout, open the deck with `?print-pdf` added to the URL, then print to PDF from Chrome (landscape, no margins, background graphics on).

## Branding

The theme follows the [UMAC Brand Center](https://umac.utexas.edu/brand-center/visual-identity/):

- **Colors:** Burnt Orange `#bf5700` for accents, Charcoal `#333f48` for text, and UT supporting colors in diagrams.
- **Type:** Libre Franklin.
- **Layout:** dark text on light backgrounds, left-aligned.

The JSG logos are the official files from JSG Communications ([utexas.box.com/v/jackson-school-logos](https://utexas.box.com/v/jackson-school-logos)), used unmodified. The [JSG Brand Standards](https://www.jsg.utexas.edu/wp-content/uploads/2017/06/utjsg_brandstandards_may2017.pdf) set two rules:

- **Clear space:** keep words and images away from the logo by at least the shield's height above and below, and the shield's width at the sides.
- **Minimum size:** the shield must be at least 50 px tall on screen.

Use the full-color logo on light backgrounds and the white version on burnt orange or dark backgrounds. Do not recreate or modify any UT or JSG mark. Any AI-generated image used in the deck must be labeled "Image created with [tool]", per UMAC's guidance on AI-generated content.

## License

BSD 3-Clause. See [LICENSE](LICENSE).
