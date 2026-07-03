# Rozakos Mods & Repairs — Brand Asset Kit

Brand assets for **Rozakos Mods & Repairs**, the console/controller repair & modding
sub-brand of **Rozakos Industries** (rozakos.com). Everything raster in this repo was
fetched from the live e-shop on 2026-07-03 — nothing is invented; colors and fonts were
read from the live theme CSS, not from memory.

## Brand family

| Brand | Role | Status |
|---|---|---|
| **Rozakos Industries** | Parent — electronics, maker & 3D-printing e-shop | Full logo set (raster), mascot, favicons |
| **Rozakos Mods & Repairs** | Sub-brand — console/controller repairs & mods | Icon exists; lockup is a DRAFT (see TODO) |

The direction (per the owner): keep the Rozakos Industries logo and fonts as the base,
adjust colors *slightly*, and swap the wordmark text to **"Rozakos Mods & Repairs"**.
Claude Design takes it from here — see `brand-guidelines.md` for the open decisions.

## Folder layout

```
tokens/                      colors.json / colors.css / typography.json (extracted, canonical)
logos/rozakos-industries/    svg/ (EMPTY — no vector sources exist, see note) + png/ (+ legacy/)
logos/mods-and-repairs/      svg/ (DRAFT lockup) + png/ (generated later from final SVG)
icons/rozakos-industries/    favicons (512px, robot mascot)
icons/mods-and-repairs/      the existing M&R icon (wrench+gamepad+console, 500px + 1080px)
mascot/                      the red robot (PNG only — vectorization TODO)
imagery/mods-and-repairs/    photos already used on the live repair pages (incl. 8000px master)
fonts/                       intentionally empty — site uses the system font stack
templates/{social,thumbnails,print}/   empty scaffolding for Claude Design
```

## Naming convention

`rozakos-<brand>-<variant>-<colormode>.<ext>`

- **variants:** `horizontal` | `stacked` | `icon` | `wordmark`
- **colormodes:** `full` (full color, light backgrounds) | `mono-dark` (one-color dark — *does
  not exist yet*) | `mono-light` (for dark backgrounds — currently the full-color-on-dark
  versions from the site; true monochrome is a design TODO)

Files under `png/legacy/` keep their historical names/sizes (site footer/email variants).

## Consuming the tokens

**CSS** — import and use the custom properties:

```css
@import "tokens/colors.css";
.cta { background: var(--rzk-red); color: var(--rzk-white); }
```

**Programmatic** — read the JSON (values carry their live-CSS source for traceability):

```js
const colors = require("./tokens/colors.json");
colors.core.red.value;          // "#A5211E"
colors["mods-and-repairs"]["signature-accent"].value;  // null — reserved, see guidelines
```

## Ground truth (extracted 2026-07-03)

- **Ink (the "Rozakos blue"):** `#2C2C3E` (`--fs-color-primary`)
- **Brand red:** `#A5211E` (`--fs-color-secondary`; a stray `#A5211F` exists in CSS — `#A5211E` is canonical)
- **Semantic:** success `#2FB1A2`, alert `#DC5A5A` · **Neutrals:** `#F4F4F4` → `#000000` scale
- **Typography:** system stack (`-apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif`) — no webfonts loaded; full Greek + Latin coverage. The logo wordmark's typeface is baked into the raster and unidentified (design TODO).
- **SVG sources:** none exist on the site — the parent logo and mascot are raster-only. SVG-as-source-of-truth starts once Claude Design vectorizes them.
