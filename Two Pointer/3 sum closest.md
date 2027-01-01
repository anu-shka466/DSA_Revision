
# 3Sum Closest – Sorting + Two Pointers

**LeetCode 16**

## 1. Problem

Given an integer array `nums` and an integer `target`, find three integers at distinct indices such that their sum is closest to the target.

Return the sum of these three integers.

Each input has exactly one solution.

## 2. Pattern

- Sorting
- Two Pointers
- Closest Sum

## 3. Approach

We use the same approach as 3Sum, but instead of finding a sum equal to zero, we find the sum closest to the given target.

### Steps

1. Sort the array.
2. Initialize `ans` with the sum of the first three elements.
3. Fix one element using a `for` loop.
4. Initialize two pointers:
   - `left = i + 1`
   - `right = n - 1`
5. Calculate the sum of the three elements.
6. Update the answer if the current sum is closer to the target.
7. Move pointers:
   - If `sum < target`, move `left++`.
   - If `sum > target`, move `right--`.
   - If `sum == target`, return immediately.

## 4. Java Code

```java
class Solution {
    public int threeSumClosest(int[] nums, int target) {

        Arrays.sort(nums);

        int n = nums.length;

        // Initialize with a valid three-element sum
        int ans = nums[0] + nums[1] + nums[2];

        for (int i = 0; i < n - 2; i++) {

            int left = i + 1;
            int right = n - 1;

            while (left < right) {

                int sum = nums[i] + nums[left] + nums[right];

                // Update closest answer
                if (Math.abs((long) sum - target) <
                    Math.abs((long) ans - target)) {

                    ans = sum;
                }

                if (sum == target) {
                    return sum;
                }
                else if (sum < target) {
                    left++;
                }
                else {
                    right--;
                }
            }
        }

        return ans;
    }
}
```

## 5. Why Do We Initialize ans With the First Three Elements?

Instead of:

```java
int ans = Integer.MAX_VALUE;
```

We use:

```java
int ans = nums[0] + nums[1] + nums[2];
```

**Reason:**

- It gives us a valid three-element sum.
- We can directly compare future sums with it.
- It avoids overflow problems caused by subtracting the target from `Integer.MAX_VALUE`.

We use `long` in the difference calculation to prevent overflow:

```java
Math.abs((long) sum - target)
```

## 6. Dry Run

Input:

```text
nums = [-1, 2, 1, -4]
target = 1
```

After sorting:

```text
[-4, -1, 1, 2]
```

Initial answer:

```text
ans = -4 + (-1) + 1
ans = -4
```

### Iteration 1: i = 0

```text
nums[i] = -4

left = 1  → -1
right = 3 →  2
```

| Left | Right | Sum | Difference from target | Best answer |
|---:|---:|---:|---:|---:|
| -1 | 2 | -3 | 4 | -3 |
| 1 | 2 | -1 | 2 | -1 |

### Iteration 2: i = 1

```text
nums[i] = -1

left = 2 → 1
right = 3 → 2
```

| Left | Right | Sum | Difference from target | Best answer |
|---:|---:|---:|---:|---:|
| 1 | 2 | 2 | 1 | 2 |

Final answer:

```text
2
```

Because:

```text
|-1 - 1| = 2
| 2 - 1| = 1
```

Therefore, `2` is closer to the target `1`.

## 7. Why Do We Move the Pointers?

Since the array is sorted:

| Condition | Action | Reason |
|---|---|---|
| `sum == target` | Return sum | Exact answer found |
| `sum < target` | `left++` | Need a bigger sum |
| `sum > target` | `right--` | Need a smaller sum |

## 8. Complexity Analysis

Let `n` be the length of the array.

| Operation | Complexity |
|---|---|
| Sorting | O(n log n) |
| Outer loop | O(n) |
| Two-pointer traversal per iteration | O(n) |
| Overall | O(n²) |

**Time Complexity:** O(n²)

**Auxiliary Space:** O(1), excluding sorting implementation details.

## 9. Difference Between 3Sum and 3Sum Closest

| 3Sum | 3Sum Closest |
|---|---|
| Find triplets whose sum equals zero | Find a sum closest to target |
| Store all unique triplets | Return one closest sum |
| Duplicate skipping is required | Duplicate skipping is not required |
| Returns a list of triplets | Returns an integer |

## 10. Important Interview Takeaways

1. Sort the array before applying two pointers.
2. Fix one element and use two pointers for the remaining two.
3. Initialize the answer with a valid three-element sum.
4. Update the answer whenever a closer sum is found.
5. If sum is smaller than target, move left forward.
6. If sum is greater than target, move right backward.
7. If the exact target is found, return immediately.
8. Use `long` for difference calculations to prevent integer overflow.

## 11. Remember

**3Sum Closest = Sorting + Fix One Element + Two Pointers + Update Closest Sum**

Time Complexity: **O(n²)**

Auxiliary Space: **O(1)**, excluding sorting implementation details.
