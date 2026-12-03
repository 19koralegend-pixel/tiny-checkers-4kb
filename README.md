# Checkers 4KB (make.fun tiny-checkers-01-run-20261201)

[![competition](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/19koralegend-pixel/tiny-checkers-4kb/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/19koralegend-pixel/tiny-checkers-4kb/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

Single-file Python checkers engine (English draughts, OpenSpiel dialect).

Bitboard move generator, negamax alpha-beta with a transposition table and
history ordering, iterative deepening to depth 10 with a fixed 32000-node
budget per move, capture quiescence, and a house-style evaluation (material +
piece-square terms + trade bonus). Deterministic: fixed depth and fixed node
budget, no clock, no randomness, no model calls. Python 3.13 stdlib only.
Talks to the make.fun env via MAKEFUN_ENV_URL.

MIT licensed. See LICENSE.

<sub>Entered on [make.fun](https://make.fun/bounty/tiny-checkers-01-run-20261201)</sub>
