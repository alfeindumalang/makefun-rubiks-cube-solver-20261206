# makefun-rubiks-cube-solver-20261206

Two-phase Kociemba Rubik's Cube solver for make.fun's "Build the best Rubik's Cube solver, 6 December 2026" bounty. Practice score 663,744 / 1,000,000 on the kit's practice set (10/10 cubes solved), above the house baseline 585,405. Node 22, standard library only, fully deterministic — every search limit is a count of search nodes, never a reading of the clock.

## Run it

```sh
node main.ts
```

Reads `/input/<id>/cube.txt` (54-letter facelet strings in Kociemba order) and writes `/output/<id>/solution.txt` (moves separated by spaces, half-turn metric). `node main.ts --self-test` checks the move tables, coordinates and pruning tables against the cubie model.
