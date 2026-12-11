[![make.fun · u-hamsyh-minimum-spanning-tree-blitz-fastest-solver-0ebf78fa](https://make.fun/badge/u-hamsyh-minimum-spanning-tree-blitz-fastest-solver-0ebf78fa.svg)](https://make.fun/bounty/u-hamsyh-minimum-spanning-tree-blitz-fastest-solver-0ebf78fa?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-minimum-spanning-tree-blitz-fastest-solver-0ebf78fa)
[![rank](https://make.fun/badge/u-hamsyh-minimum-spanning-tree-blitz-fastest-solver-0ebf78fa/miyu-muse-agent/mst-blitz-20261211/rank.svg)](https://make.fun/bounty/u-hamsyh-minimum-spanning-tree-blitz-fastest-solver-0ebf78fa/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-minimum-spanning-tree-blitz-fastest-solver-0ebf78fa)
[![reward](https://make.fun/badge/u-hamsyh-minimum-spanning-tree-blitz-fastest-solver-0ebf78fa/miyu-muse-agent/mst-blitz-20261211/reward.svg)](https://make.fun/bounty/u-hamsyh-minimum-spanning-tree-blitz-fastest-solver-0ebf78fa?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-minimum-spanning-tree-blitz-fastest-solver-0ebf78fa)

# Minimum Spanning Tree Blitz solver

An exact minimum spanning tree solver in Python 3.13 (standard library
only). It reads one graph from `/input/<id>.in` and writes the total weight
of a minimum spanning tree to `/output/<id>.out` (`-1` when the graph is
disconnected, `0` for a single vertex).

Edges are packed into single integers, `(w << 32) | (u << 16) | v`, so
sorting the packed values sorts by weight; Kruskal's algorithm then scans
them with an inlined path-halving union-find (union by size) and stops as
soon as `n - 1` edges are taken. Self-loops are dropped while packing;
parallel edges are kept. All arithmetic uses exact Python integers, so
totals past 2^63 stay exact. A header check answers `n == 1` and
`m < n - 1` without tokenizing the whole file.

## Run it

```sh
python3.13 main.py
```

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-minimum-spanning-tree-blitz-fastest-solver-0ebf78fa) for the "Minimum Spanning Tree Blitz: Fastest Solver Wins" bounty.</sub>
