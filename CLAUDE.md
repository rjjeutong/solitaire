# Solitaire

The classic one-player patience (Klondike). One file, `index.html`: HTML, CSS and JavaScript,
no build step, no dependencies. First version 2026-12-28 (Robert asked for "the solitaire"
after the card games).

- Live (once pushed): https://pocketgamehouse.com/solitaire/ (GitHub Pages, repo `rjjeutong/solitaire`, branch `main`).
- Same family look as Fap Fap and Pick 2 (Titan One + Outfit), night-blue table, gold and coral.

## How it works

- Cards are numbers 0 to 51: suit = `c/13|0` (0 spades, 1 hearts, 2 diamonds, 3 clubs), rank = `c%13+1`.
- The whole game is the object `S`: `stock`, `waste`, `found` (4 piles, index = suit), `tab`
  (7 columns), `up` (face up or not, by card), `moves`, `secs`, `draw` (1 or 3), `seed`, `started`, `won`.
- Each card is one element that stays on the board all game. `place()` computes every
  position (`layout()`, `POS`) and sets a `transform`; the CSS transition makes cards travel,
  so every move, deal and undo is seen moving (Robert wants lively games, never "robotic").
  `lift()` keeps moving cards above the others; `dealOut()` deals a new game card by card.
- Touch (`onDown` / `onMove` / `onUp` on `#board`, pointer events): a tap sends the card to
  its best place (`bestDest`: foundation, then a column with cards, then an empty column);
  a drag drops it on the nearest legal place or it glides back. Tapping the stock turns
  cards; tapping it when empty goes through the waste again (no limit).
- `undo` is a list of snapshots (no limit in play, 200 kept in the save). `findHint()` picks
  a card to show. When every column card is face up the game plays itself out (`canAuto`,
  `startAuto`); with 3 cards turned that only happens once the stock is used up.
- The game in progress is saved in `localStorage` `solitaire-save` and comes back after a
  reload. Other keys: `solitaire-draw`, `solitaire-wins`, `solitaire-best`, `pgh-lang`.
- Text is in `STR` (English and French) via `L()`; accents are written as `\u` escapes.
  Straight ASCII quotes only.
- Counters: `pghCount('solitaire','start')` at the first move of a deal, `'solved'` on a win
  (shown on pocketgamehouse.com/stats.html). Cloudflare Web Analytics line before `</body>`.
- `window.__sol` exposes the state and functions for tests.

## Rules as built

Standard Klondike: columns build down in alternating colours, only a king on an empty
column, foundations build up by suit from the ace. Turn 1 card (default) or 3 (Settings,
applies from the next game). A foundation card may be taken back to a column. No score,
only time and moves; games won and best time are kept on the device.

## Tested (2026-12-28, headless Chrome only)

A bot played full deals through the page's own functions: card count and pile rules held,
undo restored the exact position 10 times out of 10, a game was won and the end box shown,
a reload kept the game, 3-card turning and the French screen worked, and real pointer
events were checked for tap, drag, a drag to a wrong place, Undo and Hint.
Not tested: a real phone, landscape, very small screens.

## Next ideas (not asked for)

Sound, a daily deal, other patience games (Spider, FreeCell).
