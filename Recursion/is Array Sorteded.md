
# Check if Array Is Sorted

## 1. Problem Statement

Given an array `arr[]`, check whether it is sorted in non-decreasing order.

Return `true` if the array is sorted; otherwise, return `false`.

**Non-decreasing order:** Every element must be smaller than or equal to the next element.

### Examples

**Example 1:**
```text
Input:  arr = [10, 20, 30, 40, 50]
Output: true
Explanation: Every element is smaller than or equal to the next element.
```

**Example 2:**
```text
Input:  arr = [10, 20, 15, 40, 50]
Output: false
Explanation: 20 > 15, so the array is not sorted.
```

**Example 3:**
```text
Input:  arr = [10, 10, 20, 30]
Output: true
Explanation: Equal consecutive elements are allowed.
```

---

## 2. Pattern

**Pattern:** Recursion + Array Traversal

**Approach:** Compare every element with its next element. If the current element is greater than the next element, return false. Otherwise, recursively check the remaining array.

---

## 3. My Initial Approach

### Intuition

We need to check whether the array is sorted in non-decreasing order.

Instead of using a loop, we can solve this using recursion.

1. Start from index `0`.
2. Compare `arr[l]` with `arr[l+1]`.
3. If `arr[l] > arr[l+1]`, the array is not sorted. Return `false`.
4. Otherwise, recursively check the next pair.
5. If we reach the last index without finding any violation, return `true`.

### My Code

```java
class Solution {
    public boolean isSorted(int[] arr) {
        return check(arr, 0);
    }

    public boolean check(int[] arr, int l) {

        if (l >= arr.length - 1) return true;

        if (arr[l] > arr[l + 1]) return false;

        return check(arr, l + 1);
    }
}
```

### Code Explanation

**1. Initial Function**

```java
public boolean isSorted(int[] arr) {
    return check(arr, 0);
}
```

We call the recursive function starting from index `0`.

**2. Base Case**

```java
if (l >= arr.length - 1) return true;
```

When we reach the last element, there is no next element to compare.

This means all previous comparisons were successful, so return `true`.

**3. Check the Current Pair**

```java
if (arr[l] > arr[l + 1]) return false;
```

If the current element is greater than the next element, the array violates non-decreasing order.

Therefore, return `false` immediately.

**4. Recursive Call**

```java
return check(arr, l + 1);
```

If the current pair is sorted, move to the next index and repeat the same process.

---

## 4. Dry Run – My Recursive Approach

### Example 1: Sorted Array

**Input:**

```text
arr = [10, 20, 30, 40, 50]
```

Initially:

```text
l = 0
```

| Recursive Call | Comparison | Condition | Result |
|---|---|---|---|
| check(arr, 0) | 10 > 20 | False | Next call |
| check(arr, 1) | 20 > 30 | False | Next call |
| check(arr, 2) | 30 > 40 | False | Next call |
| check(arr, 3) | 40 > 50 | False | Next call |
| check(arr, 4) | Base case | l >= n-1 | true |

**Execution Flow:**

```text
check(arr, 0)
       |
   10 > 20?
       |
      No
       |
check(arr, 1)
       |
   20 > 30?
       |
      No
       |
check(arr, 2)
       |
   30 > 40?
       |
      No
       |
check(arr, 3)
       |
   40 > 50?
       |
      No
       |
check(arr, 4)
       |
   Base Case
       |
     true
```

**Output:**

```text
true
```

### Example 2: Unsorted Array

**Input:**

```text
arr = [10, 20, 15, 40, 50]
```

| Recursive Call | Comparison | Condition | Result |
|---|---|---|---|
| check(arr, 0) | 10 > 20 | False | Next call |
| check(arr, 1) | 20 > 15 | True | Return false |

Execution stops immediately when the first violation is found.

**Output:**

```text
false
```

---

## 5. Complexity Analysis – My Approach

Let `n` be the number of elements in the array.

### Time Complexity

**Best Case: O(1)**

If the first pair is not sorted, we immediately return false.

**Worst Case: O(n)**

If the entire array is sorted, we check all consecutive pairs.

### Space Complexity: O(n)

Because recursion creates function calls on the call stack.

In the worst case, recursion depth is approximately `n`.

---

## 6. Optimized Approach – Iterative Traversal

### Intuition

We can solve the same problem using a simple loop instead of recursion.

1. Start from index `0`.
2. Compare each element with the next element.
3. If `arr[i] > arr[i+1]`, return false.
4. If all pairs satisfy the condition, return true.

### Optimized Code

```java
class Solution {
    public boolean isSorted(int[] arr) {

        for (int i = 0; i < arr.length - 1; i++) {

            if (arr[i] > arr[i + 1]) {
                return false;
            }
        }

        return true;
    }
}
```

---

## 7. Dry Run – Optimized Approach

**Input:**

```text
arr = [10, 20, 30, 40, 50]
```

| i | arr[i] | arr[i+1] | Comparison | Action |
|---|---:|---:|---|---|
| 0 | 10 | 20 | 10 > 20? No | Continue |
| 1 | 20 | 30 | 20 > 30? No | Continue |
| 2 | 30 | 40 | 30 > 40? No | Continue |
| 3 | 40 | 50 | 40 > 50? No | Continue |

Loop completes.

**Output:**

```text
true
```

---

## 8. Complexity Comparison

| Approach | Time Complexity | Space Complexity |
|---|---|---|
| Recursive | O(n) | O(n) |
| Iterative | O(n) | O(1) |

The iterative solution is more space-efficient because it does not create recursive function calls.

---

## 9. Edge Cases

| Input Array | Output | Reason |
|---|---|---|
| `[1, 2, 3, 4]` | true | Sorted array |
| `[4, 3, 2, 1]` | false | Descending order |
| `[1, 1, 2, 2]` | true | Duplicates allowed |
| `[1]` | true | Single element |
| `[]` | true | Empty array is sorted |
| `[1, 3, 2, 4]` | false | 3 > 2 |

---

## 10. Important Revision Notes

1. Non-decreasing means `arr[i] <= arr[i+1]`.
2. Equal elements are allowed.
3. We only need to compare consecutive elements.
4. If even one pair violates the condition, return false.
5. Base case is reached when we reach the last element.
6. Recursion checks one pair per function call.
7. Iterative traversal provides O(1) auxiliary space.

### Key Takeaway

To check whether an array is sorted in non-decreasing order:

```java
if (arr[i] > arr[i + 1]) {
    return false;
}
```

If no violation is found, return `true`.

**Remember:** Sorted in non-decreasing order does not mean strictly increasing.
