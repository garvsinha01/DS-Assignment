# Graph Traversal, Shortest Path & Road Network System

## Features
* Input a weighted/unweighted adjacency matrix for up to 10 locations (`1 <= n <= 10`)
* Run **DFS** and **BFS** traversals from a chosen starting location
* Compute shortest path distances from a starting location using **Dijkstra's algorithm**
* Find a **Minimum Cost Road Network** (Minimum Spanning Tree) and total cost using **Prim's algorithm**
* Basic exception handling (`try`/`catch`) for invalid location counts or starting indices

## Concepts Used
* **Graph Representation:** 2D adjacency matrix (`graph[10][10]`)
* **Graph Traversals:** Recursive **DFS** and array-queue **BFS**
* **Shortest Path:** **Dijkstra's algorithm** using distance and visited arrays
* **Minimum Spanning Tree:** **Prim's algorithm** starting from vertex `0` to build a minimum-cost connected road network
* **Exception Handling:** Uses `throw` and `catch (int x)` for out-of-range inputs

## Sample Output
```text
Enter number of locations: 3
Enter adjacency matrix:
0 4 2
4 0 1
2 1 0

1. DFS
2. BFS
3. Dijkstra
4. Prim
5. Exit
Enter choice: 3
Enter starting location: 0

Shortest distances:
0 to 0 = 0
0 to 1 = 3
0 to 2 = 2

Enter choice: 4

Minimum Cost Road Network:
2 - 1
0 - 2
Total Cost = 3
