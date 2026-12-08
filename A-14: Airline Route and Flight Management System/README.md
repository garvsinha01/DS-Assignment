# Flight Network Traversal, Routing & Cost Sorting System

## Features
* Models bidirectional flight routes between `DEL`, `BOM`, `BLR`, and `HYD` with route costs
* Runs **BFS** and **DFS** traversals starting from `DEL`
* Computes shortest path cost between a source and destination city (`DEL -> HYD`) via **Dijkstra's algorithm**
* Calculates minimum total network cost (MST) via **Prim's algorithm**
* Sorts flight route costs in ascending order using **Merge Sort**

## Concepts Used
* **Graph Representation:** Undirected weighted graph using an adjacency list (`vector<pair<int, int>> adj[4]`)
* **Graph Traversals:** Queue-based **BFS** and recursive **DFS**
* **Shortest Path:** **Dijkstra's algorithm** with a min-priority queue (`priority_queue` with `greater<>`)
* **Minimum Spanning Tree:** **Prim's algorithm** using a min-priority queue to build the minimum-cost network
* **Divide and Conquer:** **Merge Sort** recursively splitting, sorting, and merging route costs

## Sample Output
```text
BFS: DEL BOM BLR HYD 
DFS: DEL BOM BLR HYD 
Shortest Cost (DEL->HYD): 1770
Minimum Network Cost (MST): 2110
Sorted Costs (Divide & Conquer): 500 620 840 1150 1750
