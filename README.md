# Lucky Daub Bingo (working title)

A 75-ball bingo game for phone and computer. Right now you play solo against bots; later the bots get swapped for real players.

## Run it

Open `web/index.html` in any browser. That's it: no install or build step yet.

## What's in it

- 1 to 4 cards per player, 2 to 6 rival bots, three caller speeds, spoken caller
- Tap called numbers to daub them; press BINGO on a full row, column or diagonal
- Play coins (no cash value), saved in the browser
- Auto-daub is a premium feature: 300 coins forever, or watch an ad for one game (ads are placeholders)

## Plan

1. Playable web prototype (this)
2. Real app: coin economy, AdMob ads, art and sound, wrapped for Android and iOS with Capacitor
3. Publish: web hosting, Google Play, App Store (iOS builds via a cloud service, since there's no Mac)
4. Later: live multiplayer replacing the bots (Firebase or Supabase)

## Code layout

`web/index.html` holds everything for now. The game rules (card generation, win lines, numbers-to-go) are plain functions kept apart from the screen code, so they can move into the app and a multiplayer server later.
