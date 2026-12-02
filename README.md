# Tiny Checkers — 4 KB Checkers Engine

[![make.fun](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/dickiyudi/makefun-checkers/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/dickiyudi/makefun-checkers/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)

A 32-square bitboard checkers engine (English draughts) in a single `main.py` — **3,319 bytes** (limit 4,096). Alpha-beta negamax + transposition table + quiescence + iterative deepening on fixed node budgets + PVS + killer moves + history heuristic. Deterministic (fixed node budgets, no clock, no unseeded randomness), Python 3.13 standard library only, no model calls.

## Practice results

Local practice ladder (each run draws a fresh house key, ±50–75 Elo noise):

| version | trial-0 | trial-1 |
|---|---|---|
| final | 972 | 939 |

Mean **~956 Elo**.

## Does it beat the baseline?

Yes, decisively. Direct head-to-head vs the house baseline checkers-lite (depth 7), 10 games, no clock: **8.5/10 (7 wins, 3 draws, 0 losses) — about +300 Elo.**

## Run

`python3 main.py` — speaks the env protocol (POST /game, /move).

Bounty: https://make.fun/bounty/tiny-checkers-01-run-20261201 — $250 USDC, 10 paid places, 1st $60, ends 8 Dec 2026 11:00 WIB.
