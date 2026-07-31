

# LightOJ Competitive Programming Solutions

## Description
This repository contains efficient C++ solutions for a curated selection of problems from the [LightOJ](http://www.lightoj.com/) competitive programming platform. The implementations focus on algorithmic optimization, covering dynamic programming, bitmask techniques, combinatorics, data structures, and mathematical problem-solving. Each solution is written with performance in mind and includes custom fast I/O routines.

## Algorithmic Techniques
The solutions in this repository demonstrate a wide range of competitive programming concepts:
- **Dynamic Programming:** 1D, 2D, Digit DP, and Bitmask DP
- **Data Structures:** Segment Trees, Binary Indexed Trees (Fenwick Trees), Coordinate Compression
- **Combinatorics & Math:** Pascal's Triangle, Derangements, Expected Value, GCD, Modular Arithmetic
- **Geometry & Grids:** Line intersection checks, Manhattan/Chebyshev distance, Parallelogram midpoint properties
- **Optimization:** Precomputation, Memoization, Fast I/O (`getchar`), `#ifdef LOCAL` debugging macros

## Compilation & Usage
No external dependencies or package managers are required. The code compiles with any standard C++11 (or newer) compiler.

**Compile:**
```bash
g++ -std=c++11 -O2 -o problem_id problem_id.cpp
```

**Run:**
```bash
./problem_id < input.txt > output.txt
```

### Local Testing Setup
Many files include a `#ifdef LOCAL` block to assist with development:
1. Place your test input file at `D:/a.txt` (or modify the path in the `open` macro).
2. Compile with the `LOCAL` macro defined:
   ```bash
   g++ -DLOCAL -O2 -o problem_id problem_id.cpp
   ```
3. Run the executable. The program will automatically read from the local input file and optionally print execution time to `stderr`.

## Solved Problems
| ID | Title | Primary Technique |
|:---:|:---|:---|
| 1005 | Rooks | Combinatorics, Pascal's Triangle, DP |
| 1018 | Brush IV | Bitmask DP, Geometry |
| 1021 | Painful Bases | Bitmask DP, Modulo Arithmetic |
| 1027 | A Dangerous Maze | Math, GCD, Expected Value |
| 1032 | Fast Bit Calculation | Digit DP |
| 1037 | Agent 47 | Bitmask DP, Optimization |
| 1038 | Race to 1 Again | Expected Value, Precomputation |
| 1044 | Palindrome Partitioning | String DP, Interval DP |
| 1050 | Marbles | Probability DP |
| 1057 | Collecting Gold | TSP, Bitmask DP, Grid Paths |
| 1058 | Parallelogram Counting | Geometry, Coordinate Hashing |
| 1060 | nth Permutation | Combinatorics, Rank Permutations |
| 1061 | N Queen Again | Bitmask DP, Precomputed States |
| 1068 | Investigation | Digit DP |
| 1071 | Baker Vai | 2D DP, Pathfinding |
| 1077 | How Many Points | Math, GCD |
| 1080 | Binary Simulation | Fenwick Tree (BIT), Range Updates |
| 1081 | Square Queries | Segment Tree, 2D Range Max |
| 1087 | Diablo | Segment Tree, Order Statistic |
| 1089 | Points in Segments II | Coordinate Compression, Difference Array |
| 1095 | Arrange the Numbers | Combinatorics, Derangements |

*Note: Some directories contain multiple implementations (e.g., `1005` features both `O(n²)` and `O(n³)` approaches) and `Method.yml` files outlining the algorithmic strategy.*

## Author & License
Code authored by **A Asif Khan Chowdhury**. This repository is intended for educational and competitive programming practice purposes. Solutions adhere to LightOJ's problem constraints and time/memory limits. Feel free to fork, study, or adapt the code for learning purposes.
