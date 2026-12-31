
# Remove Duplicates from Sorted Array — LeetCode 26

## Problem
Given a sorted integer array `nums`, remove duplicates **in-place** so that each unique element appears only once.

Return the number of unique elements `k`.

The first `k` elements of the array should contain the unique values in their original order.

## Approach: Two Pointers

We use two pointers:

- `j` — traverses the array and checks every element.
- `i` — points to the position where the next unique element should be placed.

Since the array is sorted, duplicate elements are always adjacent.

### Java Code

```java
class Solution {
    public int removeDuplicates(int[] nums) {

        if (nums.length == 0) return 0;

        int i = 1;

        for (int j = 1; j < nums.length; j++) {

            if (nums[j] != nums[j - 1]) {
                nums[i] = nums[j];
                i++;
            }
        }

        return i;
    }
}
```

## Dry Run

**Input:**
```text
nums = [1, 1, 2, 2, 3]
```

Initially:
```text
i = 1
j = 1
```

| `j` | `nums[j]` | `nums[j-1]` | Condition | Action | `i` |
|---|---:|---:|---|---|---:|
| 1 | 1 | 1 | Equal | Skip | 1 |
| 2 | 2 | 1 | Different | `nums[1] = 2` | 2 |
| 3 | 2 | 2 | Equal | Skip | 2 |
| 4 | 3 | 2 | Different | `nums[2] = 3` | 3 |

**Final array:**
```text
[1, 2, 3, 2, 3]
```

The first `i` elements contain the unique values:

```text
[1, 2, 3]
```

**Output:** `3`

Note: Elements after the first `i` positions do not matter.

## Why do we compare `nums[j]` with `nums[j-1]`?

Because the array is sorted, duplicates are next to each other.

- If both values are equal, the current element is a duplicate.
- If they are different, we have found a new unique element.

## Why do we use `nums[i] = nums[j]`?

`j` finds the next unique element, while `i` tells us where to store it.

After storing the unique element, we increment `i` to prepare the next position.

## Complexity Analysis

- **Time Complexity:** `O(n)` — we traverse the array once.
- **Space Complexity:** `O(1)` — we modify the original array without using extra space.

## Important Edge Cases

| Input | Output |
|---|---:|
| `[]` | 0 |
| `[1]` | 1 |
| `[1,1,1]` | 1 |
| `[1,2,3]` | 3 |
| `[1,1,2,2,3]` | 3 |

## Interview Takeaways

1. This problem uses the **Two Pointers** technique.
2. Sorted order helps us identify duplicates by comparing adjacent elements.
3. We modify the array in-place.
4. `j` is the traversal pointer, and `i` is the position for the next unique element.
5. Return `i`, because it represents the number of unique elements.
