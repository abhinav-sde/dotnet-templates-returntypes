# Returning Pairs and Vectors of Pairs

Pairs are useful for grouping two related values together without creating a custom struct.

## 1. Returning a Pair (`pair<T1, T2>`)
Used when a function needs to return exactly two results.

### `pair<int, int>`
```cpp
pair<int, int> getMinMax(vector<int>& arr) {
    int mn = *min_element(arr.begin(), arr.end());
    int mx = *max_element(arr.begin(), arr.end());
    return {mn, mx};
}
```
- **Common Usage:** Min/Max, row/column indices.

### `pair<int, string>`
Used when returning a value along with a descriptive label or ID.
```cpp
pair<int, string> getUserInfo() {
    return {101, "Abhinav"};
}
```
- **Return Type:** `pair<int, string>`

## 2. Returning a Vector of Pairs (`vector<pair<T1, T2>>`)
Extremely common in Graph Theory for representing edges with weights.

```cpp
vector<pair<int, int>> getEdges() {
    return {{1, 2}, {2, 3}, {3, 4}};
}
```
- **Return Type:** `vector<pair<int, int>>`
- **Common Usage:** Adjacency Lists, interval problems, coordinate lists.
