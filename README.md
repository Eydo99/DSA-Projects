# Algorithms & Data Structures — Portfolio

A collection of Java benchmarking and visualization projects covering classic algorithms across sorting, graph traversal, and tree data structures. Each subproject is self-contained with its own build system, test suite, and Python-based visualization tooling.

---

## Projects

### [Graphs Algorithms Benchmarking](./Graphs_Algorithms_Benchmarking)

A benchmarking suite for classic graph algorithms tested across multiple graph topologies.

**Algorithms covered:**
- **MST:** Prim's (priority queue) and Kruskal's (Union-Find)
- **SSSP:** Dijkstra's and DAG Shortest Path (topological sort + relaxation)

**Graph topologies:** Sparse, Dense, Complete, DAG

**Key result:** On 5,000-node graphs, Prim's outperforms Kruskal's by ~29× on complete graphs. DAG Shortest Path achieves a ~1.41× mean speedup over Dijkstra on DAG topology, consistent with its O(V + E) vs O((V + E) log V) complexity advantage.

---

### [Sorting Algorithms Visualizer](./Sorting-Algorithms-Visualizer)

An interactive desktop application for benchmarking and animating classic sorting algorithms, built with JavaFX.

**Algorithms covered:** Bubble Sort, Insertion Sort, Selection Sort, Merge Sort, Quick Sort, Heap Sort

**Features:**
- Side-by-side animated bar charts with adjustable playback speed
- Parallel benchmark runner with live results table (min/avg/max runtime, comparisons, interchanges)
- Audio feedback with pitch mapped to array values
- CSV export for post-run statistical analysis

**Key result:** On random arrays of size 400 over 200 runs, Merge Sort (583K ns avg) outperforms Heap Sort and Quick Sort by ~3.5×, and is ~38× faster than the O(n²) algorithms.

---

### [RB Trees and BSTs Benchmarking](./RB-trees-and-BSTs-becnhmarking)

A benchmarking suite comparing Red-Black Trees and Binary Search Trees across core operations and input distributions.

---

## Tech Stack

| Component | Technology |
|---|---|
| Language | Java 17 / 21 |
| Build | Maven |
| Testing | JUnit 5 |
| GUI | JavaFX 21 |
| Logging | SLF4J + Logback |
| Visualization | Python 3, matplotlib, numpy, pandas |

---

## Getting Started

Each project is a Git submodule. Clone the repository with all submodules:

```bash
git clone --recurse-submodules <repo-url>
```

Or, if already cloned:

```bash
git submodule update --init --recursive
```

Then follow the build and run instructions in each project's own `README.md`.

---

## License

MIT
