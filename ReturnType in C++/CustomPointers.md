# Custom Structs and Pointers

In DSA, returning pointers to custom structs is essential for problems involving Linked Lists and Trees.

## 1. Custom Struct (`Node`)
Defining a standard building block for hierarchical or sequential data.

```cpp
struct Node {
    int val;
    Node* next;
    // For Trees
    // Node* left;
    // Node* right;
};
```

## 2. Returning a Pointer (`Node*`)
Used when creating new nodes or returning the head of a modified list/tree.

```cpp
Node* createNode(int x) {
    Node* newNode = new Node();
    newNode->val = x;
    newNode->next = nullptr;
    return newNode;
}

Node* reverseList(Node* head) {
    // ... logic to reverse ...
    return newHead;
}
```
- **Return Type:** `Node*`
- **Common Usage:**
  - **Linked Lists:** Returning the head after insertion, deletion, or reversal.
  - **Trees:** Returning the root or a specific node found during searching.
  - **Binary Search Trees (BST):** Building the tree and returning the root nodes.
