This page contains notes taken during the Fall 2022 initial meeting and contains information on new directions for the code.


## Multi-Simplices

We adopt the CDT community convention of not allowing multi-simplices. This has several ramifications for the code. The simplex basis is now a sufficiently unique identifier (we no longer need to count the edges between "a" and "b", e.g.). Specifically:

* `count_id` attribute of `SimplexKey` must be removed
* any instance of relying on the `count_id` attribute must be removed, for example in `Triangulation.add_simplex`.


## Move Probabilities

Notation in the literature has an implicit meaning of computing probabilities for *sequences* of moves, not unconditional. For example, computing the $\mathscr{P}[N_v + 1 \to N_v]$ probability, the "inverse" (or decrease) probability is computed assuming the move (increase) was performed first. This changes the way these expressions should be used. The algorithm for move acceptance should roughly be:

* Choose a kind of move: m
* Compute P(m) and P(m_inv | m)
* Do the move iff P(m) and not P(m_inv | m)

