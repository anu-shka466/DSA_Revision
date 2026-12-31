
# Squares of a Sorted Array — LeetCode 977

## Problem

Given an integer array `nums` sorted in non-decreasing order, return an array containing the squares of every number, also sorted in non-decreasing order.

### Example

**Input:**
```text
nums = [-4, -1, 0, 3, 10]
```

**Output:**
```text
[0, 1, 9, 16, 100]
```

## Approach 1: Two Pointers + Merge Two Sorted Arrays

### Idea

We divide the original array into two parts:

1. Negative numbers.
2. Non-negative numbers.

Square each number and store them in separate lists.

Since the original array is sorted:
- The squares of negative numbers will be in descending order.
- The squares of non-negative numbers will be in ascending order.

So, reverse the negative list and merge both sorted lists.

### Java Code

```java
class Solution {
    public int[] sortedSquares(int[] nums) {

        List<Integer> neg = new ArrayList<>();
        List<Integer> pos = new ArrayList<>();

        for (int i = 0; i < nums.length; i++) {
            if (nums[i] < 0) {
                neg.add(nums[i] * nums[i]);
            } else {
                pos.add(nums[i] * nums[i]);
            }
        }

        Collections.reverse(neg);

        int[] ans = new int[nums.length];

        int n = neg.size();
        int m = pos.size();

        int i = 0;
        int j = 0;
        int ind = 0;

        while (i < n && j < m) {

            if (neg.get(i) <= pos.get(j)) {
                ans[ind++] = neg.get(i++);
            } else {
                ans[ind++] = pos.get(j++);
            }
        }

        while (i < n) {
            ans[ind++] = neg.get(i++);
        }

        while (j < m) {
            ans[ind++] = pos.get(j++);
        }

        return ans;
    }
}
```

## Dry Run

**Input:**
```text
nums = [-4, -1, 0, 3, 10]
```

### Step 1: Separate and square the numbers

```text
neg = [16, 1]
pos = [0, 9, 100]
```

### Step 2: Reverse the negative list

```text
neg = [1, 16]
pos = [0, 9, 100]
```

Now both lists are sorted in ascending order.

### Step 3: Merge both lists

Initially:

```text
i = 0
j = 0
ind = 0
```

| Step | neg[i] | pos[j] | Smaller value | ans |
|---|---:|---:|---:|---|
| 1 | 1 | 0 | 0 | [0] |
| 2 | 1 | 9 | 1 | [0, 1] |
| 3 | 16 | 9 | 9 | [0, 1, 9] |
| 4 | 16 | 100 | 16 | [0, 1, 9, 16] |

Now the negative list is exhausted.

Copy the remaining elements from the positive list.

**Final Answer:**
```text
[0, 1, 9, 16, 100]
```

## Understanding the Pointers

We use three pointers:

- `i`: Points to the current element in the negative squares list.
- `j`: Points to the current element in the positive squares list.
- `ind`: Points to the position where the next smallest element should be inserted.

### Main merging condition

```java
if (neg.get(i) <= pos.get(j)) {
    ans[ind++] = neg.get(i++);
} else {
    ans[ind++] = pos.get(j++);
}
```

We compare the current elements of both lists and insert the smaller one into the answer array.

Both `ind` and the pointer of the selected list are incremented.

## Complexity Analysis

Let `n` be the length of the input array.

- Separating and squaring: `O(n)`
- Reversing the negative list: `O(n)`
- Merging both lists: `O(n)`

**Time Complexity:** `O(n)`

**Auxiliary Space Complexity:** `O(n)` for the two additional lists.

---

## Approach 2: Optimized Two Pointers (Opposite Ends)

### Observation

The original array is sorted, but after squaring, the resulting values may not be sorted.

The largest square will always come from either:

- The leftmost element (most negative number).
- The rightmost element (largest positive number).

Therefore, we compare the absolute values at both ends.

We fill the answer array from **right to left**, because we are finding the largest square first.

### Java Code

```java
class Solution {
    public int[] sortedSquares(int[] nums) {

        int n = nums.length;
        int[] ans = new int[n];

        int left = 0;
        int right = n - 1;
        int ind = n - 1;

        while (left <= right) {

            if (Math.abs(nums[left]) > Math.abs(nums[right])) {
                ans[ind--] = nums[left] * nums[left];
                left++;
            } else {
                ans[ind--] = nums[right] * nums[right];
                right--;
            }
        }

        return ans;
    }
}
```

### Dry Run

**Input:**
```text
nums = [-4, -1, 0, 3, 10]
```

Initially:

```text
left = 0
right = 4
ind = 4
ans = [0, 0, 0, 0, 0]
```

| Step | nums[left] | nums[right] | Larger absolute value | Insert |
|---|---:|---:|---:|---|
| 1 | -4 | 10 | 10 | 100 at index 4 |
| 2 | -4 | 3 | -4 | 16 at index 3 |
| 3 | -1 | 3 | 3 | 9 at index 2 |
| 4 | -1 | 0 | -1 | 1 at index 1 |
| 5 | 0 | 0 | 0 | 0 at index 0 |

**Final Answer:**
```text
[0, 1, 9, 16, 100]
```

## Complexity Analysis

- **Time Complexity:** `O(n)` — each element is processed once.
- **Auxiliary Space Complexity:** `O(1)` — only pointers and variables are used, excluding the required output array.

## Comparison of Both Approaches

| Feature | Approach 1 | Approach 2 |
|---|---|---|
| Technique | Two Pointers + Merge | Two Pointers |
| Extra Lists | Yes | No |
| Time Complexity | O(n) | O(n) |
| Auxiliary Space | O(n) | O(1) |
| Direction | Left to right | Right to left |

## Interview Takeaways

1. Squaring a sorted array does not necessarily preserve its sorted order.
2. Negative numbers create descending square values.
3. We can separate the negative and positive numbers and merge their squares.
4. A more optimized solution compares absolute values at both ends.
5. Fill the result array from right to left because the largest square is found first.
6. Recognize the pattern: **Two Pointers from Opposite Ends**.
