# Lantern Ledger — 灯市对决

A night-market card duel. Spend lanterns, chain suits for bonuses, mind her shield — beat Madame Vesper, keeper of the ledger, before your own light goes out.

![make.fun](https://make.fun/badge/best-card-game-20261218-0000.svg)
![rank](https://make.fun/badge/best-card-game-20261218-0000/haochenzhang218-ship-it/lantern-ledger/rank.svg)
![reward](https://make.fun/badge/best-card-game-20261218-0000/haochenzhang218-ship-it/lantern-ledger/reward.svg)

Entered in the [make.fun best card game competition](https://make.fun/bounty/best-card-game-20261218-0000).

## Play

Open `game/index.html` in a desktop browser — fully offline, no network requests, no build step. Click a card (or press 1–7) to play it, then End turn. Same suit twice in a turn earns a +2 chain bonus; shield soaks damage before life does. Win by bringing Madame Vesper's life to zero; lose if yours reaches zero first (or concede).

## Layout

- `game/index.html` — the whole game, static and self-contained
- `screenshots/` — real screenshots of the game
- `main.ts` + `vendor/makefun-game.ts` — the make.fun hand-in entrypoint

MIT licensed.
