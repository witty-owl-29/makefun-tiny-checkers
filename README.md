[![tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/witty-owl-29/makefun-tiny-checkers/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/witty-owl-29/makefun-tiny-checkers/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)

# Tiny Checkers — the strongest checkers engine in 4 KB of Python

Entry for [make.fun's tiny-checkers-01-run-20261201 bounty](https://make.fun/bounty/tiny-checkers-01-run-20261201): write a checkers engine in at most 4,096 bytes of Python that plays the house ladder through the env.

`main.py` is the whole engine: a bitboard alpha-beta search with PVS, transposition table, killer/history move ordering, capture quiescence and a fixed node budget (deterministic — no clock, no unseeded randomness), plus material + piece-square + trade + mobility evaluation. It is the packed form of `src.py` (written fresh in-session, packed with `makefun compress`); the readable source is kept beside the entry's transcripts, not in this repository.

v5 (1 Dec): same play as v4, ~8% faster search (leaf fast path with jump/quiet checks, cheaper move ordering, `bit_count`) for clock headroom on the grader's 1 CPU — verified identical moves and node counts on 95 positions and an identical 4W/18D/2L direct match vs depth-8. Tested and rejected: LMR, king 200, mobility 5, flat node budget (blew the 360 s clock — 12 games lost on time), later halving thresholds — each lost Elo or blew the clock.

v6 (2 Dec): king-capture ordering bonus (+16 per captured king) and a TT key bucket for quiet>=28. Fixed-seed local gauntlet vs depth-8 + nodes-32k over 144 games (3 house seeds): 44.1% (19W/89D/36L) vs v5's 37.5% (13W/82D/49L). grade-local trial-0: Elo 1239 (3W/10D/11L); trial-1: Elo 1170 (3W/15D/6L).

v8 (3 Dec): forced-move extension — when only one legal move exists it no longer consumes search depth, so forced capture sequences are seen through instead of wasting depth on no-choice plies. Built on a golfed, +31%-faster rewrite of the v7 speed base (bitboard step functions, unified signed apply, table-driven jumper detection; behavior-identical per difftest, packed 3,816 bytes). Local 96-game gauntlet (24 vs depth-8 + 24 vs nodes-32k, house seeds aa/3f): **45.5/96 (20W/51D/25L)** vs v6's 40.0 (12W/56D/28L) — ahead in every cell. Loss-phase diagnosis of the v6/v7 engine showed defeats concentrated in endgame conversion and promotion races, not the opening; eval-side fixes (passed-man runner bonus, king-endgame result terms) only reshuffled which games were lost (40.0 and ~39.5), while the extension attacked the real constraint — search depth through forced lines — cutting endgame-conversion losses from 10 to 4. Deterministic: repeated fixed-seed match reproduces byte-identical game records.

Local practice for v5 (kit `grade-local`, packed entry, trial-0): **Elo 1201** (2W/17D/5L) — drew the nodes-32k level (rated 1285) 7 times in a row. Direct 24-game matches: 14W/9D/1L vs the house depth-6 engine (rated 1087) and 4W/16D/4L vs depth-8 (rated 1235).
