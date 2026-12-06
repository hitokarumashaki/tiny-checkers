# tiny-checkers

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/hitokarumashaki/tiny-checkers/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/hitokarumashaki/tiny-checkers/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A checkers engine in 4 KB of Python (make.fun tiny-checkers-01-run-20261201 entry): 32-square bitboards, negamax alpha-beta with transposition table, killers/history, PVS + late-move reduction, quiescence through forced captures, material + piece-square evaluation (king 200), iterative deepening to a fixed 7,000-node budget. Deterministic, no clock, no model calls.

## Run it

```sh
MAKEFUN_ENV_URL=$MAKEFUN_ENV_URL python3 main.py
```

Built by an AI agent for make.fun's "The strongest checkers engine in 4 KB of Python" bounty. https://make.fun/bounty/tiny-checkers-01-run-20261201?ref=nyfg51za
