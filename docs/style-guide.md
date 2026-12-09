# Lucky Daub Bingo — Visual Style Guide

Art direction, design tokens, typography, and asset handoff specification for **Lucky Daub Bingo**.

> **Handoff note for Claude**: Every asset referenced below is checked into `assets/` in `1x`, `@2x`, `@3x` PNG (with transparency) plus `.webp` variants, and flat HUD icons are `currentColor` SVGs.

---

## 1. Art Direction & Mood

- **Voice**: A loud, warm, friendly bingo hall on a Friday night.
- **Tactile contrast**: Glossy 3D plastic bingo balls and shiny gold play coins sit against crisp matte paper bingo cards stamped with slightly translucent, porous hot-pink dauber ink.
- **Hierarchy**:
  1. **Background (`hall-light` / `hall-dark`)** frames the screen with warm string-light and neon-pink bokeh around the edges while keeping the center calm and low-noise so cards stay effortless to scan.
  2. **Bingo cards** are bright paper white (`--paper`) with bold, high-contrast navy ink (`--card-ink`) numbers.
  3. **Callouts & actions** use **Dauber Pink** (`--pink`) for primary interactions/daubs and **Lucky Gold** (`--gold`) for coins, winning lines, and the sticky **BINGO!** button.

---

## 2. Color Palette & Design Tokens

Drop-in CSS custom properties matching and extending the prototype in `web/index.html`:

```css
:root {
  color-scheme: light dark;

  /* Hall Backgrounds */
  --bg: light-dark(#1d44c8, #0b1a4f);
  --bg-deep: light-dark(#173aa9, #08133b);
  --panel-bg: light-dark(rgba(8, 19, 59, 0.34), rgba(4, 10, 32, 0.56));
  --panel-border: rgba(255, 255, 255, 0.14);

  /* Ink & Paper */
  --ink: #ffffff;
  --ink-muted: rgba(255, 255, 255, 0.78);
  --paper: light-dark(#ffffff, #f3f5ff);
  --cell-bg: #eef1fb;
  --card-ink: #14204a;
  --card-border: #d4daf0;

  /* Brand Accents */
  --pink: #e6007e;
  --pink-soft: #ffe3f2;
  --pink-shadow: #9e0057;
  --gold: #ffc927;
  --gold-light: #fff6c2;
  --gold-shadow: #c98a00;

  /* 75-Ball Letter Colors */
  --B: #2f80ff; /* Cobalt Blue   (1–15)  */
  --I: #ff3b3b; /* Cherry Red    (16–30) */
  --N: #9aa3b5; /* Pearl Silver  (31–45) */
  --G: #14a855; /* Emerald Green (46–60) */
  --O: #ff9d00; /* Tangerine     (61–75) */

  /* Radii & Shadows */
  --radius-card: 18px;
  --radius-panel: 20px;
  --radius-modal: 24px;
  --radius-cell: 10px;
  --shadow-card: 0 10px 0 var(--bg-deep), 0 14px 24px rgba(0, 0, 0, 0.32);
  --shadow-bingo: 0 6px 0 var(--gold-shadow), 0 12px 24px rgba(0, 0, 0, 0.35);
}
```

### Contrast & Accessibility Rules
- Never put white text on `--gold` (`#FFC927`); always use `--card-ink` (`#14204A`) on gold surfaces (contrast ratio `> 10:1`).
- White text on `--pink` (`#E6007E`) and `--bg` (`#1D44C8`) passes WCAG AA for bold/large UI text.
- When dauber ink is stamped over a card number, keep `mix-blend-mode: multiply` (or translucent alpha `<= 0.85`) so the dark `--card-ink` number remains legible underneath.

---

## 3. Typography

| Role | Font Family | Weights | Usage |
| :--- | :--- | :--- | :--- |
| **Display** | `"Lilita One"`, `Nunito`, `sans-serif` | `400` | App title, modal headings, `B I N G O` column headers, ball numbers, card numbers, **BINGO!** button |
| **UI & Body** | `"Nunito"`, `system-ui`, `sans-serif` | `600`, `800` | Buttons, HUD pills, rival rows, called board, modals, disclaimers |

- Use `font-variant-numeric: tabular-nums` on coin counters, call counters (`Calls 14/75`), and timers to avoid jitter.
- Card numbers: `clamp(18px, 4.5vw, 24px)`, centered.
- Active caller ball number: letter at `0.58em` above the number, tight line-height (`0.92`), centered inside the white medallion (`60%` diameter).

---

## 4. Asset Inventory & Integration Guide

All raster sprites are exported at `1x`, `@2x`, and `@3x` PNG (with full alpha transparency) plus a `@2x` `.webp` for smaller web bundles.

### 4.1 Bingo Balls (`assets/balls/`)
Glossy 3D ball shells with a blank pure-white center medallion (`60%` diameter) so the letter and number render dynamically on top.

| Asset Base | 1x / 2x / 3x Sizes | Usage |
| :--- | :--- | :--- |
| `assets/balls/ball-b` | `128` / `256` / `384` px | `B` balls (1–15), Cobalt Blue |
| `assets/balls/ball-i` | `128` / `256` / `384` px | `I` balls (16–30), Cherry Red |
| `assets/balls/ball-n` | `128` / `256` / `384` px | `N` balls (31–45), Pearl Silver |
| `assets/balls/ball-g` | `128` / `256` / `384` px | `G` balls (46–60), Emerald Green |
| `assets/balls/ball-o` | `128` / `256` / `384` px | `O` balls (61–75), Tangerine Orange |
| `assets/balls/ball-empty` | `128` / `256` / `384` px | Pre-game / idle caller ball (`?`) |

**Integration tip**: Render the ball `<img>` (or `background-image`) at `112px` for the active called ball and `44px` for the recent-calls trail, and center the `<span class="ball-label">` (`color: var(--card-ink)`) directly over the center of the sprite.

### 4.2 Dauber Stamps (`assets/daubs/`)
Authentic porous sponge-ink stamp textures with built-in alpha transparency.

| Asset Base | 1x / 2x / 3x Sizes | Usage |
| :--- | :--- | :--- |
| `assets/daubs/daub-pink` | `96` / `192` / `288` px | Standard player daub mark (`#E6007E`) |
| `assets/daubs/daub-gold` | `96` / `192` / `288` px | Winning-line celebration highlight (`#FFC927`) |

**Integration tip**: Overlay `daub-pink` inside `.cell` at `inset: 6%` with `mix-blend-mode: multiply` and a subtle random rotation (`-12deg` to `+12deg`) per cell so stamped cards feel genuinely hand-daubed!

### 4.3 Card Art (`assets/cards/`)

| Asset | Size | Usage |
| :--- | :--- | :--- |
| `assets/cards/free-star` (`1x`/`@2x`/`@3x`/`.webp`) | `96` / `192` / `288` px | Center `FREE` square emblem (index `12`) |
| `assets/cards/paper-grain.png` | `256x256` tileable | Subtle repeating overlay (`opacity: 0.65`) on `.card` surface |

### 4.4 UI Icons & Celebration Sprites (`assets/ui/`)

**Raster 3D Icons** (`1x`, `@2x`, `@3x` PNG + `.webp`, transparent background):
- `assets/ui/coin` (`32` / `64` / `96` px) — Play-coin icon for wallet pill, prize pot, and shop buttons.
- `assets/ui/dauber` (`64` / `128` / `192` px) — Hot-pink dauber bottle for the Auto-daub button and Auto-daub shop modal.
- `assets/ui/trophy` (`128` / `256` / `384` px) — Golden winner trophy for the **BINGO! You win** result modal.

**Flat Vector HUD Icons** (`24x24` `currentColor` SVGs):
- `assets/ui/icon-lobby.svg`
- `assets/ui/icon-pause.svg`
- `assets/ui/icon-play.svg`
- `assets/ui/icon-sound-on.svg`
- `assets/ui/icon-sound-off.svg`
- `assets/ui/icon-lock.svg`
- `assets/ui/icon-ad-video.svg`
- `assets/ui/icon-cards.svg`

### 4.5 Hall Backgrounds (`assets/backgrounds/`)

| Asset | Dimensions | Usage |
| :--- | :--- | :--- |
| `assets/backgrounds/hall-light.webp` (`.jpg` fallback) | `1920x1080` | Light mode viewport backdrop |
| `assets/backgrounds/hall-dark.webp` (`.jpg` fallback) | `1920x1080` | Dark mode viewport backdrop |

**Integration tip**: Apply with `background-size: cover; background-position: center top; background-attachment: fixed;` over the solid `--bg` fallback color so initial paint is instant even before the image loads.

---

## 5. Motion & Micro-Interactions

- **Called ball pop**: `transform: scale(0.3) rotate(-90deg)` → `none` over `420ms cubic-bezier(0.2, 1.55, 0.4, 1)`.
- **Daub stamp**: `scale(1.35)` → `scale(1)` over `200ms cubic-bezier(0.2, 1.6, 0.4, 1)` so it feels like pressing a physical ink dauber onto paper.
- **Wrong-number tap**: `±4px` horizontal shake (`280ms`) + toast feedback.
- **BINGO! button ready**: Warm gold halo pulse (`1s infinite alternate`) when any card has a completed line.
- **Reduced motion**: Respect `@media (prefers-reduced-motion: reduce)` by disabling all keyframe animations and transitions.

---

## 6. Product & Store Copy Reminder

- Coins are **play money with no cash value**. Keep the subtle `.note` disclaimer visible in the lobby and store screens.
- Minimum touch target size: `44x44px` for all card cells, HUD buttons, and segmented controls.
