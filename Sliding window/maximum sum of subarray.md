
# Maximum Sum Subarray of Size K

## 1. Problem

Given an integer array `nums[]` and an integer `k`, find the maximum sum of any contiguous subarray of size exactly `k`.

Example:

```text
Input:
nums = [2, 1, 5, 1, 3, 2]
k = 3

Output:
9
```

Explanation:

All subarrays of size 3:

```text
[2, 1, 5] → 8
[1, 5, 1] → 7
[5, 1, 3] → 9
[1, 3, 2] → 6
```

Maximum sum = 9.

## 2. Pattern

- Sliding Window
- Fixed Size Window

## 3. Approach

We use the Fixed Size Sliding Window technique.

Instead of calculating the sum of every subarray separately, we maintain a running sum.

### Steps

1. Initialize:
   - `l = 0` → left pointer.
   - `sum = 0` → current window sum.
   - `ans = Integer.MIN_VALUE` → maximum sum.
2. Traverse the array using `i`.
3. Add the current element to `sum`.
4. When the window size becomes exactly `k`:
   - Update the maximum sum.
   - Remove the leftmost element from the window.
   - Move `l` forward.
5. Return the maximum sum.

## 4. Java Code

```java
class Solution {
    public int maxSubarraySum(int[] nums, int k) {

        int l = 0;
        int sum = 0;
        int ans = Integer.MIN_VALUE;

        for (int i = 0; i < nums.length; i++) {

            sum += nums[i];

            if (i - l + 1 == k) {

                ans = Math.max(sum, ans);

                sum -= nums[l];
                l++;
            }
        }

        return ans;
    }
}
```

## 5. Understanding the Important Logic

### A. Adding the current element

```java
sum += nums[i];
```

We expand the window by including the current element.

### B. Checking the window size

```java
if (i - l + 1 == k)
```

Why do we use `i - l + 1`?

Because both pointers are inclusive.

For example:

```text
l = 1
i = 3

Window = [1, 5, 1]

Window size = 3 - 1 + 1 = 3
```

We only calculate the answer when the window contains exactly `k` elements.

### C. Updating the answer

```java
ans = Math.max(sum, ans);
```

Compare the current window sum with the maximum sum found so far.

### D. Removing the leftmost element

```java
sum -= nums[l];
l++;
```

After calculating the current window sum, remove its first element and move the left pointer forward.

This prepares the window for the next iteration.

## 6. Dry Run

Input:

```text
nums = [2, 1, 5, 1, 3, 2]
k = 3
```

Initial values:

```text
l = 0
sum = 0
ans = -∞
```

| i | nums[i] | Current sum | Window | Action | ans |
|---:|---:|---:|---|---|---:|
| 0 | 2 | 2 | [2] | Window incomplete | -∞ |
| 1 | 1 | 3 | [2,1] | Window incomplete | -∞ |
| 2 | 5 | 8 | [2,1,5] | Update, remove 2 | 8 |
| 3 | 1 | 7 | [1,5,1] | Update, remove 1 | 8 |
| 4 | 3 | 9 | [5,1,3] | Update, remove 5 | 9 |
| 5 | 2 | 6 | [1,3,2] | Update, remove 1 | 9 |

Final Answer:

```text
9
```

## 7. Why Is Sliding Window Better?

### Brute Force

Calculate the sum of every subarray of size `k` independently.

Time Complexity:

```text
O(n * k)
```

### Sliding Window

Calculate the first window sum, then:

- Add the new element.
- Remove the previous leftmost element.

Time Complexity:

```text
O(n)
```

We avoid recalculating the entire window sum every time.

## 8. Complexity Analysis

Let `n` be the length of the array.

| Complexity | Value |
|---|---|
| Time | O(n) |
| Auxiliary Space | O(1) |

Each element is added and removed at most once.

## 9. Important Interview Takeaways

1. Use Fixed Size Sliding Window when the problem asks for a contiguous subarray of exactly `k` elements.
2. Maintain a running sum instead of recalculating it.
3. Window size is `i - l + 1`.
4. Update the answer only when the window size is exactly `k`.
5. Initialize the answer with `Integer.MIN_VALUE` when array elements can be negative.
6. Remove the leftmost element after processing each complete window.

## 10. Remember

**Fixed Size Sliding Window = Add New Element + Remove Old Element**

Brute Force: O(n × k)

Optimized: **O(n)**
