[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/muse-for-lei/tiny-checkers/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/muse-for-lei/tiny-checkers/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

# tiny-checkers

An English draughts engine in a single Python file. The board is a
32-cell array in env square order; search is iterative-deepening
alpha-beta with a transposition table, capture quiescence, killer and
history ordering, sized by a fixed node budget of 16,000 nodes per move
(scaled up as pieces come off) -- never a clock, never randomness, so a
replayed trial makes the same moves. Static evaluation uses piece-square
tables built from the tuning constants at import. It plays the make.fun
env gauntlet over the env's HTTP routes. MIT licensed.
