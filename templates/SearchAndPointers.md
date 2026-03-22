# Search and Pointer Templates

Commonly used for efficient searching and linear array manipulations.

## 1. Binary Search Template
Used on sorted arrays to find an element in $O(\log n)$ time.

```cpp
int binarySearch(vector<int>& arr, int target) {
    int left = 0, right = arr.size() - 1;

    while(left <= right) {
        int mid = left + (right - left) / 2; // Prevents overflow

        if(arr[mid] == target)
            return mid; // Target found
        else if(arr[mid] < target)
            left = mid + 1;
        else
            right = mid - 1;
    }
    return -1; // Target not found
}
```

## 2. Two Pointer Template
Used for problems involving finding pairs, reversing arrays, or partition logic.

```cpp
int twoPointer(vector<int>& arr) {
    int left = 0, right = arr.size() - 1;

    while(left < right) {
        // Example logic: Checking for a specific sum
        if(arr[left] + arr[right] == 10)
            return 1;

        if(arr[left] + arr[right] < 10)
            left++;
        else
            right--;
    }
    return 0;
}
```
