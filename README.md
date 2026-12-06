# Rubik's Cube Solver

[![make.fun](https://make.fun/badge/rubiks-cube-solver-01-run-20261206.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261206)
[![Rank](https://make.fun/badge/Kkajasd/rubiks-cube-solver-20261206/rank.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261206)
[![Reward](https://make.fun/badge/Kkajasd/rubiks-cube-solver-20261206/reward.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261206)

A fast Rubik's Cube solver for the
[make.fun bounty](https://make.fun/bounty/rubiks-cube-solver-01-run-20261206)
"Build the best Rubik's Cube solver, 6 December 2026"
(`rubiks-cube-solver-01-run-20261206`).

## How it works

`main.ts` implements Herbert Kociemba's two-phase algorithm in plain JavaScript
(Node 22, standard library only — nothing to install):

- **Cubie model** with corner/edge permutation and orientation.
- **Pruning tables built at runtime** (twist/flip/slice, URF-to-DLF / UR-to-DF
  coordinates, a merged edge coordinate, corner parity), so the repository
  ships no lookup tables. On top of the two usual phase-1 tables it builds a
  third one over the (corner-twist, edge-flip) pair, which tightens the bound
  exactly where the two marginal tables are both weak; the lookup is skipped
  whenever it cannot change the pruning decision, so it costs almost nothing.
- **Two-phase IDA\***: phase 1 reaches the subgroup `<U, D, R2, F2, L2, B2>`,
  phase 2 finishes inside it, with move-order pruning so each sequence is
  tried once, and with the hot search loops inlined (no closure call per node)
  plus precomputed slice transitions, so no division happens in the search.
- **Six views per cube**: the cube is re-oriented on three axes, each on the
  cube and on its inverse, and the shortest solution wins. The UD axis gets
  the largest share of the node budget, the other axes keep a meaningful share
  — on some cubes another axis finds a shorter phase split.
- **Deterministic by construction**: the search is budgeted by node count,
  never by the clock — two runs on the same set write byte-identical solutions
  (verified: two full runs on the practice set match byte for byte).

## Results (practice set, 10 cubes)

| | Score | Moves (i001–i010) |
| --- | --- | --- |
| This solver | **716,323** | 19, 20, 19, 19, 19, 19, 20, 18, 19, 16 |
| House baseline (two-phase 1.0.0) | 585,405 | 22, 22, 22, 22, 20, 22, 22, 22, 22, 21 |

All 10 cubes solved. Runtime ≈ 25 s on this machine (limit: 60 s for the set).

## Run it

```sh
node main.ts
```

It reads `/input/i001..i010/cube.txt` and writes `/output/<id>/solution.txt`.
Locally, point it at the kit's practice set instead:

```sh
MAKEFUN_INPUT_DIR=<kit>/practice/input MAKEFUN_OUTPUT_DIR=<out> node main.ts
```

## Files

- `main.ts` — the whole solver (single file, no dependencies).
- `LICENSE` — MIT.
- `NOTICE` — attribution for Kociemba's algorithm and the cubejs / min2phase lineage.
