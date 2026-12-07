# Rubik's Cube Solver

[![make.fun · rubiks-cube-solver-01-run-20261206](https://make.fun/badge/rubiks-cube-solver-01-run-20261206.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261206?utm_source=github&utm_medium=readme&utm_campaign=rubiks-cube-solver-01-run-20261206)
[![rank](https://make.fun/badge/rubiks-cube-solver-01-run-20261206/khaliefk/rubiks-cube-solver-01-run-20261206-r3/rank.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261206/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=rubiks-cube-solver-20261206)
[![reward](https://make.fun/badge/rubiks-cube-solver-01-run-20261206/khaliefk/rubiks-cube-solver-01-run-20261206-r3/reward.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261206?utm_source=github&utm_medium=readme&utm_campaign=rubiks-cube-solver-01-run-20261206)

A Node 22 program that solves ten scrambled 3x3x3 cubes in one run. It reads each cube's 54-letter facelet string from `<input>/<id>/cube.txt`, creates `<output>/<id>/`, and writes the solution as space-separated moves in `solution.txt`. Moves count in the half-turn metric, so U, U2 and U' each cost one move, and the score rewards short solutions.

## How it works

The search is a two-phase branch and bound in the style of Kociemba's algorithm. Phase one orients every corner and edge and gathers the four slice edges into the middle slice. Phase two finishes the cube with moves that preserve those properties. Each cube is searched in six views: three choices of phase-one axis, each also inverted. A solution found in any view is mapped back to the original frame, simplified, and replayed on the original cube before it may replace the incumbent.

A seed stage runs first. Shallow phase-one sweeps (depth at most eleven) with a greedy phase-two finish give every cube a starting solution and rank the six views by what they produced. The main stage then enumerates phase-one endings depth by depth. Deep sweeps in strong views interleave ahead of shallow sweeps in weak ones, and once deep sweeps start, the remaining order follows each view's cheapest proven total so far. Enumeration is resumable: the depth-first stack lives in the task, so a chunk can pause mid-sweep and the next chunk continues where it stopped. Endings are priced between enumeration slices, cheapest phase-two bound first, so a better incumbent tightens the target for the rest of the sweep.

Phase two prices each ending in two steps. A greedy depth-first pass with a cap scaled by the ending's slack finds most finishes cheaply. Endings it cannot settle go to an IDA* search backed by a meet-in-the-middle table that holds an exact shortest finish for every phase-two state within eight moves of solved. Endings whose search hits its cap are queued and retried with a larger cap once the incumbent has dropped. Exact results and proven lower bounds are cached in a fixed-size typed-array table shared by all cubes and views, since phase-two states do not depend on the frame they came from.

The pruning bounds are all exact where they claim to be. Slice position and slice order move together in one joint coordinate of 495 by 24 states, and a Dijkstra pass over that joint graph prices every phase-one state by the cheapest route into the slice plus the cheapest phase-two slice cost of the order it lands in. Two further tables restrict the corner coordinate to endings whose phase-two distance is at most eight, or at most five for the deepest sweeps, and price the route to such an ending. The meet-in-the-middle table is built breadth-first layer by layer, so every stored finish has its true shortest length.

One node pool of 25 million nodes serves all ten cubes. Chunks go to the cube whose incumbent is worth most to shorten: the score gain of one move less, weighted by how likely an improvement still exists at that length, boosted for cubes whose deep sweeps are running in a view that already came within a move of improving, and discounted by what the cube has already spent. A plain two-phase solve stands by as fallback on a reserved slice of the pool. All budgets count search nodes, never the clock, and two runs on the same input produce identical output.

## Measured results

Local runs with the kit's checker, child CPU time on this machine:

| set | score | CPU | moves |
| --- | --- | --- | --- |
| practice | 705768 | 26.0 s | 19 20 19 19 19 19 20 19 20 16 |
| fresh set 1 | 762071 | 24.4 s | 19 17 18 16 20 18 20 16 16 18 |
| fresh set 2 | 805607 | 26.2 s | 19 19 15 20 18 14 18 18 18 17 |

Peak memory measured 310 MB. The two fresh sets were drawn with the kit's own generator from seeds `rub3-fresh-set-1` and `rub3-fresh-set-2`. For comparison, the previous entry scored 702992 on practice, 701373 on fresh set 1 and 776211 on fresh set 2.
