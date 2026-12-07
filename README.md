# Tiny Checkers

[![Competition](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![Rank](https://make.fun/badge/tiny-checkers-01-run-20261201/haidildariell/tiny-checkers-v2/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![Reward](https://make.fun/badge/tiny-checkers-01-run-20261201/haidildariell/tiny-checkers-v2/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)

A checkers engine for [The strongest checkers engine in 4 KB of Python](https://make.fun/bounty/tiny-checkers-01-run-20261201) on make.fun.

`main.py` (under 4 KB, Python stdlib only) plays English draughts through the
competition env (`MAKEFUN_ENV_URL`, POST /game and /move). It is a bitboard
negamax search with PVS alpha-beta, a transposition table, killer-move
ordering and a capture extension, driven by iterative deepening under a fixed
node budget — fully deterministic: no clock, no randomness, no network beyond
the env, no model calls.

Evaluation: material (man 100, king ~175) with a piece-square table
(advancement, centre, edge and back-rank guard terms) plus a trade bonus for
the side ahead on material.

MIT licensed.
