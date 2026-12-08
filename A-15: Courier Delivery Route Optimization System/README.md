# Courier Network Reachability, Routing & Minimum Cost System

## Features
* Models bidirectional courier routes between 5 locations (`0`–`4`) with route costs
* Finds all reachable locations from a starting hub (`findReachable`)
* Computes shortest route costs from a source location to all other locations (`shortestRoute`)
* Calculates the minimum total cost to connect all locations (`minCostNetwork`)

## Concepts Used
* **Object-Oriented Graph (`CourierGraph`):** Encapsulates vertices and an undirected weighted adjacency list (`vector<vector<pii>>`)
* **Reachability (BFS):** Queue-based breadth-first search with a `visited` array
* **Shortest Path:** **Dijkstra's algorithm** using a min-priority queue (`priority_queue` with `greater<pii>`)
* **Minimum Spanning Tree:** **Prim's algorithm** using a min-priority queue to find the minimum-cost connecting network

## Sample Output
```text
Reachable locations from 0: 0 1 2 3 4 
Shortest distances from 0:
 -> To 0: 0
 -> To 1: 3
 -> To 2: 2
 -> To 3: 8
 -> To 4: 11
Minimum-cost network total cost: 9
