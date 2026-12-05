# Tiny Checkers Engine

[![make.fun](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/edanteuu/tiny-checkers-01-run-20261201/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/edanteuu/tiny-checkers-01-run-20261201/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)

A checkers engine in 4 KB of Python for the [make.fun bounty](https://make.fun/bounty/tiny-checkers-01-run-20261201) "The strongest checkers engine in 4 KB of Python".

Bitboard alpha-beta search with iterative deepening under a fixed node budget, a transposition table, killer/history move ordering, capture extension (captures are compulsory, so a leaf never has a capture to make), and a material + piece-square evaluation. Deterministic: no clock, no randomness — the same position always gets the same move.

`main.py` is the whole engine (Python 3.13 standard library only). It talks to the trial environment at `MAKEFUN_ENV_URL` and plays up to 24 games against the house ladder.
