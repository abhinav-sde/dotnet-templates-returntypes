# Returning Nothing (Void Type)

The `void` keyword is used when a function performs an action but doesn't need to return a value to the caller.

## 1. The `void` Return Type
Commonly used for updating global variables, printing results, or in recursive functions like DFS.

```cpp
void printArray(vector<int>& arr) {
    for(int x : arr)
        cout << x << " ";
}
```
- **Return Type:** `void`
- **Common Usage in DSA:**
  - **Graph Traversal (DFS/BFS):** Exploring nodes without needing to return a value at each step.
  - **In-place Modifications:** Sorting an array in-place or reversing a linked list.
  - **Backtracking:** Standard backtracking templates often use `void` while updating a global "results" list.

### Why Use Void?
- Minimal overhead.
- Clear intent: "I am doing something, not giving you something."
