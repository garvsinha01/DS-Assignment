# Product Inventory & Restocking System

## Features
* Add products (ID `> 0`, name, quantity `>= 0`) and append to `inventory.txt`
* Display products sorted by ID (`Inorder`)
* Run `Preorder`, `Inorder`, `Postorder`, and `Levelorder` traversals
* View restocking quantities in the min-heap and handle invalid IDs/quantities via `try`/`catch`

## Concepts Used
* **BST:** Stores `Product` nodes ordered by `id`
* **Traversals:** Recursive DFS (`preorder`, `inorder`, `postorder`) and queue-based BFS (`levelorder`)
* **Min-Heap:** 1-indexed array heap (`heap[50]`) prioritizing smaller stock quantities
* **File & Exception Handling:** Appends to `inventory.txt` (`ofstream`) and catches invalid `int` inputs

## Sample Output
```text
Enter choice: 1
Enter Product ID: 201
Enter Product Name: Mouse
Enter Quantity: 12
Product added successfully.

Enter choice: 4
201 Mouse 12

Enter choice: 7
Urgent restocking quantities: 12
