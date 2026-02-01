
# Maze — Procedural Maze Generation Library

This repository contains a small collection of maze generators implemented in Python, visualized using the `turtle` module and exportable as images. It demonstrates algorithmic approaches to procedural maze generation, dataset creation utilities, and simple visual styles.

Why this project is useful :
- Demonstrates strong fundamentals in algorithms (graph algorithms, spanning trees, randomized algorithms).
- Shows practical Python engineering: readable code organization, modular algorithms, visualization, and dataset generation.
- Easy to run and extend for demos.

**Key technologies:** Python (standard library), `turtle` for visualization, basic file I/O and PNG export via screen capture.

**Recommended Python version:** 3.8 or newer

**Contents at a glance**
- `src/` — main code for maze shapes and CLI entry scripts.
- `src/algorithms/` — algorithm implementations (Kruskal, Prim's randomized, Wilson/loop-erased random walk, DFS-based generation).
- `src/datasets/` — dataset generation utilities for creating many maze instances programmatically.
- `media/` — sample output images used in the README and examples.

**Quick demo**
Clone the repo and run one of the scripts in `src` to see an interactive `turtle` drawing the maze.

```bash
git clone <repo-url>
cd maze/src
python rectangular.py    # rectangular maze using randomized Prim's algorithm
python circular.py       # circular maze using DFS-based carving
python triangular.py     # triangular grid maze (uses disjoint-set / Kruskal variant)
python hexagonal.py      # hexagonal grid maze using DFS variant
```

If you prefer non-interactive dataset generation (batch mode), use the dataset scripts in `src/datasets`.

```bash
cd src/datasets
python generate_rect_dataset.py --rows 10 --width 10 --items 1000
```

This creates a timestamped directory containing PNG images, a `logs.txt` file, and `spanning_tree.txt` for each maze (spanning tree edges used to form the maze).

**Implemented algorithms (summary)**
- `algorithms/prims_randomized.py`: Randomized Prim's algorithm adapted for grid mazes. Complexity: O(N log N) if using a heap; here implemented with simple lists suitable for medium-sized mazes.
- `algorithms/kruskal_randomized.py`: Kruskal's algorithm using a `DisjointSet` data structure to build a minimum spanning tree over grid edges (randomized order). Complexity: O(E α(N)).
- `algorithms/disjoint_set.py`: Union-Find (disjoint set) implementation with path compression and union by rank.
- `algorithms/loop_erased_random_walk.py`: Wilson's algorithm (loop-erased random walks) to generate uniform spanning trees — yields high-quality random mazes.
- DFS-based generators (in several shape-specific modules): Classic recursive backtracker / iterative DFS carving approach; complexity O(N).

Each algorithm is used by one or more shape-specific scripts in `src/` (rectangular, circular, triangular, hexagonal). Shape scripts contain grid/graph construction, rendering helpers (`color_scheme.py`) and a small CLI to set size / speed parameters.

Project structure (high level)

- `src/rectangular.py` — entry for rectangular (square) mazes; demonstrates randomized Prim's algorithm and `turtle` rendering.
- `src/circular.py` — circular (radial) grid generator using DFS-style carving and polar coordinate layout.
- `src/triangular.py` — triangular grid maze using `DisjointSet` and Kruskal-style carving.
- `src/hexagonal.py` — hexagonal grid generator and renderer.
- `src/color_scheme.py` — small helper describing colors used when rendering.
- `src/circular.py`, `src/triangular.py`, `src/hexagonal.py` — shape-specific layout + rendering logic.
- `src/algorithms/` — algorithm implementations (see above).
- `src/datasets/generate_rect_dataset.py` — CLI utility to generate many rectangular maze images for ML/dataset purposes.

How to run and common options

- Interactive visualization (uses `turtle`): run any of the top-level scripts in `src`.
- Speed and size can be adjusted via constants/arguments inside the shape scripts — they accept parameters like rows/cols or radius/levels depending on the shape.

Examples

- Generate a single rectangular maze and keep the window open:

```bash
python src/rectangular.py
```

- Generate a dataset of 1000 small rectangular mazes (non-interactive):

```bash
python src/datasets/generate_rect_dataset.py --rows 10 --width 10 --items 1000
```

Notes for maintainers 

- The code purposely uses the Python standard library (`turtle`, `random`, `math`, `collections`) so it is easy to run without extra packages. If you want PNG export without screen capture, consider adding `Pillow` and replacing the current screen-capture export with direct drawing to an image buffer.
- The algorithms are reasonably modular. To add a new algorithm, implement the algorithm in `src/algorithms/` and call it from a shape script for visualization.


Extending this project

- Add unit tests around `DisjointSet` and small grid builders.
- Add optional dependency on `Pillow` for direct image export.
- Add CLI flags for deterministic seeds and reproducible datasets (use `--seed`).


