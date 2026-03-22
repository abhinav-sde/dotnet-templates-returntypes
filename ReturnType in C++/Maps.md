# Returning Maps and Unordered Maps

Maps are used when a function needs to return a frequency count or a mapping between two sets of values.

## 1. Returning `unordered_map<T1, T2>`
Commonly used for frequency counting because of $O(1)$ average time complexity for lookups.

```cpp
unordered_map<int, int> getFreq(vector<int>& arr) {
    unordered_map<int, int> mp;
    for(int x : arr)
        mp[x]++;
    return mp;
}
```
- **Return Type:** `unordered_map<int, int>`
- **Common Usage:**
  - Counting occurrences of elements in an array.
  - Storing indices for fast lookup (e.g., Two Sum problem).
  - Caching results for memoization in DP.

## 2. Returning `map<T1, T2>`
Used when the result needs to be sorted based on keys ($O(\log N)$ complexity).

```cpp
map<string, int> getSortedScores() {
    map<string, int> scores;
    scores["Alice"] = 90;
    scores["Bob"] = 85;
    return scores;
}
```
- **Return Type:** `map<string, int>`
- **Common Usage:**
  - Returning frequency distribution where keys are sorted.
  - Finding floor/ceiling values in a set of entries.
