# Returning Vectors in C++

Vectors are the most commonly used dynamic array structures in C++ DSA problems. They allow returning multiple elements efficiently.

## 1. Returning 1D Vector (`vector<T>`)
Used when a function returns a list of elements.

### `vector<int>`
```cpp
vector<int> getArray() {
    vector<int> arr = {1, 2, 3};
    return arr;
}
```
- **Return Type:** `vector<int>`
- **Common Usage:** Storing elements of a subset, result of a search, or a sorted sequence.

### `vector<char>`
```cpp
vector<char> getChars() {
    vector<char> chars = {'a', 'b', 'c'};
    return chars;
}
```
- **Return Type:** `vector<char>`

### `vector<string>`
```cpp
vector<string> getWords() {
    return {"hello", "world"};
}
```
- **Return Type:** `vector<string>`

## 2. Returning 2D Vector (Matrix/Graph)
Used for grid problems, adjacency lists, or dynamic programming tables.

### `vector<vector<int>>`
```cpp
vector<vector<int>> getMatrix() {
    vector<vector<int>> matrix = {
        {1, 2, 3},
        {4, 5, 6}
    };
    return matrix;
}
```
- **Return Type:** `vector<vector<int>>`
- **Common Usage:** Matrices and Graphs.

### `vector<vector<char>>`
Used for grids representing maps, character-based mazes, or word searches.
```cpp
vector<vector<char>> getBoard() {
    return {{'X', 'O', 'X'}, {'O', 'X', 'O'}};
}
```
- **Return Type:** `vector<vector<char>>`

## 3. Returning 3D Vector
Rare but exists for complex state DP (e.g., 3 variables/states).

```cpp
vector<vector<vector<int>>> get3DDP(int n, int m, int k) {
    return vector<vector<vector<int>>>(n, vector<vector<int>>(m, vector<int>(k, -1)));
}
```
- **Return Type:** `vector<vector<vector<int>>>`
