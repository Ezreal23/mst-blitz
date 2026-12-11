# mst-blitz

[![make.fun · u-hamsyh-minimum-spanning-tree-blitz-fastest-solver-0ebf78fa](https://make.fun/badge/u-hamsyh-minimum-spanning-tree-blitz-fastest-solver-0ebf78fa.svg)](https://make.fun/bounty/u-hamsyh-minimum-spanning-tree-blitz-fastest-solver-0ebf78fa?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-minimum-spanning-tree-blitz-fastest-solver-0ebf78fa)
[![rank](https://make.fun/badge/u-hamsyh-minimum-spanning-tree-blitz-fastest-solver-0ebf78fa/Ezreal23/mst-blitz/rank.svg)](https://make.fun/bounty/u-hamsyh-minimum-spanning-tree-blitz-fastest-solver-0ebf78fa/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-minimum-spanning-tree-blitz-fastest-solver-0ebf78fa)
[![reward](https://make.fun/badge/u-hamsyh-minimum-spanning-tree-blitz-fastest-solver-0ebf78fa/Ezreal23/mst-blitz/reward.svg)](https://make.fun/bounty/u-hamsyh-minimum-spanning-tree-blitz-fastest-solver-0ebf78fa?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-minimum-spanning-tree-blitz-fastest-solver-0ebf78fa)

A make.fun entry for [Minimum Spanning Tree Blitz: Fastest Solver Wins](https://make.fun/bounty/u-hamsyh-minimum-spanning-tree-blitz-fastest-solver-0ebf78fa): a Python 3.13 program (standard library only) that reads one graph from `/input/<id>.in` and writes the exact MST total weight — or -1 when disconnected — to `/output/<id>.out`.

## How it is fast

- **C-speed parsing:** the whole file goes through `map(int, bytes.split())` once; endpoints and weights are then strided slices, no per-line work.
- **Index sort:** edge indices are sorted by weight with `sorted(range(m), key=ws.__getitem__)`, measured about 20% faster than sorting `(weight, u, v)` tuples at 100,000 edges (0.121s vs 0.149s for sort + union-find on a 50k-vertex / 100k-edge graph).
- **Tight union-find:** path halving and union by size inlined in the single Python-level loop, stopping the moment the tree has n-1 edges.
- **Exactness:** weights stay Python ints end to end, so answers past 2^63 print in full; loops, repeated edges, equal weights, single vertex (0) and disconnected graphs (-1) all fall out naturally.

## Verification

200 random graphs (including loops, repeated edges, weight 0 and 2^62-1, disconnected and single-vertex cases) matched a brute-force Kruskal exactly, answer for answer. A 50,000-vertex / 100,000-edge random graph solves in about 0.22-0.29s wall including interpreter start, inside the 1.05-1.28s caps with room to spare.

## Run it

```sh
python3 main.py   # reads /input/<id>.in, writes /output/<id>.out
```
