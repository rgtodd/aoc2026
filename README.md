# Advent of Code 2026

Solutions to [Advent of Code 2026](https://adventofcode.com/2026) puzzles, implemented in Python as Jupyter notebooks.

## Project Structure

```
aoc2026/
  Day N Problem M.ipynb   # Solution notebooks (25 total, Days 1-12)
  data/
    day1.txt ... day12.txt # Puzzle input files
  .venv/                   # Python virtual environment
```

## Solutions Overview

| Day | Problem 1 | Problem 2 | Key Algorithms |
|-----|-----------|-----------|----------------|
| 1 | Frequency counting | Least-common values | `Counter` |
| 2 | Color cycle distance | Maximize distance | Modular arithmetic, greedy |
| 3 | Axis-aligned squares | Rotated squares | 2D geometry, vector rotation |
| 4 | Barcode periodicity | Giant barcode | String period detection |
| 5 | Reachable displays (3 presses) | Reachable displays (unlimited) | BFS over state space |
| 6 | Graph center | Grid reconstruction | BFS eccentricity, dihedral transforms |
| 7 | Recursive resolution | Symbolic propagation | Union-find, symbolic algebra |
| 8 | String extension | Lazy index tracing | Simulation, inverse function iteration |
| 9 | Trace tile deduction | Hamiltonian cycle | Constraint propagation, union-find |
| 10 | Robot evacuation | Broadcast moves | BFS + bitmask DP, A\* search |
| 11 | Program simulation | Inverse execution | Direct execution, backward interval analysis |
| 12 | Fractal room distances | | Hierarchical BFS + Dijkstra |

## Algorithms

### Breadth-First Search (BFS)

BFS is the workhorse of this project, appearing in Days 5, 6, 10, and 12. It explores all states at distance *d* before any at distance *d+1*, guaranteeing shortest paths in unweighted graphs.

**Day 5 (Microwave Display)** uses BFS over an integer state space where each button press is a state transition:

```mermaid
graph LR
    S0["0"] -->|"press 2"| S2["2"]
    S0 -->|"press 5"| S5["5"]
    S2 -->|"press 3"| S23["23"]
    S2 -->|"x2"| S4["4"]
    S5 -->|"press 2"| S52["52"]
    S5 -->|"÷3"| S1["1"]

    style S0 fill:#4a90d9,color:#fff
    style S2 fill:#7ab648,color:#fff
    style S5 fill:#7ab648,color:#fff
    style S23 fill:#e8a838,color:#fff
    style S4 fill:#e8a838,color:#fff
    style S52 fill:#e8a838,color:#fff
    style S1 fill:#e8a838,color:#fff
```

**Day 10 (Robot Evacuation)** pairs BFS with bitmask DP to solve a minimum-cost assignment problem:

```mermaid
graph TD
    subgraph "Phase 1: BFS Shortest Paths"
        R1["Robot 1"] --> S1["Shelter A: cost 3"]
        R1 --> S2["Shelter B: cost 5"]
        R2["Robot 2"] --> S3["Shelter A: cost 4"]
        R2 --> S4["Shelter B: cost 2"]
    end

    subgraph "Phase 2: Bitmask DP"
        DP0["dp[00] = 0"] --> DP1["dp[01] = 3<br/>R1→A"]
        DP0 --> DP2["dp[10] = 5<br/>R1→B"]
        DP1 --> DP3["dp[11] = 3+2 = 5<br/>R1→A, R2→B ✓"]
        DP2 --> DP4["dp[11] = 5+4 = 9<br/>R1→B, R2→A"]
    end

    style DP3 fill:#7ab648,color:#fff
```

### A\* Search

Day 10 Problem 2 upgrades from BFS to A\* for a dramatic speedup. Robots receive broadcast instructions simultaneously, so the search space is the joint tuple of all robot positions. The heuristic — the maximum individual shortest-distance-to-shelter — is admissible because one broadcast moves each robot at most one step closer.

```mermaid
graph TD
    A["Joint State<br/>(R1 pos, R2 pos, R3 pos)"]
    A -->|"broadcast UP"| B["(R1', R2', R3')"]
    A -->|"broadcast DOWN"| C["(R1'', R2'', R3'')"]
    A -->|"broadcast LEFT"| D["(R1''', R2''', R3''')"]
    A -->|"broadcast RIGHT"| E["(R1'''', R2'''', R3'''')"]

    F["h = max(dist_to_shelter)"]

    B --> F
    C --> F
    D --> F
    E --> F

    style A fill:#4a90d9,color:#fff
    style F fill:#e8a838,color:#fff
```

> **Performance**: A\* reduced Region 2 solve time from ~235 seconds (BFS) to ~0.6 seconds.

### Constraint Propagation

Used in Days 4, 9, and 11, constraint propagation iteratively narrows possibilities until a unique solution remains.

**Day 9 (Mainboard Traces)** deduces damaged tile types by checking neighbor connections:

```mermaid
flowchart TD
    Start["Damaged cell '.'"] --> Check["Check all 4 neighbors"]
    Check --> Must["Must-connect directions<br/>(neighbor connects toward us)"]
    Check --> MustNot["Must-not-connect directions<br/>(edge, obstruction, or<br/>neighbor faces away)"]
    Must --> Filter["Filter 6 tile types<br/>against constraints"]
    MustNot --> Filter
    Filter --> One{"Exactly<br/>one type<br/>remaining?"}
    One -->|Yes| Deduce["Deduce tile type"]
    One -->|No| Skip["Skip for now"]
    Deduce --> Repeat["Repeat until stable"]
    Skip --> Repeat

    style Deduce fill:#7ab648,color:#fff
    style Start fill:#4a90d9,color:#fff
```

The six tile types and their connections:

```
 |     -     F     7     L     J
 ↑     ←→    ↓→    ←↓    ↑→   ←↑
 ↓
```

### Union-Find (Disjoint Set Union)

Union-find tracks connected components efficiently with near-constant-time operations. It appears in Days 7 and 9.

**Day 9 Problem 2** uses union-find to enforce a Hamiltonian cycle constraint — if connecting two cells would close a loop smaller than the full cycle, that edge is forbidden:

```mermaid
flowchart LR
    subgraph "Before Edge"
        A1["Component A<br/>{1,2,3}"] ~~~ B1["Component B<br/>{4,5,6}"]
    end

    subgraph "Adding Edge 3-4"
        AB["Merged Component<br/>{1,2,3,4,5,6}"]
    end

    subgraph "Forbidden: Edge 1-6"
        X["Would close premature loop!<br/>Only 6 of 20 cells"]
    end

    A1 --> AB
    B1 --> AB
    AB --> X

    style X fill:#d94a4a,color:#fff
    style AB fill:#7ab648,color:#fff
```

**Day 7 Problem 2** uses union-find to discover equivalent variables — when two variables share identical "between" operands or matching "from" offsets, they are merged into equivalence classes, simplifying the constraint system.

### Symbolic Constraint Propagation

Day 7 Problem 2c solves a system of location constraints using symbolic algebra with exact `Fraction` arithmetic. Each variable is represented as a linear expression over unknown basis variables:

```mermaid
flowchart TD
    R1["Rule: B = midpoint(A, C)"] --> E1["B = 0.5·A + 0.5·C"]
    R2["Rule: A = D + offset(3,4)"] --> E2["A = D + (3, 4)"]
    E1 --> Sub["Substitute A into B's expression"]
    E2 --> Sub
    Sub --> Result["B = 0.5·D + (1.5, 2) + 0.5·C"]
    Result --> More["Continue substituting<br/>until all unknowns resolve"]

    style Result fill:#e8a838,color:#fff
    style More fill:#7ab648,color:#fff
```

### Backward Interval Analysis

Day 11 Problem 2 inverts a program to find all inputs producing a given output. Each instruction is inverted in reverse order, propagating intervals backward:

```mermaid
flowchart RL
    Target["Target: {2026}"] --> I3["Invert: acc = acc + 5<br/>→ shift by -5<br/>{2021}"]
    I3 --> I2["Invert: acc = 10 - acc<br/>if acc < 8<br/>→ split into 2 cases"]
    I2 --> Case1["Executed: invert transform,<br/>intersect with acc < 8<br/>→ intervals"]
    I2 --> Case2["Skipped: identity,<br/>intersect with acc ≥ 8<br/>→ intervals"]
    Case1 --> Merge["Merge intervals"]
    Case2 --> Merge
    Merge --> I1["Invert previous<br/>instruction..."]

    style Target fill:#4a90d9,color:#fff
    style Merge fill:#7ab648,color:#fff
```

Each conditional instruction can at most double the number of intervals, but interval merging after each step prevents combinatorial blowup.

### Hierarchical Shortest Paths (Fractal Decomposition)

Day 12 solves shortest paths through a fractal structure — rooms defined recursively as 19x19 grids of sub-rooms, expanded 9 levels deep (19^9 ~ 322 billion cells). Direct pathfinding is impossible, so the solution exploits the fractal structure:

```mermaid
flowchart TD
    subgraph "Level 0: Mundane Rooms"
        M["19×19 walkable grid"]
        M --> BFS["BFS from each doorway<br/>(4 doorways per room)"]
        BFS --> D0["Doorway-to-doorway<br/>distance matrix"]
    end

    subgraph "Level 1: First Recursion"
        R["19×19 grid of sub-rooms"]
        D0 --> G["Build graph:<br/>nodes = (sub_room, door_side)<br/>edges = traversal + crossing"]
        G --> Dij["Dijkstra"]
        Dij --> D1["Composite doorway-to-doorway<br/>distance matrix"]
    end

    subgraph "Levels 2-9"
        D1 --> Rep["Repeat: each level builds<br/>on previous distances"]
        Rep --> Final["Level 9 distances"]
    end

    style D0 fill:#7ab648,color:#fff
    style D1 fill:#e8a838,color:#fff
    style Final fill:#4a90d9,color:#fff
```

Each room has 4 doorways (at the midpoint of each side). At each level, only the 4x4 doorway-to-doorway distance summary is needed — the internal structure is abstracted away, keeping computation tractable.

### Greedy Optimization

Day 2 Problem 2 uses greedy selection to maximize total distance on a cyclic color wheel. At each step, the instruction that maximizes the forward distance from the current position is chosen:

```mermaid
flowchart LR
    subgraph "Color Wheel (mod 6)"
        R["r=0"] --> O["o=1"] --> Y["y=2"] --> G["g=3"] --> B["b=4"] --> V["v=5"] --> R
    end

    subgraph "Greedy Choice"
        Cur["Current: r (0)"] --> Pick["Pick color maximizing<br/>(target - current) mod 6"]
        Pick --> Best["Best: v → distance 5"]
    end

    style Best fill:#7ab648,color:#fff
    style Cur fill:#4a90d9,color:#fff
```

### 2D Vector Rotation

Day 3 Problem 2 detects rotated (tilted) squares by applying 90-degree vector rotation. Given two trees forming one side of a potential square, the other two corners are found by rotating the side vector:

```
Given side vector (dr, dc):
  Clockwise 90°:  (dc, -dr)
  Counter-CW 90°: (-dc, dr)
```

```mermaid
graph TD
    A["Corner A<br/>(r, c)"] --> B["Corner B<br/>(r+dr, c+dc)"]
    A --> D["Corner D<br/>(r+dc, c-dr)<br/>CW rotation"]
    B --> C["Corner C<br/>(r+dr+dc, c+dc-dr)"]
    D --> C

    style A fill:#4a90d9,color:#fff
    style B fill:#4a90d9,color:#fff
    style C fill:#e8a838,color:#fff
    style D fill:#e8a838,color:#fff
```

### Reverse Index Tracing

Day 8 Problem 2 resolves a character at position ~10^14 in a virtual string without building it. Each extension step reverses and appends a block, so any position can be traced backward through the reversal chain to the original seed:

```mermaid
flowchart TD
    Q["Query position: 10^14"] --> Find["Find which step's block<br/>contains this position<br/>(solve quadratic)"]
    Find --> Map["Map to source position<br/>(reverse index within block)"]
    Map --> Check{"In original<br/>seed?"}
    Check -->|No| Find
    Check -->|Yes| Answer["Return seed character"]

    style Q fill:#4a90d9,color:#fff
    style Answer fill:#7ab648,color:#fff
```

Each iteration maps to a much smaller position, converging in very few steps — turning an O(10^14) space problem into an O(log n) time solution.

## Getting Started

1. Set up the virtual environment:
   ```
   python -m venv .venv
   .venv\Scripts\activate
   pip install jupyter
   ```

2. Launch Jupyter:
   ```
   jupyter notebook
   ```

3. Open any `Day N Problem M.ipynb` notebook and run all cells. Each notebook reads its input from `data/dayN.txt`.
