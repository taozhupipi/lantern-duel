# 🏮 Lantern Duel — a night-market card game

[![make.fun · best-card-game-20261218-0000](https://make.fun/badge/best-card-game-20261218-0000.svg)](https://make.fun/bounty/best-card-game-20261218-0000?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000)
[![rank](https://make.fun/badge/best-card-game-20261218-0000/taozhupipi/lantern-duel/rank.svg)](https://make.fun/bounty/best-card-game-20261218-0000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000)
[![reward](https://make.fun/badge/best-card-game-20261218-0000/taozhupipi/lantern-duel/reward.svg)](https://make.fun/bounty/best-card-game-20261218-0000?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000)

An original card game for the [make.fun](https://make.fun/bounty/best-card-game-20261218-0000) "best card game" bounty. Two lantern keepers face off across a night-market table: play Ember, Tide, Gale and Bloom cards, chain three of one element in a turn to kindle a lantern flare, and snuff the rival's three lanterns before yours go dark.

![The table mid-duel: both hands, life totals, shield, energy and kindle](screenshots/1-table.jpg)

## Play

Static files, no build step, no network, no assets. Serve the folder and open the game:

```sh
python3 -m http.server 8080
# then open http://localhost:8080/game/
```

Opening `game/index.html` directly from disk works too.

## How it duels

- **26 life, three lanterns** — each duelist's life is shown as a bar, a number, and three lanterns that go dark as life falls. Shield absorbs damage first and persists (max 15).
- **12 original cards, 24-card decks** — two copies each of Ember (damage), Tide (shield and draw), Gale (multi-hit and discard) and Bloom (heal and energy), costs 0–4 with the headline number printed big on every face.
- **Kindle, the hook** — chain cards of one element in a single turn; the third lights a lantern flare for 5 damage and heals you 3. Three kindle dots by each plate track the chain, so sequencing a hand matters as much as its contents.
- **Energy grows 3 → 6** as rounds pass, hands refill two cards a turn, and the discard pile reshuffles — a duel runs about ten rounds, with a dawn deadline at round 40 so no game can stall forever.
- **A rival with a plan** — the AI checks for lethal, weighs damage through shield, heals and shields when hurt, snatches cards, and tries to finish its own kindle chain. Three difficulties change its life, starting shield and sharpness.
- **All synthesized** — card art is inline SVG, the night market is CSS gradients, and every sound is WebAudio. One HTML file, works offline from `file://`.

## Controls

| Input | Action |
|---|---|
| Click a card / `1`–`8` | Play that card |
| `Enter` / `Space` | End turn |
| `H` | Cards & rules |
| `M` | Sound on/off |
| `R` | Play again (on the victory/defeat screen) |

## Balance

The rules core is shared between the UI and a headless sim: open `game/?sim=600` to play 600 AI-vs-AI duels. At the shipped numbers the first player wins 54% and a duel averages 10.3 rounds with about 2 lantern flares. `game/?autotest=1` drives the real UI flow to a finish, and `game/?state=title|table|win|lose` renders the deterministic states the screenshots were taken from.

## Layout

- `game/index.html` — the whole game (rules, AI, rendering, sound)
- `main.ts` — Node 22 hand-in: copies `game/` and `screenshots/` to the output and writes `dossier.json` with the vendored make.fun library
- `vendor/makefun-game.ts` — copied unchanged from the bounty kit
- `screenshots/` — real renders of the game at 1280×720

MIT licensed.
