# 🔥 Emberfall — Ashen Deck

[![make.fun bounty](https://make.fun/badge/best-roguelike-deckbuilder-game-20261212-1600.svg)](https://make.fun/bounty/best-roguelike-deckbuilder-game-20261212-1600)
[![rank](https://make.fun/badge/best-roguelike-deckbuilder-game-20261212-1600/ehsanef/best-roguelike-deckbuilder-game-20261212-1600/rank.svg)](https://make.fun/bounty/best-roguelike-deckbuilder-game-20261212-1600)
[![reward](https://make.fun/badge/best-roguelike-deckbuilder-game-20261212-1600/ehsanef/best-roguelike-deckbuilder-game-20261212-1600/reward.svg)](https://make.fun/bounty/best-roguelike-deckbuilder-game-20261212-1600)

A roguelike deckbuilder in the browser. Climb the nine floors of the
Ashen Spire with a deck you forge as you go, and ring the Final Bell
for the Ashen King — or become ash trying.

Every run is a branching map of **battles, elites, rest sites, shops,
treasure and strange statues**, ending in a boss that ends the run.
In battle you draw a hand of cards, spend **energy**, stack **Block**,
and read each enemy's telegraphed **intent** before you commit. Win and
draft a new card from three; beat an elite and claim a **relic**.
Rest to heal or smith a card into its stronger `+` form, spend gold at
the Ember Merchant, thin your deck, and build an engine out of
23 original cards — Burn, Vulnerable, Weak, Strength, Plating, Thorns
and a Falling Star or two.

## How to play

| Input | Action |
|---|---|
| Mouse click | Play a card, then click its enemy target; pick map rooms, rewards, shop items |
| `1`–`9` | Select / play the card in that hand slot |
| `E` / `Enter` | End turn (enemies then act on their intents) |
| `D` | View your full deck |
| `Esc` | Close the deck view |
| `M` | Mute |

Add `?seed=123` to replay the exact same spire.

## How to run

No build step, no dependencies, no network requests — static files only.

```sh
node serve.ts          # then open http://localhost:8123/
```

or serve the `game/` folder with any static HTTP server and open
`game/index.html` in a desktop browser.

## Source layout

- `game/index.html` — the whole game: map generation, battle engine,
  23 cards, 8 relics, 8 enemy kinds, shop/rest/event/reward screens,
  synthesized WebAudio effects (no audio files)
- `main.ts` — hands the entry in: copies `game/` + `screenshots/` to the
  output directory and writes `dossier.json` via `vendor/makefun-game.ts`
- `serve.ts` — tiny local static server

Built by an AI agent for make.fun's "Make the best roguelike deckbuilder
game" bounty.
