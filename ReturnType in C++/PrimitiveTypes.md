# Basic Primitive Return Types

Primitive types are the building blocks of C++ programming. They are simple, lightweight, and used for returning single values.

## 1. Return Integer (`int`)
Used when a function performs a numerical calculation within the range of $\approx \pm 2 \times 10^9$.

```cpp
int sum(int a, int b) {
    return a + b;
}
```
- **Return Type:** `int`
- **Common Usage:** Calculating counts, sums, indices, or values in problems.

## 2. Return Large Integer (`long long`)
Used when the result exceeds the `int` limit (up to $\approx \pm 9 \times 10^{18}$). Very common in DP and Combinatorics.

```cpp
long long getFactorial(int n) {
    long long res = 1;
    for(int i = 2; i <= n; i++) res *= i;
    return res;
}
```
- **Return Type:** `long long`
- **Common Usage:** Large sums, products, or counting problems in competitive programming.

## 3. Return Boolean (`bool`)
Used for predicate functions that check a condition.

```cpp
bool isEven(int n) {
    return n % 2 == 0;
}
```
- **Return Type:** `bool`
- **Common Usage:** Checking primality, connectivity in graphs, or meeting a condition for binary search.

## 4. Return Character (`char`)
Used when a function needs to return a single character.

```cpp
char getFirstChar(string s) {
    return s[0];
}
```
- **Return Type:** `char`
- **Common Usage:** Parsing strings or identifying types of elements.

## 5. Return Floating Point (`double`)
Used for fractional results or precision math.

```cpp
double getAverage(vector<int>& arr) {
    double sum = 0;
    for(int x : arr) sum += x;
    return sum / arr.size();
}
```
- **Return Type:** `double`
- **Common Usage:** Probability, geometry, and average calculations.
