
# 3Sum – Sorting + Two Pointers

**LeetCode 15**

## 1. Problem

Given an integer array `nums`, return all unique triplets `[nums[i], nums[j], nums[k]]` such that:

- `i != j`, `i != k`, and `j != k`.
- `nums[i] + nums[j] + nums[k] == 0`.

The answer must not contain duplicate triplets.

## 2. Pattern

- Sorting
- Two Pointers
- Duplicate Handling

## 3. Approach

Instead of checking all possible triplets using three loops (O(n³)), we can optimize the solution using sorting and two pointers.

### Steps

1. Sort the array.
2. Fix one element using a `for` loop.
3. Calculate the target:

   `target = -nums[i]`

4. Initialize two pointers:
   - `left = i + 1`
   - `right = n - 1`

5. Calculate:

   `sum = nums[left] + nums[right]`

6. Compare the sum with the target:
   - If `sum == target`: Store the triplet and move both pointers.
   - If `sum < target`: Move `left` forward.
   - If `sum > target`: Move `right` backward.

7. Skip duplicate values to avoid repeated triplets.

## 4. Java Code

```java
class Solution {
    public List<List<Integer>> threeSum(int[] nums) {

        Arrays.sort(nums);

        List<List<Integer>> ans = new ArrayList<>();
        int n = nums.length;

        for (int i = 0; i < n - 2; i++) {

            // Skip duplicate first elements
            if (i > 0 && nums[i] == nums[i - 1]) {
                continue;
            }

            int target = -nums[i];

            int left = i + 1;
            int right = n - 1;

            while (left < right) {

                int sum = nums[left] + nums[right];

                if (sum == target) {

                    List<Integer> li = new ArrayList<>();

                    li.add(nums[i]);
                    li.add(nums[left]);
                    li.add(nums[right]);

                    ans.add(li);

                    left++;
                    right--;

                    // Skip duplicate left elements
                    while (left < right &&
                           nums[left] == nums[left - 1]) {
                        left++;
                    }

                    // Skip duplicate right elements
                    while (left < right &&
                           nums[right] == nums[right + 1]) {
                        right--;
                    }

                } else if (sum < target) {
                    left++;
                } else {
                    right--;
                }
            }
        }

        return ans;
    }
}
```

## 5. Why Do We Use target = -nums[i]?

Original condition:

`nums[i] + nums[left] + nums[right] == 0`

Rearranging:

`nums[left] + nums[right] == -nums[i]`

Therefore, we calculate:

```java
int target = -nums[i];
```

Now the problem becomes a Two Sum problem for every fixed element.

## 6. Dry Run

Input:

```text
nums = [-1, 0, 1, 2, -1, -4]
```

After sorting:

```text
[-4, -1, -1, 0, 1, 2]
```

### Iteration 1: i = 0

```text
nums[i] = -4
target = 4

left = 1  → -1
right = 5 →  2
```

| Left value | Right value | Sum | Target | Action |
|---:|---:|---:|---:|---|
| -1 | 2 | 1 | 4 | Move left |
| -1 | 2 | 1 | 4 | Move left |
| 0 | 2 | 2 | 4 | Move left |
| 1 | 2 | 3 | 4 | Move left |

No triplet found.

### Iteration 2: i = 1

```text
nums[i] = -1
target = 1

left = 2  → -1
right = 5 →  2
```

| Left value | Right value | Sum | Target | Action |
|---:|---:|---:|---:|---|
| -1 | 2 | 1 | 1 | Found! |
| 0 | 1 | 1 | 1 | Found! |

First triplet:

```text
[-1, -1, 2]
```

Second triplet:

```text
[-1, 0, 1]
```

### Iteration 3: i = 2

```java
if (i > 0 && nums[i] == nums[i - 1])
    continue;
```

Here:

```text
nums[2] = -1
nums[1] = -1
```

Both are equal, so we skip this iteration to avoid duplicate triplets.

### Output

```text
[
    [-1, -1, 2],
    [-1, 0, 1]
]
```

## 7. Why Do We Skip Duplicates?

There are three possible duplicate positions.

### A. Skip duplicate i

```java
if (i > 0 && nums[i] == nums[i - 1]) {
    continue;
}
```

If the current fixed element is equal to the previous fixed element, we skip it.

This prevents generating the same triplets again.

### B. Skip duplicate left

```java
while (left < right &&
       nums[left] == nums[left - 1]) {
    left++;
}
```

After finding a valid triplet, we move `left` forward.

If the new left value is the same as the previous one, skip it.

### C. Skip duplicate right

```java
while (left < right &&
       nums[right] == nums[right + 1]) {
    right--;
}
```

After finding a valid triplet, we move `right` backward.

If the new right value is the same as the previous one, skip it.

**Important:** Use `left < right` in both duplicate-skipping loops so that the pointers do not cross.

## 8. Why Do We Move the Pointers?

Because the array is sorted.

| Condition | Action | Reason |
|---|---|---|
| `sum == target` | Move both | Triplet found; search for another |
| `sum < target` | `left++` | Need a bigger sum |
| `sum > target` | `right--` | Need a smaller sum |

## 9. Complexity Analysis

Let `n` be the length of the array.

| Operation | Complexity |
|---|---|
| Sorting | O(n log n) |
| Outer loop | O(n) |
| Two-pointer traversal per iteration | O(n) |
| Overall | O(n²) |

**Time Complexity:** O(n²)

**Auxiliary Space:** O(1), excluding sorting implementation details and output storage.

**Output Space:** O(number of unique triplets).

## 10. Brute Force vs Optimized

| Approach | Time Complexity |
|---|---|
| Three nested loops | O(n³) |
| Sorting + Two Pointers | O(n²) |

Sorting allows us to use two pointers and eliminate one nested loop.

## 11. Important Interview Takeaways

1. Sort the array before applying two pointers.
2. Fix one element and convert the remaining problem into Two Sum.
3. Calculate `target = -nums[i]`.
4. If sum is smaller than target, move left forward.
5. If sum is greater than target, move right backward.
6. Skip duplicates at all three positions.
7. Use `left < right` to ensure two different indices.
8. Use `long` for target and sum if handling the full integer range to prevent overflow.

## 12. Remember

**3Sum = Sorting + Fix One Element + Two Pointers**

The brute-force approach takes O(n³), while sorting and two pointers reduce it to O(n²).
