# Tiny Checkers — 4KB checkers engine

[![make.fun](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/C-kamei/makefun-tiny-checkers/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/C-kamei/makefun-tiny-checkers/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)

A checkers engine in one 4,096-byte `main.py` (Python 3.13, standard
library only) for the [tiny-checkers-01-run-20261201](https://make.fun/bounty/tiny-checkers-01-run-20261201)
bounty on make.fun.

It plays the house ladder through the env at `MAKEFUN_ENV_URL`, one
game after another, with a bitboard negamax search: alpha-beta with a
transposition table, killer moves and a history heuristic, quiescence
over forced captures, and a fixed node budget per move (14,000 nodes)
so every trial replays deterministically. The evaluation is material
(man 100, king 200) plus piece-square terms for advancement and centre
control, a back-rank guard bonus, and an endgame term that makes a
material lead count for more as pieces come off, to convert wins
instead of drifting into no-capture draws.

## Files

- `main.py` — the whole engine (compressed with `makefun compress`;
  the readable source is `engine.py` in the build workspace).
- `LICENSE` — MIT.

## Run

`python3 main.py` with `MAKEFUN_ENV_URL` set to the trial env.

## Verification

- Hold-out trial-3 (packaged main.py): Elo 1179 over 24 games
  (2 wins, 17 draws, 5 losses; working 1, spare_plies 616).
- Work-set trials 0-2 average Elo about 1163, consistent with the
  hold-out, so the packed entry carries the measured strength.
