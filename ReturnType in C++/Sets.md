# Returning Sets in C++

Sets are used when you need to return a collection of unique elements, either ordered or unordered.

## 1. Returning `set<T>`
Used when you need the returned elements to be unique and sorted.

```cpp
set<int> getUniqueSorted(vector<int>& arr) {
    set<int> s(arr.begin(), arr.end());
    return s;
}
```
- **Return Type:** `set<int>`
- **Common Usage:** Returning unique elements from a list in ascending order. Lookups are $O(\log N)$.

## 2. Returning `unordered_set<T>`
Used for fast lookups when order doesn't matter.

```cpp
unordered_set<int> getUniqueElements(vector<int>& arr) {
    unordered_set<int> s(arr.begin(), arr.end());
    return s;
}
```
- **Return Type:** `unordered_set<int>`
- **Common Usage:** Checking for existence of elements efficiently. Lookups are $O(1)$ on average.
