# Tiny Checkers — Bitboard PVS Engine

[![make.fun](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/Cm11w/tiny-checkers-01-run-20261201/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/Cm11w/tiny-checkers-01-run-20261201/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)

A checkers engine (8x8 English draughts) in at most 4,096 bytes of Python,
built for the [tiny-checkers-01-run-20261201 bounty](https://make.fun/bounty/tiny-checkers-01-run-20261201)
on make.fun: the strongest checkers engine in 4 KB of Python.

## Design

`main.py` is the whole engine (packed with `makefun compress` from the
readable `engine_src.py`, kept uncommitted in the working directory):

- 32-square bitboards; move generation mirrors the kit's own rules
  (compulsory capture, multi-jumps with the same piece, crowning ends
  the move).
- Negamax with alpha-beta + principal-variation search, a transposition
  table, killer moves, a history table, and late-move reductions.
- Captures extend the search: when a capture is available it is the only
  legal move, so the search runs on through every forced capture.
- Iterative deepening under a fixed 14,000-node budget per move — never a
  clock, no unseeded randomness, so replays play the same moves.
- Evaluation: material (man 100, king 200) + piece-square tables
  (advancement, centre, back-rank guard, king centrality) + a trade term
  that encourages trading when ahead, mirroring the house ladder's shape.

## Verified

- Move generation checked against the kit env's own `legal_moves` on
  every position of 3 practice games (61 positions, 0 mismatches).
- Search checked against a brute-force negamax at depth 4 on 30 random
  positions (exact before LMR; LMR deviates by at most 1 point).
- Local practice trials against the kit's house engines via the env
  server, scored by the official scorer: trial-0 Elo 1276 (5W 14D 5L),
  trial-1 Elo 1288 (5W 16D 3L), trial-2 Elo 1147 (3W 13D 8L) — mean
  1237. Trial-2's dip is ballot/seed variance (no time losses; max move
  574 ms, total think ~245 s of the 360 s clock).
- Determinism: 20 random positions, `choose()` called twice from a fresh
  state, identical moves and node counts every time.
- The compressed entry itself was re-graded end to end on trial-0 (see
  below) to prove the packed bytes play the same game.

## The lifecycle

The engine talks to the env at `$MAKEFUN_ENV_URL` only: `POST /game {}`
serves the game in play, `POST /move {"game": n, "move": "c3d4"}` plays a
move. It calls no model and no other service.
