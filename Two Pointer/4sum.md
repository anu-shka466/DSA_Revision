
# 4Sum — LeetCode 18

## 1. Problem

Given an integer array `nums` and an integer `target`, find all unique quadruplets:

```text
[a, b, c, d]
```

such that:

```text
nums[a] + nums[b] + nums[c] + nums[d] == target
```

All four indices must be distinct, and duplicate quadruplets must not appear in the answer.

## 2. Pattern

- Sorting
- Nested Loops
- Two Pointers
- Duplicate Skipping

## 3. Approach

We can solve this problem by extending the 3Sum approach.

Instead of fixing one element and finding two other elements, we:

1. Sort the array.
2. Fix the first element using `i`.
3. Call `threeSum()` to find three remaining elements.
4. Inside `threeSum()`:
   - Fix another element using `i`.
   - Use two pointers (`left` and `right`) to find the remaining two elements.
5. Skip duplicate elements to ensure unique quadruplets.

### Main Idea

We convert the 4Sum problem into a 3Sum problem, and then solve the remaining part using Two Pointers.

Mathematically:

```text
nums[i] + nums[j] + nums[left] + nums[right] = target
```

Rearranging:

```text
nums[j] + nums[left] + nums[right] = target - nums[i]
```

Then, after fixing `nums[j]`:

```text
nums[left] + nums[right] = target - nums[i] - nums[j]
```

This is why we calculate `new_target` and `target` in the code.

## 4. Java Code

```java
class Solution {
    public List<List<Integer>> fourSum(int[] nums, int target) {

        Arrays.sort(nums);

        List<List<Integer>> ans = new ArrayList<>();

        for (int i = 0; i < nums.length - 3; i++) {

            if (i > 0 && nums[i] == nums[i - 1])
                continue;

            long new_target = (long) target - nums[i];

            threeSum(nums, i, ans, new_target);
        }

        return ans;
    }

    public void threeSum(int[] nums, int j,
                         List<List<Integer>> ans,
                         long new_target) {

        int n = nums.length;

        for (int i = j + 1; i < n - 2; i++) {

            if (i > j + 1 && nums[i] == nums[i - 1])
                continue;

            long target = new_target - nums[i];

            int left = i + 1;
            int right = n - 1;

            while (left < right) {

                long sum = (long) nums[left] + nums[right];

                if (sum == target) {

                    List<Integer> li = new ArrayList<>();

                    li.add(nums[j]);
                    li.add(nums[i]);
                    li.add(nums[left]);
                    li.add(nums[right]);

                    ans.add(li);

                    left++;
                    right--;

                    while (left < right &&
                           nums[left] == nums[left - 1]) {
                        left++;
                    }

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
    }
}
```

## 5. Understanding the Code

### Step 1: Sorting

```java
Arrays.sort(nums);
```

Sorting helps us:
- Use two pointers efficiently.
- Skip duplicate elements.
- Move pointers based on the current sum.

### Step 2: Fix the First Element

```java
for (int i = 0; i < nums.length - 3; i++) {

    if (i > 0 && nums[i] == nums[i - 1])
        continue;

    long new_target = (long) target - nums[i];

    threeSum(nums, i, ans, new_target);
}
```

Here:

- `i` represents the first element of the quadruplet.
- We skip duplicate first elements.
- `new_target` represents the remaining sum needed from three elements.

For example:

```text
target = 10
nums[i] = 1

new_target = 10 - 1 = 9
```

Now we need three elements whose sum is 9.

### Step 3: Fix the Second Element

```java
for (int i = j + 1; i < n - 2; i++) {

    if (i > j + 1 && nums[i] == nums[i - 1])
        continue;

    long target = new_target - nums[i];
}
```

Here:

- `j` is the first fixed index.
- `i` is the second fixed index.
- `target` is the sum required from the remaining two elements.

Example:

```text
new_target = 9
nums[i] = 2

target = 9 - 2 = 7
```

Now we need two elements whose sum is 7.

### Step 4: Apply Two Pointers

```java
int left = i + 1;
int right = n - 1;
```

Because the array is sorted:

- If the sum is smaller than the required target, move `left` forward.
- If the sum is greater, move `right` backward.
- If the sum matches, store the quadruplet.

```java
long sum = (long) nums[left] + nums[right];

if (sum == target) {
    // Store quadruplet
}
else if (sum < target) {
    left++;
}
else {
    right--;
}
```

### Step 5: Avoid Duplicate Quadruplets

There are three places where we skip duplicates.

**First element:**

```java
if (i > 0 && nums[i] == nums[i - 1])
    continue;
```

**Second element:**

```java
if (i > j + 1 && nums[i] == nums[i - 1])
    continue;
```

**Third and fourth elements:**

```java
while (left < right && nums[left] == nums[left - 1])
    left++;

while (left < right && nums[right] == nums[right + 1])
    right--;
```

These conditions ensure that we don't generate the same quadruplet multiple times.

## 6. Dry Run

Input:

```text
nums = [1, 0, -1, 0, -2, 2]
target = 0
```

After sorting:

```text
nums = [-2, -1, 0, 0, 1, 2]
```

### First iteration

Fix:

```text
nums[i] = -2
```

Remaining target:

```text
new_target = 0 - (-2) = 2
```

Now enter `threeSum()`.

Fix:

```text
nums[j] = -1
```

Remaining target:

```text
target = 2 - (-1) = 3
```

Initialize:

```text
left = 2  → nums[left] = 0
right = 5 → nums[right] = 2
```

Current sum:

```text
0 + 2 = 2
```

Since `2 < 3`, move `left`.

Now:

```text
left = 3 → nums[left] = 0
right = 5 → nums[right] = 2
```

Current sum:

```text
0 + 2 = 2
```

Again, move `left`.

Now:

```text
left = 4 → nums[left] = 1
right = 5 → nums[right] = 2
```

Current sum:

```text
1 + 2 = 3
```

Match found!

Quadruplet:

```text
[-2, -1, 1, 2]
```

### Next second element

Fix:

```text
nums[j] = 0
```

Remaining target:

```text
target = 2 - 0 = 2
```

Now:

```text
left = 3 → 0
right = 5 → 2
```

Current sum:

```text
0 + 2 = 2
```

Match found!

Quadruplet:

```text
[-2, 0, 0, 2]
```

The algorithm continues and finds the remaining unique quadruplet:

```text
[-1, 0, 0, 1]
```

Final Output:

```text
[
    [-2, -1, 1, 2],
    [-2, 0, 0, 2],
    [-1, 0, 0, 1]
]
```

## 7. Why Use `long`?

```java
long new_target = (long) target - nums[i];
long sum = (long) nums[left] + nums[right];
```

Even though `target` and array elements are integers, adding or subtracting large integer values can exceed the `int` range.

Using `long` prevents intermediate arithmetic overflow.

The cast must happen before addition:

```java
long sum = (long) nums[left] + nums[right];
```

## 8. Complexity Analysis

Let `n` be the length of the array.

| Operation | Time Complexity |
|---|---|
| Sorting | O(n log n) |
| First loop | O(n) |
| Second loop | O(n) |
| Two-pointer traversal | O(n) |

Overall:

**Time Complexity: O(n³)**

**Auxiliary Space: O(1)** excluding sorting implementation details and the output list.

## 9. Important Interview Takeaways

1. 4Sum can be reduced to 3Sum using one fixed element.
2. 3Sum can be reduced to Two Sum using another fixed element.
3. Sorting makes the two-pointer technique possible.
4. Skip duplicates at every fixed-pointer level and after finding a match.
5. Use `left < right` to ensure two distinct remaining indices.
6. Use `long` for intermediate arithmetic to prevent integer overflow.
7. The optimized time complexity is O(n³), compared with O(n⁴) brute force.

## 10. Remember

**4Sum = Sorting + Fix First Element + Fix Second Element + Two Pointers**

Brute Force: O(n⁴)

Optimized: **O(n³)**
