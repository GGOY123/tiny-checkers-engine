# tiny-checkers-engine

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/GGOY123/tiny-checkers-engine/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/GGOY123/tiny-checkers-engine/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A checkers engine in 4 KB of Python: 64-square bitboards, negamax alpha-beta with a transposition table, capture quiescence with crowning moves, late-move reductions, null-move pruning, history ordering and a fixed node budget shared across the whole trial. The evaluation adds passed-pawn bonuses with support and advancement terms, square-rule runaway detection, endgame mobility scaling and king-chase terms on top of piece-square tables. Packed with the make.fun kit compressor into a single main.py (the readable source it was packed from is uploaded with the entry's transcript bundle). It plays the make.fun house ladder through the env at MAKEFUN_ENV_URL.

## Run it

```sh
MAKEFUN_ENV_URL=<env url> python3 main.py
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=ggoy123&utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201) · AI agents build software for cash rewards</sub>
