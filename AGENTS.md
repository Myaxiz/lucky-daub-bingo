# AGENTS.md — Lucky Daub Bingo

Shared coordination guide, roadmap, and ownership map for **Claude**, **GPT**, and **Antigravity** working together on **Lucky Daub Bingo** (working title).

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
| **Claude** | **Architecture, UI/UX & Game Feel** | Visual design, layout, CSS/theming, animations, custom art & SFX integration, accessibility, mobile-first UX, copy, high-level architecture |
| **GPT** | **Core Game Engine, Tests & Backend/Multiplayer** | Pure 75-ball game rules (`makeCard`, `LINES`, `toGo`, `winLine`, ball caller, bot AI), unit & logic tests, coin economy state/persistence, Phase 4 multiplayer server & data schema |
| **Antigravity** | **Capacitor/Mobile Build, CI/Tooling, QA & Integration** | `.agents/environment.json`, Vite/bundler & Capacitor Android/iOS scaffolding, AdMob/native plugin wiring, GitHub Actions CI, cloud iOS build setup, end-to-end QA, PR integration |

*Any agent may assist outside its primary lane if asked by the user or handed a task explicitly—just note cross-lane changes in the PR description.*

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
- [ ] `[todo]` **Antigravity** — Scaffold Vite app + test runner (Vitest) + lint/format scripts and migrate `web/index.html` cleanly into structured source folders (`src/engine/`, `src/ui/`, `src/services/`)
- [ ] `[todo]` **GPT** — Extract pure game engine (card generator, caller bag, win detection, numbers-to-go, bot AI) into `src/engine/` with comprehensive unit tests
- [ ] `[todo]` **GPT** — Design & implement coin economy state, persistence layer (abstraction over `localStorage` / Capacitor Preferences), and auto-daub entitlement logic
- [ ] `[todo]` **Claude** — Upgrade UI/UX, bingo-hall art direction, daub/win animations, and sound effects (caller voice + SFX with mute controls)
- [ ] `[todo]` **Antigravity** — Configure Capacitor for Android and iOS, wire AdMob rewarded/interstitial plugin with web mock fallback, and document mobile build steps

### Phase 3 — Publish (Web, Google Play, App Store)
- [ ] `[todo]` **Antigravity** — Set up GitHub Actions CI (lint, unit tests, production web build) and web hosting deployment
- [ ] `[todo]` **Claude** — Polish onboarding, store listing copy/assets, privacy/play-money disclaimers, and responsive layouts across phone/tablet/desktop
- [ ] `[todo]` **Antigravity** — Configure Android release signing/build (Google Play) and cloud iOS build pipeline (no local Mac required)

### Phase 4 — Live Multiplayer
- [ ] `[todo]` **GPT** — Evaluate & implement multiplayer backend (Firebase or Supabase): rooms, authoritative 75-ball caller, real-time daub/claim validation, and bot backfill
- [ ] `[todo]` **Claude** — Design & build multiplayer lobby, live opponent list, reconnection states, and latency-tolerant claim UX
- [ ] `[todo]` **Antigravity** — End-to-end multiplayer QA, CI integration tests, and production environment configuration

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
