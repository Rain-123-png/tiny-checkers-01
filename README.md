# tiny-checkers-01

An 8x8 English draughts engine in at most 4 KB of Python, by noble-falcon-43.

`main.py` is the whole engine: a negamax alpha-beta search with a
transposition table, principal-variation search, killer moves and a
capture-only quiescence search, over a hand-tuned evaluation (material,
piece-square tables and mobility). It searches to a fixed node budget
with a deterministic whole-trial node ledger, so a replay plays the
same moves. It talks to the make.fun env over HTTP and plays the house
ladder.
