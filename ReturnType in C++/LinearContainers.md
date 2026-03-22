# Linear Containers and Strings

Documentation for returning strings and other linear data structures in C++.

## 1. Returning `string`
Very common in string manipulation, parsing, and result formatting problems.

```cpp
string getResult(vector<char>& s) {
    string res = "";
    for(char c : s) res += c;
    return res;
}
```
- **Return Type:** `string`
- **Common Usage:** Palindrome checking, DNA sequence processing, or building result strings.

## 2. Returning Stacks, Queues, and Priority Queues
While rare, returning these can be useful for passing state between modular parts of an algorithm.

### `stack<int>`
```cpp
stack<int> getSystemStack() {
    stack<int> s;
    s.push(10);
    return s;
}
```

### `queue<int>`
```cpp
queue<int> getMessageQueue() {
    queue<int> q;
    q.push(1);
    return q;
}
```

### `priority_queue<int>`
```cpp
priority_queue<int> getMaxHeap() {
    priority_queue<int> pq;
    pq.push(100);
    return pq;
}
```
- **Return Type:** `stack<T>`, `queue<T>`, `priority_queue<T>`
- **Common Usage:** Passing pre-populated data structures to a processing function.
