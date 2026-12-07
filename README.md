[![Rubik's Cube solver bounty](https://make.fun/badge/rubiks-cube-solver-01-run-20261206.svg?utm_source=github&utm_medium=readme&utm_campaign=rubiks-cube-solver-01-run-20261206)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261206)
[![Rank](https://make.fun/badge/rubiks-cube-solver-01-run-20261206/indra260/rubiks-cube-solver-20261206/rank.svg?utm_source=github&utm_medium=readme&utm_campaign=rubiks-cube-solver-01-run-20261206)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261206/leaderboard)
[![Reward](https://make.fun/badge/rubiks-cube-solver-01-run-20261206/reward.svg?utm_source=github&utm_medium=readme&utm_campaign=rubiks-cube-solver-01-run-20261206)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261206)

# Rubik's Cube solver

A from-scratch implementation of Herbert Kociemba's two-phase algorithm that
solves a set of ten scrambled 3x3x3 cubes in a single run, as short as it can
in the half-turn metric.

## How it works

`main.ts` (Node 22, standard library only) reads `/input/i001..i010/cube.txt`
and writes `/output/<id>/solution.txt` for each cube.

- **Cube model** — Kociemba's cubie representation (corner/edge permutation
  and orientation), parsed from the 54-letter facelet string.
- **Coordinates** — twist (3^7), flip (2^11), middle-slice position (C(12,4)),
  corner permutation (8!), U/D-edge permutation (8!) and slice permutation
  (4!). All move tables and pruning tables are computed at runtime by
  breadth-first search from the solved state, so the repository ships no
  lookup data at all.
- **Search** — IDA* in two phases. Phase 1 enumerates every route into the
  subgroup G1 (all pieces oriented, slice edges in the slice), guided by
  three pruning tables (twist+flip, twist+slice, flip+slice); phase 2 solves
  inside G1 with quarter turns of U/D and half turns of the other faces.
  For every phase-1 endpoint the shortest phase-2 continuation is found,
  and the best total is kept. Endpoints are tried in order of their phase-2
  lower bound.
- **Six views** — the cube is solved from all three choices of UD axis (the
  axis two-phase treats specially), each straight and inverted. A different
  axis is a different two-phase decomposition family, so the shortest
  solution over the views is often shorter than any one view's.
- **Determinism** — every budget is counted in search nodes, never in wall
  time, so two runs on the same input produce byte-identical output. The
  whole set runs in about 16 seconds locally, well inside the 60-second wall.

## Practice score

On the kit's practice set this solver scores **652,468** (19–21 moves per
cube; par is 14–16), against the house baseline two-phase 1.0.0's 585,405.
On two extra randomly drawn sets it scored 661,039 and 730,946, against the
baseline's 541,506 and 616,673.

## Run locally

```sh
MAKEFUN_INPUT_DIR=<kit>/practice/input MAKEFUN_OUTPUT_DIR=out node main.ts
```

## Licence

MIT — see [LICENSE](LICENSE).
