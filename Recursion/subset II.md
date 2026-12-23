
# Subsets II – LeetCode 90

## 1. Problem

Given an integer array `nums` that may contain duplicates, return all possible subsets (power set).

The solution must not contain duplicate subsets.

Example:

Input:
nums = [1, 2, 2]

Output:
[
  [],
  [1],
  [2],
  [1, 2],
  [2, 2],
  [1, 2, 2]
]

## 2. Pattern

Recursion + Backtracking (Include / Exclude) + Duplicate Handling

## 3. Intuition

In Subsets I, every element is unique, so we simply make two choices:

1. Exclude the current element.
2. Include the current element.

But in this problem, the array may contain duplicates.

For example:

nums = [1, 2, 2]

If we don't handle duplicates, we may generate the same subset more than once.

To avoid this:

1. Sort the array so that duplicate elements become adjacent.
2. Use the include-exclude recursion approach.
3. Maintain a boolean variable `prevPicked`.
4. If the current element is equal to the previous element and the previous element was not picked, skip the current element.

## 4. Algorithm

1. Sort the input array.
2. Create an empty answer list and temporary list.
3. Start recursion from index 0 with `prevPicked = false`.
4. Base case:
   - If `i == nums.length`, add a copy of temp to ans.
   - Return.
5. First, exclude the current element and make a recursive call with `prevPicked = false`.
6. Check whether the current element is a duplicate:
   - If `i > 0`
   - AND `nums[i] == nums[i - 1]`
   - AND `prevPicked == false`
   - Return without including the current element.
7. Include the current element in temp.
8. Make a recursive call with `prevPicked = true`.
9. Remove the last element to backtrack.

## 5. Code (My Approach)

class Solution {
    public List<List<Integer>> subsetsWithDup(int[] nums) {

        Arrays.sort(nums);

        List<List<Integer>> ans = new ArrayList<>();
        List<Integer> temp = new ArrayList<>();

        func(nums, 0, ans, temp, false);

        return ans;
    }

    public void func(int[] nums, int i,
                     List<List<Integer>> ans,
                     List<Integer> temp,
                     boolean prevPicked) {

        if (i == nums.length) {
            ans.add(new ArrayList<>(temp));
            return;
        }

        // Exclude current element
        func(nums, i + 1, ans, temp, false);

        // Skip duplicate if previous equal element was not picked
        if (i > 0 && nums[i] == nums[i - 1] && !prevPicked) {
            return;
        }

        // Include current element
        temp.add(nums[i]);

        func(nums, i + 1, ans, temp, true);

        // Backtracking
        temp.remove(temp.size() - 1);
    }
}

## 6. Understanding prevPicked

`prevPicked` tells us whether the immediately previous element was included in the current subset.

Consider:

nums = [1, 2, 2]

When we reach the second 2, we have two cases.

### Case 1: Previous 2 was NOT picked

Current subset:

[1]

We excluded the first 2.

Now, if we include the second 2, we generate [1, 2] again through another branch.

Therefore, skip the second 2.

Condition:

if (nums[i] == nums[i - 1] && !prevPicked)

### Case 2: Previous 2 WAS picked

Current subset:

[1, 2]

Now we can include the second 2 because it generates a valid subset:

[1, 2, 2]

This subset contains two occurrences of 2, so we must allow it.

## 7. Dry Run

Input:

nums = [1, 2, 2]

After sorting:

nums = [1, 2, 2]

### Step 1: Index 0, Element 1

First choice: Exclude 1.

temp = []

Call func(nums, 1, false).

### Step 2: Index 1, First Element 2

First choice: Exclude 2.

temp = []

Call func(nums, 2, false).

### Step 3: Index 2, Second Element 2

Check:

i > 0                     = true
nums[i] == nums[i - 1]    = true
prevPicked                = false

The condition is true.

Therefore, return without including this 2.

No duplicate subset is generated.

Now backtrack to index 1.

### Step 4: Include First Element 2

temp = [2]

Call func(nums, 2, true).

At index 2:

nums[i] == nums[i - 1] = true
prevPicked = true

We are allowed to include the second 2.

temp = [2, 2]

At the base case, add [2, 2].

Backtrack.

### Step 5: Back to Index 0

Now include 1.

temp = [1]

Explore the remaining elements:

- Exclude first 2, then exclude second 2: [1]
- Exclude first 2, then try including second 2: skipped
- Include first 2, then exclude second 2: [1, 2]
- Include first 2, then include second 2: [1, 2, 2]

Final answer:

[
  [],
  [2],
  [2, 2],
  [1],
  [1, 2],
  [1, 2, 2]
]

Order can vary.

## 8. Why do we use new ArrayList<>(temp)?

ans.add(new ArrayList<>(temp));

We create a separate copy of the current subset.

If we use:

ans.add(temp);

Every entry would refer to the same temporary list.

When backtracking modifies temp, previously stored subsets would also change.

Therefore, always create a copy.

## 9. Why do we sort the array?

Sorting makes duplicate elements adjacent.

Example:

Before sorting:
[2, 1, 2]

After sorting:
[1, 2, 2]

Now we can easily identify duplicates using:

nums[i] == nums[i - 1]

Sorting is essential for this duplicate-handling logic.

## 10. Complexity Analysis

Let n = nums.length.

- Sorting: O(n log n)
- Number of possible subsets: 2^n
- Copying each subset: O(n) maximum

Time Complexity: O(n × 2^n)

Auxiliary Space: O(n) for recursion stack and temporary list.

Output Space: O(n × 2^n)

## 11. Subsets I vs Subsets II

| Subsets I | Subsets II |
|---|---|
| Elements are unique | Elements may contain duplicates |
| No sorting required | Sort the array |
| Simple include/exclude | Include/exclude with duplicate handling |
| No duplicate check | Skip equivalent choices |
| No prevPicked variable | Uses prevPicked variable |

## 12. Important Revision Points

- Sort the array before recursion.
- Every element has two choices: Include or Exclude.
- `prevPicked` tracks whether the previous element was included.
- Skip the current duplicate if the previous equal element was not picked.
- If the previous equal element was picked, allow the current element.
- Always use `new ArrayList<>(temp)` to store a subset.
- Remove the last element after the include recursive call.
- Total possible subsets before removing duplicates = 2^n.

## 13. Interview Explanation

"We use recursion with an include-exclude strategy. Since the array may contain duplicate elements, we first sort it so duplicates become adjacent. We maintain a boolean variable prevPicked to track whether the previous element was included. If the current element is equal to the previous element and the previous one was not picked, we skip it to avoid generating duplicate subsets. After including an element, we backtrack by removing it from the temporary list."
