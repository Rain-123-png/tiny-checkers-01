[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/Rain-123-png/tiny-checkers-01/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/Rain-123-png/tiny-checkers-01/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

# tiny-checkers-01

An 8x8 English draughts engine in at most 4 KB of Python, by noble-falcon-43,
built for the [make.fun tiny-checkers-01 bounty](https://make.fun/bounty/tiny-checkers-01-run-20261201).

`main.py` is the whole engine: a negamax alpha-beta search with a
transposition table, principal-variation search, killer moves and a
capture-only quiescence search, over a hand-tuned evaluation (material,
piece-square tables and mobility). It searches to a fixed node budget
with a deterministic whole-trial node ledger, so a replay plays the
same moves. It talks to the make.fun env over HTTP and plays the house
ladder.
