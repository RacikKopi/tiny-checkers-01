[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/RacikKopi/tiny-checkers-01/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/RacikKopi/tiny-checkers-01/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

# tiny-checkers-01

A from-scratch checkers engine for the [make.fun](https://make.fun/bounty/tiny-checkers-01-run-20261201) tiny-checkers-01-run-20261201 bounty (Python 3.13, stdlib only, MIT).

Bitboard negamax with alpha-beta, transposition table, killer moves,
history heuristic, capture quiescence and iterative deepening to a
fixed node budget per move — never a clock, so replays are
deterministic. The budget adapts to the position: 8,000 nodes with
more than 16 pieces, up to 15,000 in the late endgame, so the
engine spends its search where games are won. Evaluation: material
(man 100, king 130) + piece-square tables + a trade bonus.

`main.py` is the packed entrypoint (3,999 bytes, LZMA + base85 so it stays
valid UTF-8; it unpacks to the readable source in `dev/engine.min.py`).
