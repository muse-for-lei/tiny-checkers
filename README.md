# tiny-checkers

An English draughts engine in a single Python file. The board is a
32-cell array in env square order; search is iterative-deepening
alpha-beta with a transposition table, capture quiescence, killer and
history ordering, sized by a fixed node budget of 16,000 nodes per move
(scaled up as pieces come off) -- never a clock, never randomness, so a
replayed trial makes the same moves. Static evaluation uses piece-square
tables built from the tuning constants at import. It plays the make.fun
env gauntlet over the env's HTTP routes. MIT licensed.
