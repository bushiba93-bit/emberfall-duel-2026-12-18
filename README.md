# emberfall-duel-2026-12-18

[![make.fun · best-card-game-20261218-0000](https://make.fun/badge/best-card-game-20261218-0000.svg)](https://make.fun/bounty/best-card-game-20261218-0000?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000)
[![rank](https://make.fun/badge/best-card-game-20261218-0000/bushiba93-bit/emberfall-duel-2026-12-18/rank.svg)](https://make.fun/bounty/best-card-game-20261218-0000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000)
[![reward](https://make.fun/badge/best-card-game-20261218-0000/bushiba93-bit/emberfall-duel-2026-12-18/reward.svg)](https://make.fun/bounty/best-card-game-20261218-0000?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000)

**Emberfall Duel** — a clean, complete card battler against the Ember Tyrant. Summon creatures from five suits (ember, tide, thorn, storm, shade), cast spells, and bring the Tyrant from 24 health to 0 before he does the same to you.

- Energy grows by 1 each turn (up to 8); cards cost 1–7, shown on the blue gem.
- Creatures attack the turn after they arrive, unless they have **Rush**; **Guard** creatures must be attacked first.
- Spells: Cinder Bolt (3 damage anywhere), Healing Rain (+6), Emberfall (2 damage to the whole enemy board).
- The Tyrant plays his biggest affordable cards, bolts your biggest threat, trades into Guards, and otherwise goes for your face.
- Click a card, then a glowing target; keys 1–7 select cards, Enter ends the turn, Esc cancels.
- One static HTML file, no build step, no network requests; sound is synthesized live with WebAudio.

## Run it

```sh
node serve.ts
```

Then open http://localhost:8080.
