# AGENTS.md — Lucky Daub Bingo

Shared coordination guide, roadmap, and ownership map for **Claude**, **GPT**, and **Antigravity (Gemini)** working together on **Lucky Daub Bingo** (working title).

> **Source of truth**: Keep this file up to date whenever a task starts, changes owner, or finishes. `CLAUDE.md` points here so all agents read the same plan.

---

## Project Overview

A 75-ball bingo game for phone and desktop.
- **Current state (Phase 1)**: Single-file zero-build web prototype in `web/index.html` (solo vs. 2–6 rival bots, 1–4 cards, 3 caller speeds, spoken caller, browser-saved play coins, auto-daub unlock / placeholder ad flow).
- **Target state**: Production web + Android + iOS app (wrapped with Capacitor), real coin economy, AdMob ads, upgraded art & sound, and later live multiplayer replacing bots (Firebase or Supabase).
- **Important product rule**: Coins are **play money with no cash value**. Keep this clear in UI copy and store metadata.

---

## Agent Roles & Ownership

| Agent | Primary Ownership | Key Areas / Files (as repo grows) |
| :--- | :--- | :--- |
| **Claude** | **Code: game engine, architecture, app build, ads & multiplayer** | Pure game rules and bot AI (`src/engine/`), app structure and UI code (`src/ui/`), coin economy and persistence, Vite + Capacitor Android/iOS setup, AdMob wiring, CI and cloud iOS builds, multiplayer backend, unit tests |
| **Antigravity (Gemini)** | **Art, images & visual style** | Art direction, card and ball designs, icons, backgrounds, app icon and splash screen, store screenshots and feature graphics, visual style guide (`assets/`, `docs/style-guide.md`) |
| **GPT** | **Second opinion & code review** | Reviews PRs from Claude and Antigravity, flags bugs and risks, suggests alternatives on design decisions; does not own feature work unless handed a task |

*Any agent may assist outside its primary lane if asked by the user or handed a task explicitly; note cross-lane changes in the PR description. Art is delivered as files in `assets/` and Claude wires it into the code.*

---

## Asset Specs (Antigravity -> Claude handoff)

- **Format**: PNG or WebP with transparency for balls, daubs, icons and sprites; SVG welcome for simple flat shapes. Export at 2x and 3x for crisp phone screens.
- **App icon**: one `1024x1024` PNG, no transparency, at `assets/icon.png` (used by `@capacitor/assets` to generate every size).
- **Splash screen**: `2732x2732` PNG at `assets/splash.png` (plus `assets/splash-dark.png` if a dark version is wanted); keep the logo inside the central `1200x1200` safe area.
- **Store screenshots**: Google Play phone `1080x1920` or larger; App Store `1290x2796` (6.7") and `1242x2208` (5.5").
- **Naming**: lowercase-kebab, grouped by folder (`assets/balls/ball-b.png`, `assets/ui/coin.png`). Note colours and fonts in `docs/style-guide.md`.

---

## Coordination & Workflow Rules

1. **Branch naming**: Use `<agent>/<short-topic>` (e.g., `claude/card-animations`, `gpt/engine-tests`, `antigravity/vite-capacitor-setup`). Never force-push `main`.
2. **Small, focused PRs**: Keep each PR scoped to one task from the roadmap below. Include what changed, how to verify it, and any follow-up handoff notes.
3. **Status tags**: Update the task board below as work progresses:
   - `[todo]` — Ready to be picked up
   - `[in-progress]` — Actively being worked on (include branch/PR if helpful)
   - `[handoff -> <Agent>]` — Ready for another agent's part
   - `[done]` — Merged into `main`
4. **Keep game rules decoupled from UI**: Preserve the prototype's separation between pure game rules (`web/index.html` lines 181–194) and DOM/screen code. Pure engine modules must have zero DOM or browser-global dependencies so they can run in both the Capacitor app and the multiplayer backend.
5. **No secrets in git**: Never commit API keys, AdMob production IDs, keystores, or backend credentials. Use `.env.example` for documentation and local/CI secrets for real values.
6. **Accessibility & mobile-first**: Preserve touch targets (`>= 44px`), keyboard focus styles, `aria-pressed` / `aria-label` semantics, and `prefers-reduced-motion` support.

---

## Roadmap & Task Board

### Phase 1 — Playable Web Prototype
- [x] `[done]` **Claude** — Single-file playable 75-ball bingo prototype (`web/index.html`)
- [x] `[done]` **Antigravity** — Repo-scoped cloud environment setup (`.agents/environment.json`), `AGENTS.md`, and `CLAUDE.md`

### Phase 2 — Real App (Web + Capacitor)
- [ ] `[todo]` **Claude** — Scaffold Vite app + Vitest + lint scripts and split `web/index.html` into `src/engine/`, `src/ui/`, `src/services/`
- [ ] `[todo]` **Claude** — Extract the pure engine (card generator, caller bag, win detection, numbers-to-go, bot AI) into `src/engine/` with unit tests
- [ ] `[todo]` **Claude** — Coin economy state, persistence (`localStorage` / Capacitor Preferences) and auto-daub entitlement logic
- [ ] `[handoff -> Claude]` **Antigravity** — Art direction and style guide; card, ball, background and icon art in `assets/` (`antigravity/art-direction-and-assets`)
- [ ] `[todo]` **Claude** — Integrate Antigravity's art, daub/win animations and sound effects (caller voice + SFX with mute)
- [ ] `[todo]` **Claude** — Configure Capacitor for Android and iOS; wire AdMob rewarded ads plus an occasional interstitial between games (no banners for now; maybe later) with a web mock fallback
- [ ] `[todo]` **GPT** — Review each Phase 2 PR

### Phase 3 — Publish (Web, Google Play, App Store)
- [ ] `[todo]` **Claude** — GitHub Actions CI (lint, tests, web build) and web hosting deployment
- [ ] `[todo]` **Claude** — Android release signing and cloud iOS build pipeline (no Mac required)
- [ ] `[todo]` **Antigravity** — App icon, splash screen, store screenshots and feature graphics
- [ ] `[todo]` **Claude** — Store listing copy, privacy policy and play-money disclaimers
- [ ] `[todo]` **GPT** — Pre-release review: bugs, store policy risks, privacy wording

### Phase 4 — Live Multiplayer
- [ ] `[todo]` **Claude** — Multiplayer backend (Firebase or Supabase): rooms, server-side caller, daub/claim validation, bot backfill
- [ ] `[todo]` **Claude** — Multiplayer lobby, live opponent list, reconnection and claim UX
- [ ] `[todo]` **Antigravity** — Avatars and lobby art
- [ ] `[todo]` **GPT** — Review the backend design and security of claim validation

---

## Local Development & Verification

### Current (Phase 1 — Zero-build)
- **Serve locally**: `python3 -m http.server 4173 --directory web` (auto-started in cloud sessions via `.agents/environment.json`)
- **JS syntax smoke check**:
  ```bash
  node -e 'const fs=require("fs");const m=fs.readFileSync("web/index.html","utf8").match(/<script>([\s\S]*?)<\/script>/);if(!m)throw new Error("No script");new Function(m[1]);console.log("OK")'
  ```

### Upcoming (Phase 2+)
- Once `package.json` is added, `.agents/environment.json` will automatically run `npm ci` (or `npm install`) on cloud startup and launch `npm run dev` in the Dev Server terminal.
- Update this section with `npm test`, `npm run build`, and `npx cap sync` commands as Phase 2 lands.
