# Rozakos Mods & Repairs — Brand Guidelines (skeleton)

> Status: **skeleton** — assembled from real, extracted assets on 2026-07-03.
> Claude Design owns filling this in. Sections marked ☐ are open.

## 1. Logo

**Base decision (owner):** keep the Rozakos Industries lockup construction and typography;
the wordmark reads **"Rozakos Mods & Repairs"** instead of "Rozakos Industries". Colors may
shift *slightly* (see §2 TODO).

- Parent reference: `logos/rozakos-industries/png/rozakos-industries-horizontal-full.png`
  (robot mascot + outlined pill: red "ROZAKOS" badge + ink "INDUSTRIES" + red tagline
  "BUILD YOUR IDEAS").
- Draft to iterate on: `logos/mods-and-repairs/svg/rozakos-mods-and-repairs-horizontal-full.DRAFT.svg`
  (badge + wordmark only — the mascot must be vectorized and added).
- ☐ Variants to produce: horizontal, stacked, icon, wordmark × full / mono-dark / mono-light.
- ☐ Clear space & minimum sizes (suggest: clear space = mascot head height; min width 120px digital).
- ☐ Vectorize the mascot (`mascot/rozakos-mascot-robot-full.png`) — it is PNG-only today.

## 2. Color

All values in `tokens/colors.json` / `tokens/colors.css` — extracted from the live theme.

| Token | Hex | Live source |
|---|---|---|
| `--rzk-ink` | `#2C2C3E` | `--fs-color-primary` |
| `--rzk-red` | `#A5211E` | `--fs-color-secondary` |
| `--rzk-success` | `#2FB1A2` | `--fs-color-success` |
| `--rzk-alert` | `#DC5A5A` | `--fs-color-alert` |
| neutrals | `#F4F4F4 … #000000` | theme css |
| `--rzk-mr-accent` | **(reserved, unset)** | — |

### ☐ OPEN TODO — how Mods & Repairs differentiates from the parent (owner to choose):
- **(A) Red-led accent emphasis** — same palette, invert the weighting: red becomes the
  dominant surface/accent for M&R touchpoints (thumbnails, labels), ink recedes.
- **(B) Unique signature accent** — introduce one new color in the reserved
  `--rzk-mr-accent` slot (e.g. a workshop/technical tone) used only by M&R.
- **(C) Lockup + iconography only** — palette identical to parent; differentiation comes
  purely from the "MODS & REPAIRS" wordmark and the wrench/gamepad iconography.

*(Owner note: "change the colors a little bit" — leans (A) or a subtle (B); decision pending.)*

## 3. Typography

- Live site: **system stack** — `-apple-system, BlinkMacSystemFont, "Segoe UI", Roboto,
  Helvetica, Arial, sans-serif` (no webfonts). Covers Greek + Latin everywhere.
- Owner decision: **keep the parent fonts as base.**
- ☐ Identify (or standardize a replacement for) the letterspaced geometric caps face baked
  into the raster wordmark.
- ☐ Type scale for headings/body in templates (Greek-first: sizes must hold up for longer
  Greek strings).

## 4. Iconography

- Existing: `icons/mods-and-repairs/rozakos-mods-and-repairs-icon-full.png` — white
  wrench + gamepad + console silhouettes in a red circle (500px transparent + 1080px social
  square). This is the established M&R mark on the live site.
- ☐ Vectorize; derive a line-icon set for services (HDMI repair, stick drift, cleaning,
  modding, diagnostics) in the same stroke style.

## 5. Voice & tone

- ☐ Greek-first, τεχνικά σαφές αλλά φιλικό — the blog tutorials' register (see rozakos.com
  /microcontrollers/ and the gaming-repair posts) is the reference voice.
- ☐ Do/don't table; glossary for repair terms (stick drift, reflow, microsoldering…).

## 6. Applications

| Surface | Asset needs | Notes / status |
|---|---|---|
| YouTube / TikTok thumbnails | `templates/thumbnails/` | ☐ 1280×720 + 1080×1920 masters; big device photo + red badge |
| Repair inspection-report PDF | `templates/print/` | ☐ A4; header lockup, ink text, red status chips (uses tokens) |
| Courier labels | `templates/print/` | ☐ 100×150mm thermal-safe: mono-dark lockup needed (no greys) |
| WooCommerce | — | Live site already uses parent logo + favicons in `icons/rozakos-industries/` |
| Discord | `templates/social/` | ☐ Server icon from mascot; banner with M&R lockup; existing invite: discord.gg/WDaDnyhnMh |

## 7. Asset inventory & gaps (as fetched 2026-07-03)

**Have (real, from the live site):** horizontal + stacked parent lockups (full & on-dark),
mascot icon 500px, robot mascot PNGs (281/512px), favicons 512px, M&R circle icon
(500/1080px), repair-bench imagery incl. 8000px master, extracted color + type tokens.

**Missing (design TODOs):** any vector source (SVG/AI) for logo & mascot · true mono-dark /
mono-light one-color variants · a finalized M&R lockup (only the DRAFT SVG exists) ·
wordmark-only variant · the signature-accent decision (§2) · all templates.
