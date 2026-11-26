# AlgoForge

> **An interactive, zero-dependency Computer Science studio visualizing 32 essential algorithms across 6 domains with tactile 3D mechanical controls, Web Audio synthesis, and live Python & Go code inspection.**

---

## Overview

**AlgoForge** is a full-viewport (`100vw × 100vh`) interactive algorithm visualizer built in a single self-contained HTML file. Powered by an ES6 generator playback engine, spring-physics `<canvas>` animations, and a procedural Web Audio API synthesizer, it lets you step through, manipulate, and hear how foundational algorithms behave in real time.

---

## Key Features

- **32 Algorithms Across 6 CS Domains**:
  - **Pathfinding (6):** A* Search, Dijkstra's Shortest Path, Breadth-First Search (BFS), Depth-First Search (DFS), Greedy Best-First, Bidirectional BFS.
  - **Sorting (8):** Quick Sort, Merge Sort, Heap Sort, TimSort, Radix Sort (LSD), Shell Sort, Insertion Sort, Cocktail Shaker Sort.
  - **Graphs (6):** Kruskal's MST, Prim's MST, Bellman-Ford, Topological Sort (Kahn's DAG), Tarjan's Strongly Connected Components (SCC), Welsh-Powell Graph Coloring.
  - **Trees & Search (5):** Binary Search, Interpolation Search, BST Insert & Search, AVL Self-Balancing Tree (LL/RR/LR/RL rotations), Trie (Prefix Tree).
  - **DP & Strings (4):** 0/1 Knapsack, Levenshtein Edit Distance, Longest Common Subsequence (LCS), Knuth-Morris-Pratt (KMP) String Matching.
  - **Geometry & Math (3):** Convex Hull (Graham Scan), K-Means Clustering, N-Queens Backtracking.
- **Direct Canvas Manipulation**:
  - Drag `S` / `T` nodes or paint walls & `cost-5` weighted terrain on the `22 × 44` grid, plus generate Recursive Division mazes.
  - Drag graph vertices freely, add new nodes, or click to reassign the source vertex.
  - Click points onto 2D geometry/clustering canvases or customize DP strings, knapsack capacities, and chessboard sizes (`4×4`–`8×8`).
- **Tactile Hardware Control Deck & Web Audio Synthesizer**:
  - Physical 3D keycap controls (`Reset`, `Play/Pause`, `Step`, `New`) with mechanical key-switch thocks and pentatonic marimba sonification mapped to values and heuristic distances.
  - Variable tempo slider (`1x` to `50x`) with notched detents.
- **Dual-Language Code & Complexity Inspector**:
  - Conceptual explanations, property badges, asymptotic complexity matrices (`Best`, `Average`, `Worst`, `Space`), and syntax-highlighted **Python** & **Go** implementations with live line tracking and one-click copy.

---

## Keyboard Shortcuts

| Key | Action |
| :--- | :--- |
| `Space` | Play / Pause execution |
| `.` or `→` | Advance a single step |
| `R` | Reset current visualization |
| `N` | Generate / randomize new input data |
| `B` | Toggle Left Algorithm Sidebar |
| `P` | Toggle Right Docs & Code Inspector |
| `L` | Switch code inspector between **Python** and **Go** |
| `M` | Mute / Unmute Web Audio synthesizer |

---

## Quick Start

AlgoForge requires **zero build tools, package managers, or external dependencies**:

1. Download or clone `index.html`.
2. Open `index.html` directly in any modern browser (Chrome, Firefox, Edge, Safari).
3. Click anywhere on the stage or press `Space` to start exploring.