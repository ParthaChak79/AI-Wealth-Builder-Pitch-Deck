---
brand: Rubric
slug: rubric
website: https://www.getrubric.app
tagline: "The command centre for AI agents"
description: "A visual layer to centralise what you and your agents are doing. Flows, skills, sprints, docs — all in one dashboard."
extracted_via: Firecrawl branding format
extraction_confidence: 0.925
extracted_on: 2026-07-12
---

# Rubric — Brand Style

## Visual Theme & Atmosphere
Warm-dark **neo-brutalist** dashboard. The canvas is a near-black warm charcoal (`#131311`) with cream text (`#E8E2D2`) — not the usual cold slate-grey SaaS palette, but a toasty, paper-under-lamplight feel. A single hot-orange accent (`#FF6B1A`) does all the emphasis. Signature moves: **zero border-radius** (everything is a hard rectangle), **offset hard drop-shadows** (`5px 5px 0`, no blur), **2px solid borders**, an animated dot-matrix background, and a custom **hexagon cursor**. It ships light and dark themes off the same tokens. Confident, technical, a little retro-terminal.

## Colors
| Role | Hex | Notes |
|---|---|---|
| Background | `#131311` | Warm near-black, primary canvas (dark) |
| Card / Surface | `#1C1A16` | Raised panels, secondary button bg |
| Text Primary | `#E8E2D2` | Warm cream, high contrast on dark |
| Text Muted | `#8D8775` | Secondary copy, links, captions |
| Accent | `#FF6B1A` | Hot orange — the only accent |
| Border | `#E8E2D2` | Cream 2px borders (uses text color) |
| Shadow | `rgba(232,226,210,0.30)` | Hard offset shadow, no blur |

**Light theme (same tokens flipped):** `--bg:#F2EFE8` · `--card:#FAF8F2` · `--text:#1C1A16` · `--muted:#6F6A5C` · `--accent:#FF6B1A` · `--shadow:rgba(28,26,22,0.85)`

**Color scheme:** dark-first, with a full light theme via `html[data-theme="light"]`.
**Accent rule:** one accent only — `#FF6B1A`. Every CTA, kicker, link-hover, and the logo mark use it. Never introduce a second accent.

## Typography
- **Display / Body:** **Outfit** (Google Fonts) — weights 100–900. Used for everything. Fallback: `sans-serif`.
- **Numeric / accent display:** **Doto** (Google Fonts, monospace dot-matrix), weight 900 — used sparingly for emphasized words (`.doto`) to echo the dot-matrix background. Fallback: `monospace`.

| Role | Size | Notes |
|---|---|---|
| Hero H1 | `clamp(58px, 13vw, 150px)` | weight 500, letter-spacing **+6px**, line-height 0.9 |
| Section title | `clamp(28px, 5vw, 46px)` | weight 500, letter-spacing −1.5px |
| Kicker / eyebrow | 11px | uppercase, letter-spacing **6px**, accent color |
| Body / lead | `clamp(15px, 2vw, 18px)` | muted color, line-height 1.6 |

Note the split personality: **huge tracked-out display** (positive letter-spacing) vs. **tight section titles** (negative letter-spacing). Headlines emphasize one word in CAPS or in Doto.

## Spacing & Shape
- Base grid unit: **12px** (buttons pad 17×34)
- Border radius: **0px everywhere** — hard rectangles, no exceptions
- Borders: **2px solid** (accent on buttons, cream on surfaces)
- Shadows: **hard offset, no blur** — `Npx Npx 0 var(--shadow)`, N ∈ {2,3,5,6,11}. Press states shrink the offset (`translate(2px,2px)` + smaller shadow) for a tactile "button push."
- Framework: custom CSS (no Tailwind/component library)

## Buttons
**Primary**
- Background: `#FF6B1A` · Text: `#131311` (near-black on orange)
- Border: `2px solid #FF6B1A` · Radius: `0`
- Shadow: `5px 5px 0 rgba(232,226,210,0.30)`
- Padding: `17px 34px` · Font: Outfit 500, 17px
- Active: `translate(2px,2px)` + `3px 3px 0` shadow
- Example label: *"Get Rubric Free — Join RoboNuggets"*

**Secondary**
- Background: `#1C1A16` (card) · Text: `#E8E2D2`
- Border: `2px solid #E8E2D2` · Radius: `0`
- Shadow: `3px 3px 0 var(--shadow)`

## Logo
- **Mark:** `logo.svg` — a hexagonal 3D cube / rubric-cell drawn as orange (`#ff6b1a`) 2.5px strokes on transparent, 48×48 viewBox.
- **Wordmark:** the mark + `RUBRIC` in Outfit 500, letter-spacing −0.5px, 17px (top-left `.brand-corner`).
- **Favicon:** `https://www.getrubric.app/favicon.svg`
- **OG image:** `https://www.getrubric.app/og-image.png` (1200×630)

**Usage rules**
- Mark stays orange stroke; keep it on `#131311` (dark) or `#F2EFE8` (light) — it reads on both.
- Never fill the mark; it's a line drawing. Never recolor to anything but the accent.

## Voice & Personality
- **Tone:** modern, technical, confident
- **Energy:** medium — punchy but not loud; leans on ALL-CAPS emphasis rather than exclamation
- **Audience:** tech-savvy professionals building with / orchestrating AI agents

## Voice samples (real copy from the brand)
- "The command centre for AI agents"
- "A visual layer to centralise what you and your agents are doing."
- "Your agents' COMMAND centre"
- "Lean by DESIGN"
- "Three steps. THREE minutes."
- "Ready to see your agents WORK?"
- "Copy the install prompt → Paste it into your AI agent → Your agent sets up RUBRIC"

## Quick Reference (for Claude)

When asked to "use the Rubric style," default to:

```css
:root {
  --bg:     #131311;   /* warm near-black */
  --card:   #1C1A16;
  --fg:     #E8E2D2;   /* warm cream */
  --muted:  #8D8775;
  --accent: #FF6B1A;   /* hot orange — only accent */
  --border: #E8E2D2;
  --shadow: rgba(232,226,210,0.30);
  --radius: 0px;       /* never round anything */
  --grid:   12px;
}
body { background:var(--bg); color:var(--fg);
       font-family:'Outfit', sans-serif; }
h1   { font-size:clamp(58px,13vw,150px); font-weight:500;
       letter-spacing:6px; line-height:0.9; }
.section-title { font-size:clamp(28px,5vw,46px); font-weight:500;
       letter-spacing:-1.5px; line-height:1.1; }
.kicker { font-size:11px; text-transform:uppercase;
       letter-spacing:6px; color:var(--accent); }
.btn { background:var(--accent); color:#131311;
       border:2px solid var(--accent); border-radius:0;
       box-shadow:5px 5px 0 var(--shadow); padding:17px 34px; }
.doto { font-family:'Doto', monospace; font-weight:900; }  /* dot-matrix emphasis */
```

Neo-brutalist. **Sharp corners, always.** Hard offset shadows, no blur. 2px borders. One orange accent on warm-dark cream. Big tracked-out display type; emphasize one word in CAPS or Doto. Dark-first, light theme optional.

---

## Reference

**Website:** [https://www.getrubric.app](https://www.getrubric.app)

Extracted live via Power Design's Firecrawl recipe — see `lib/extract-brand.md`. Palette, buttons, and typography confirmed by Firecrawl `branding` (confidence 0.925); logo SVG, Doto accent font, and light-theme tokens recovered from the page's raw HTML (Firecrawl returned `logo: null`).
