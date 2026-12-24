# Chaos Chess

A chess game where players choose one temporary rule card before making each move.

Play it, download it, or install it as an app — no build step, no server, just open `index.html`.

## Play

- **Vs Computer** or **Two Players**, on one device
- Full legal chess: check, checkmate, stalemate, castling, en passant, promotion, draws
- 3D board with six material styles (Wood, Frosted Glass, Obsidian, Gold, Marble, Jade), with sounds matched to the materials
- **40 Rule Cards**: 3 random cards are offered at the start of each turn, play 1 or skip, then move. Game-breaker cards (Armageddon, Royal Exchange, Doomsday Pawn, Chaos Shuffle) are rare — at most 2 offered per player per game.
- The opponent's card and move are shown in the Last turn strip under the board, with the moved piece highlighted (orange from, green to)

## Play online (shareable link)

If GitHub Pages is turned on for this repo (Settings → Pages → Deploy from a branch → `main` / `/ (root)`), the game is live at:

**https://trentluke96-netizen.github.io/Chaos-Chess/**

Send that link to anyone — they can play straight away, nothing to install.

## Download it

- **From GitHub:** Code → Download ZIP, unzip, then open `index.html` in a browser.
- **From the release / repo page:** the whole game is the single file `index.html` (plus the small PWA files below).

## Install it as an app

The game is a PWA (Progressive Web App):

1. Open the GitHub Pages link above in Chrome / Edge / Safari on your phone or computer.
2. Use **Add to Home Screen** (phone) or **Install app** (browser menu on desktop).
3. It opens full-screen like an app, and works offline after the first visit.

Installing from a downloaded file won't work — the app install needs the https link above, because the service worker only runs over https.

## Files

| File | What it is |
| --- | --- |
| `index.html` | The whole game in one file (3D board, rules, sounds, 40 Rule Cards) |
| `manifest.webmanifest` | App name, colours and icons for installing as an app |
| `sw.js` | Service worker — caches the game for offline play |
| `icon.svg` | App icons |
| `.nojekyll` | Tells GitHub Pages to serve the files as-is |
| `Design/CHAOS_CHESS_RULES.md` | The original core rules design |
| `Learning/01-CSharp-Basics.md` | The original C# learning notes |

## Original design

This repo started on 10 Nov 2026 as the design for Chaos Chess: 3 cards per turn, pick 1 before moving, the card affects that move only, then expires, with king safety always enforced. The playable game here grew from that design — 40 cards instead of the originally planned 12, plus a computer opponent and the 3D board.
