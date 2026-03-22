# Sliding Window and Prefix Sum Templates

Essential patterns for optimizing range queries and subarray computations.

## 1. Sliding Window Template
Ideal for subarray problems where you maintain a "window" of the last $k$ elements or elements satisfying a condition.

```cpp
int slidingWindow(vector<int>& arr, int k) {
    int sum = 0, maxSum = 0;

    for(int i = 0; i < arr.size(); i++) {
        sum += arr[i]; // Add current element to window

        if(i >= k) // If window exceeds size k, remove the element that is sliding out
            sum -= arr[i - k];

        maxSum = max(maxSum, sum);
    }
    return maxSum;
}
```

---

## 2. Prefix Sum Template
Useful for answering multiple range sum queries in $O(1)$ time after an $O(n)$ precomputation.

```cpp
vector<int> prefixSum(vector<int>& arr) {
    int n = arr.size();
    if (n == 0) return {};
    
    vector<int> prefix(n);
    prefix[0] = arr[0];

    for(int i = 1; i < n; i++)
        prefix[i] = prefix[i-1] + arr[i];

    return prefix;
}
```
**Return Type:** `vector<int>`
