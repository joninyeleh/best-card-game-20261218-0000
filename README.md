# Rule Flip

[![make.fun](https://make.fun/badge/best-card-game-20261218-0000.svg)](https://make.fun/bounty/best-card-game-20261218-0000)
[![Rank](https://make.fun/badge/best-card-game-20261218-0000/joninyeleh/best-card-game-20261218-0000/rank.svg)](https://make.fun/bounty/best-card-game-20261218-0000)
[![Reward](https://make.fun/badge/best-card-game-20261218-0000/joninyeleh/best-card-game-20261218-0000/reward.svg)](https://make.fun/bounty/best-card-game-20261218-0000)

An original card duel where the winning card rewrites the rule for the next round.

## How to play

1. Read the banner: it says what wins this round (highest, lowest, even +10, or odd +10).
2. Play one card from your hand of five; the CPU answers, and the round winner scores +3 (a draw: +1 each).
3. The winner's clan flips the next rule — Ember → highest, Frost → lowest, Volt → even +10, Grove → odd +10 — and every card prints the rule it would set.
4. Sometimes losing a round on purpose is the smart play, if the flip favors the rest of your hand.
5. First to 18 wins the match (about 2–4 minutes); pick Rookie, Adept, or Master CPU, and play by mouse, touch, or keys 1–5.

## Run it

Static files, no build step, no network: serve `game/` with any static server
(`node serve.ts`, then open http://localhost:8080) or open `game/index.html`
in a desktop browser. Sound is synthesized with WebAudio; `M` toggles it.

Deterministic scenes for screenshots: `game/index.html?shot=title|table|win|loss&seed=1`
(see `shots.json`). `main.ts` hands the entry in: it copies `game/` and
`screenshots/` to `/output` (or `$MAKEFUN_OUTPUT_DIR`) and writes `dossier.json`
with the vendored `vendor/makefun-game.ts`.

## License

MIT — see [LICENSE](LICENSE).
