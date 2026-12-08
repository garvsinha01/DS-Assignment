# Singly Linked List — **Insert at Beginning** & Insert at End

## Features
* **Insert at Beginning (`insertatbegin`):** Prepends a new integer node at the front (`head`) of the list
* **Insert at End (`insertatend`):** Traverses to the tail of the list and appends a new node at the end
* **Display List (`printList`):** Prints all elements in bracketed format

## Concepts Used
* **Singly Linked List:** Nodes (`struct node`) linked sequentially via `next` pointers
* **Pointer Traversal & `malloc`:** Dynamically allocates nodes with `malloc`, updates `head` for front insertion, and walks to `next == NULL` for tail insertion

## Sample Output
```text
Linked List: 
[ 11  29  32  84  100 ]
