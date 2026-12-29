# Greedy Technique and the Fractional Knapsack Problem

## 1. Greedy Technique

### Definition
A **greedy algorithm** builds a solution step by step. At each step it picks the option that looks best at that moment (the *locally optimal* choice) and never changes that decision later. For some problems this leads to the *globally optimal* solution.

### When does it work?
A greedy method gives an optimal answer when the problem has both of these:

1. **Greedy choice property:** an optimal solution can be reached by making the locally best choice.
2. **Optimal substructure:** an optimal solution contains optimal solutions to its subproblems.

### Components

| Component | Role |
|---|---|
| Candidate set | Items we can choose from |
| Selection function | Picks the best remaining candidate |
| Feasibility function | Checks if the candidate can be added |
| Objective function | Value to maximize or minimize |
| Solution function | Checks if the solution is complete |

### General greedy algorithm

```text
GREEDY(C)                         // C = candidate set
    S ← empty set                 // S = solution
    while C is not empty and S is not complete
        x ← SELECT(C)             // best candidate
        C ← C − {x}
        if FEASIBLE(S ∪ {x})
            S ← S ∪ {x}
    return S
```

### Advantages
- Simple to design and code.
- Usually fast and memory efficient.

### Disadvantages
- Does not always give the optimal solution.
- Correctness must be proved for each problem.
- Past choices cannot be undone.

### Applications
- Fractional Knapsack
- Activity Selection
- Job Sequencing with Deadlines
- Huffman Coding
- Minimum Spanning Tree (Prim's and Kruskal's)
- Shortest path (Dijkstra's, for non-negative edge weights)

---

## 2. Fractional Knapsack Problem

### Problem statement
Given `n` items, where item `i` has profit `p[i] > 0` and weight `w[i] > 0`, and a knapsack of capacity `M`, choose a fraction `x[i]` of each item to:

- **Maximize:** Σ p[i] · x[i]
- **Subject to:** Σ w[i] · x[i] ≤ M
- **Where:** 0 ≤ x[i] ≤ 1

### Greedy strategy

| Strategy | Always optimal? |
|---|---|
| Highest profit first | No |
| Lowest weight first | No |
| **Highest profit/weight ratio first** | **Yes** |

### Algorithm
1. Compute `p[i] / w[i]` for every item.
2. Sort items by this ratio in decreasing order.
3. Take each item fully while it fits.
4. When an item does not fit, take only the fraction that fills the knapsack.
5. Stop when the knapsack is full or no items remain.

### Pseudocode

```text
FRACTIONAL-KNAPSACK(p[1..n], w[1..n], M)
    for i ← 1 to n
        ratio[i] ← p[i] / w[i]
        x[i] ← 0

    sort items so that ratio[1] ≥ ratio[2] ≥ ... ≥ ratio[n]

    remaining ← M
    total ← 0

    for i ← 1 to n
        if w[i] ≤ remaining
            x[i] ← 1
            remaining ← remaining − w[i]
            total ← total + p[i]
        else
            x[i] ← remaining / w[i]
            total ← total + p[i] * x[i]
            break

    return x, total
```

The indices in `x` follow the sorted order. Map them back to the original item numbers when reporting the answer.

### Complexity

| Step | Time |
|---|---|
| Computing ratios | O(n) |
| Sorting | O(n log n) |
| Filling the knapsack | O(n) |
| **Total** | **O(n log n)** |

Auxiliary space is O(n).

### Why the ratio rule is optimal
Suppose a solution uses some weight of a lower-ratio item while part of a higher-ratio item is still left. Swapping an equal weight of the low-ratio item for the high-ratio item keeps the total weight the same and does not reduce the profit. Repeating this swap turns any optimal solution into the greedy one.

---

## 3. Solved Examples

### Example 1
`n = 3`, `M = 50`

| Item | Profit | Weight | Ratio |
|---|---|---|---|
| 1 | 60 | 10 | 6 |
| 2 | 100 | 20 | 5 |
| 3 | 120 | 30 | 4 |

**Order by ratio:** 1, 2, 3

| Step | Item | Fraction taken | Weight used | Profit added | Capacity left |
|---|---|---|---|---|---|
| 1 | 1 | 1 | 10 | 60 | 40 |
| 2 | 2 | 1 | 20 | 100 | 20 |
| 3 | 3 | 2/3 | 20 | 80 | 0 |

**Solution vector:** (1, 1, 2/3)

**Maximum profit = 240**

### Example 2
`n = 7`, `M = 15`

| Item | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
|---|---|---|---|---|---|---|---|
| Profit | 10 | 5 | 15 | 7 | 6 | 18 | 3 |
| Weight | 2 | 3 | 5 | 7 | 1 | 4 | 1 |
| Ratio | 5 | 1.67 | 3 | 1 | 6 | 4.5 | 3 |

**Order by ratio:** 5, 1, 6, 3, 7, 2, 4

| Step | Item | Fraction taken | Weight used | Profit added | Capacity left |
|---|---|---|---|---|---|
| 1 | 5 | 1 | 1 | 6 | 14 |
| 2 | 1 | 1 | 2 | 10 | 12 |
| 3 | 6 | 1 | 4 | 18 | 8 |
| 4 | 3 | 1 | 5 | 15 | 3 |
| 5 | 7 | 1 | 1 | 3 | 2 |
| 6 | 2 | 2/3 | 2 | 3.33 | 0 |

Item 4 is not taken.

**Solution vector (items 1 to 7):** (1, 2/3, 1, 0, 1, 1, 1)

**Maximum profit = 55.33**

---

## 4. Fractional vs 0/1 Knapsack

| Feature | Fractional | 0/1 |
|---|---|---|
| Items can be split | Yes | No |
| Method | Greedy | Dynamic programming or branch and bound |
| Greedy by ratio is optimal | Yes | Not always |
| Typical time | O(n log n) | O(nM) with DP (integer weights) |

In Example 1, under 0/1 rules the ratio-based greedy takes items 1 and 2 for a profit of **160**. The optimal choice is items 2 and 3 for a profit of **220**.

---

## 5. Key Points for Exams
- Greedy means making the best choice now, with no backtracking.
- Fractional knapsack sorts by profit/weight ratio.
- At most one item is taken partially.
- Time complexity is O(n log n).

---

## 6. Spanning Tree and Minimum Cost Spanning Tree

- **Spanning tree:** a subgraph of a connected, undirected graph that contains all `V` vertices, has `V − 1` edges and has no cycle.
- **Cost of a spanning tree:** the sum of the weights of its edges.
- **Minimum cost spanning tree (MST):** the spanning tree with the smallest total cost. It is unique if all edge weights are different.

### Graph G1 (used by Prim's and Kruskal's, Example 1)

![graph1](graph1.png)

### Graph G2 (used by Prim's and Kruskal's, Example 2)

![graph2](graph2.png)

---

## 7. Prim's Algorithm

**Idea:** start from one vertex and keep adding the cheapest edge that connects the tree to a new vertex.

```text
PRIM(G, w, s)
    for each vertex v
        key[v] ← ∞, parent[v] ← NIL
    key[s] ← 0
    Q ← all vertices            // min-priority queue on key
    while Q is not empty
        u ← EXTRACT-MIN(Q)
        for each neighbour v of u
            if v in Q and w(u,v) < key[v]
                parent[v] ← u
                key[v] ← w(u,v)
```

### Example 1: G1, start at A

| Step | Visited | Candidate edges | Chosen | Cost so far |
|---|---|---|---|---|
| 1 | A | AB=2, AC=3 | AB (2) | 2 |
| 2 | A,B | AC=3, BC=1, BD=4 | BC (1) | 3 |
| 3 | A,B,C | BD=4, CD=5, CE=6 | BD (4) | 7 |
| 4 | A,B,C,D | CE=6, DE=7 | CE (6) | 13 |

**MST:** AB, BC, BD, CE. **Total cost = 13**

### Example 2: G2, start at 1

| Step | Visited | Candidate edges | Chosen | Cost so far |
|---|---|---|---|---|
| 1 | 1 | 1-2=6, 1-3=1, 1-4=5 | 1-3 (1) | 1 |
| 2 | 1,3 | 1-2=6, 1-4=5, 3-2=5, 3-4=5, 3-5=6, 3-6=4 | 3-6 (4) | 5 |
| 3 | 1,3,6 | 1-2=6, 1-4=5, 3-2=5, 3-4=5, 3-5=6, 6-4=2, 6-5=6 | 6-4 (2) | 7 |
| 4 | 1,3,4,6 | 1-2=6, 3-2=5, 3-5=6, 6-5=6 | 3-2 (5) | 12 |
| 5 | 1,2,3,4,6 | 2-5=3, 3-5=6, 6-5=6 | 2-5 (3) | 15 |

**MST:** 1-3, 3-6, 6-4, 3-2, 2-5. **Total cost = 15**

---

## 8. Kruskal's Algorithm

**Idea:** sort all edges by weight and add them one by one, skipping any edge that forms a cycle.

```text
KRUSKAL(G, w)
    T ← empty set
    for each vertex v
        MAKE-SET(v)
    sort edges by weight (ascending)
    for each edge (u,v) in sorted order
        if FIND(u) ≠ FIND(v)
            T ← T ∪ {(u,v)}
            UNION(u,v)
        if |T| = V − 1
            break
    return T
```

### Example 1: G1

| Edge | Weight | Action | Components | Cost |
|---|---|---|---|---|
| BC | 1 | Accept | {B,C} {A} {D} {E} | 1 |
| AB | 2 | Accept | {A,B,C} {D} {E} | 3 |
| AC | 3 | Reject (cycle) | no change | 3 |
| BD | 4 | Accept | {A,B,C,D} {E} | 7 |
| CD | 5 | Reject (cycle) | no change | 7 |
| CE | 6 | Accept | {A,B,C,D,E} | 13 |

**Total cost = 13**

### Example 2: G2

| Edge | Weight | Action | Components | Cost |
|---|---|---|---|---|
| 1-3 | 1 | Accept | {1,3} {2} {4} {5} {6} | 1 |
| 4-6 | 2 | Accept | {1,3} {4,6} {2} {5} | 3 |
| 2-5 | 3 | Accept | {1,3} {4,6} {2,5} | 6 |
| 3-6 | 4 | Accept | {1,3,4,6} {2,5} | 10 |
| 1-4 | 5 | Reject (cycle) | no change | 10 |
| 2-3 | 5 | Accept | {1,2,3,4,5,6} | 15 |

**Total cost = 15**

---

## 9. Dijkstra's Algorithm

**Idea:** find the shortest path from one source to all vertices. Edge weights must be non-negative. It gives a shortest path tree, which is **not** necessarily an MST.

```text
DIJKSTRA(G, w, s)
    for each vertex v
        dist[v] ← ∞, parent[v] ← NIL
    dist[s] ← 0
    Q ← all vertices            // min-priority queue on dist
    while Q is not empty
        u ← EXTRACT-MIN(Q)
        for each neighbour v of u
            if dist[u] + w(u,v) < dist[v]      // relaxation
                dist[v] ← dist[u] + w(u,v)
                parent[v] ← u
```

### Example 1: directed graph, source A

![dijkstra1](dijkstra1.png)

| Step | Picked | A | B | C | D | E |
|---|---|---|---|---|---|---|
| Init | - | 0 | ∞ | ∞ | ∞ | ∞ |
| 1 | A | 0 | 4 | 1 | ∞ | ∞ |
| 2 | C | 0 | 3 | 1 | 6 | ∞ |
| 3 | B | 0 | 3 | 1 | 4 | ∞ |
| 4 | D | 0 | 3 | 1 | 4 | 7 |
| 5 | E | 0 | 3 | 1 | 4 | 7 |

**Paths:** A→C (1), A→C→B (3), A→C→B→D (4), A→C→B→D→E (7)

### Example 2: undirected graph, source 0

![dijkstra2](dijkstra2.png)

| Step | Picked | 0 | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|---|---|
| Init | - | 0 | ∞ | ∞ | ∞ | ∞ | ∞ |
| 1 | 0 | 0 | 7 | 9 | ∞ | ∞ | 14 |
| 2 | 1 | 0 | 7 | 9 | 22 | ∞ | 14 |
| 3 | 2 | 0 | 7 | 9 | 20 | ∞ | 11 |
| 4 | 5 | 0 | 7 | 9 | 20 | 20 | 11 |
| 5 | 3 | 0 | 7 | 9 | 20 | 20 | 11 |
| 6 | 4 | 0 | 7 | 9 | 20 | 20 | 11 |

**Paths:** 0→1 (7), 0→2 (9), 0→2→3 (20), 0→2→5→4 (20), 0→2→5 (11)

---

## 10. Time Complexity

| Algorithm | Array / matrix | Binary heap + adjacency list | Fibonacci heap |
|---|---|---|---|
| Prim's | O(V²) | O(E log V) | O(E + V log V) |
| Dijkstra's | O(V²) | O((V + E) log V) | O(E + V log V) |

**Kruskal's:** O(E log E) = O(E log V), mainly due to sorting edges.

---

## 11. Prim's vs Kruskal's

| Point | Prim's | Kruskal's |
|---|---|---|
| Approach | Grows one tree vertex by vertex | Picks edges and merges a forest |
| Start vertex | Needed | Not needed |
| Partial result | Always connected | May be disconnected |
| Data structure | Priority queue | Sorting + Disjoint Set (Union-Find) |
| Cycle check | Visited set | FIND / UNION |
| Better for | Dense graphs | Sparse graphs |
| Disconnected graph | Spans only the start vertex's component | Gives a minimum spanning forest |
| MST cost | Minimum | Same minimum |
