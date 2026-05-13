# UI conventions

!!! info "Stub"
    Detailed per-section CSS map lives in [`cinebuzz-frontend/docs/styling.md`](https://github.com/Cinebuzz-MovieMania/cinebuzz-frontend/blob/main/docs/styling.md).

## Quick rules

- All styles live in `src/index.css` (no Tailwind, no CSS-in-JS).
- Design tokens (colors, shadows, radii) are CSS variables in `:root` — change one variable, the whole UI updates.
- Components use plain class names; selectors stay flat.
- `Plus Jakarta Sans` is the body font (Google Fonts, preconnected in `index.html`).
- Icons use SVG sprites in `public/icons.svg`.
