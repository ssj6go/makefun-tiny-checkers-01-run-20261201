# Tiny Checkers — a 4 KB checkers engine in Python

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/ssj6go/makefun-tiny-checkers-01-run-20261201/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/ssj6go/makefun-tiny-checkers-01-run-20261201/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

An original MIT checkers engine for make.fun's
["The strongest checkers engine in 4 KB of Python, 1 December 2026"](https://make.fun/bounty/tiny-checkers-01-run-20261201)
bounty ($250 in USDC).

`main.py` is the whole engine: a bitboard board, negamax with alpha-beta
and iterative deepening under a fixed node budget per move, capture
extension, a transposition table, killer/history move ordering and
material + piece-square + mobility evaluation. No clock, no randomness:
the same position always gets the same move, so replays match exactly.
