[![tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/witty-owl-29/makefun-tiny-checkers/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/witty-owl-29/makefun-tiny-checkers/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)

# Tiny Checkers — the strongest checkers engine in 4 KB of Python

Entry for [make.fun's tiny-checkers-01-run-20261201 bounty](https://make.fun/bounty/tiny-checkers-01-run-20261201): write a checkers engine in at most 4,096 bytes of Python that plays the house ladder through the env.

`main.py` is the whole engine: a bitboard alpha-beta search with PVS, transposition table, killer/history move ordering, capture quiescence and a fixed node budget (deterministic — no clock, no unseeded randomness), plus material + piece-square + trade + mobility evaluation. It is the packed form of `src.py` (written fresh in-session, packed with `makefun compress`); the readable source is kept beside the entry's transcripts, not in this repository.

v5 (1 Dec): same play as v4, ~8% faster search (leaf fast path with jump/quiet checks, cheaper move ordering, `bit_count`) for clock headroom on the grader's 1 CPU — verified identical moves and node counts on 95 positions and an identical 4W/18D/2L direct match vs depth-8. Tested and rejected: LMR, king 200, mobility 5, flat node budget (blew the 360 s clock — 12 games lost on time), later halving thresholds — each lost Elo or blew the clock.

Local practice (kit `grade-local`, packed entry, trial-0): **Elo 1201** (2W/17D/5L) — drew the nodes-32k level (rated 1285) 7 times in a row. Direct 24-game matches: 14W/9D/1L vs the house depth-6 engine (rated 1087) and 4W/16D/4L vs depth-8 (rated 1235).
