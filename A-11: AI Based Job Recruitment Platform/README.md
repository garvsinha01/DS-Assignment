# Candidate Management & Ranking System

## Features
* Add candidates (ID `> 0`, name, score `0–100`) and save to `candidate.txt`
* Display candidates sorted by ID (`Inorder`)
* Run `Preorder`, `Inorder`, `Postorder`, and `Levelorder` traversals
* View scores in the max-heap and handle invalid IDs/scores via `try`/`catch`

## Concepts Used
* **BST:** Stores `Candidate` nodes ordered by `id`
* **Traversals:** Recursive DFS (`preorder`, `inorder`, `postorder`) and queue-based BFS (`levelorder`)
* **Max-Heap:** 1-indexed array heap (`heap[50]`) tracking scores
* **File & Exception Handling:** Appends to `candidate.txt` (`ofstream`) and catches invalid `int` inputs

## Sample Output
```text
Enter choice: 1
Enter Candidate ID: 102
Enter Name: Aarav
Enter Skill Score: 85
Candidate added successfully.

Enter choice: 4
102 Aarav 85

Enter choice: 7
Candidate ranking by skill score:
85
