# Checkers 4KB (make.fun tiny-checkers-01-run-20261201)

Single-file Python checkers engine (English draughts, OpenSpiel dialect).

Bitboard move generator, negamax alpha-beta with a transposition table and
history ordering, iterative deepening to depth 10 with a fixed 32000-node
budget per move, capture quiescence, and a house-style evaluation (material +
piece-square terms + trade bonus). Deterministic: fixed depth and fixed node
budget, no clock, no randomness, no model calls. Python 3.13 stdlib only.
Talks to the make.fun env via MAKEFUN_ENV_URL.

MIT licensed. See LICENSE.
