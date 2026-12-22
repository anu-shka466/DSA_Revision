
# Permutations – LeetCode 46

## 1. Problem
Given an array of distinct integers, return all possible permutations.

Example:
Input: nums = [1, 2, 3]

Output:
[
  [1, 2, 3],
  [1, 3, 2],
  [2, 1, 3],
  [2, 3, 1],
  [3, 2, 1],
  [3, 1, 2]
]

## 2. Pattern
Recursion + Backtracking + Swapping

## 3. Intuition

We need to generate every possible arrangement of the array.

At every index, we try placing every remaining element at that index.

For example, for [1, 2, 3]:

- First, fix 1 at index 0.
- Then arrange the remaining elements [2, 3].
- Next, fix 2 at index 0.
- Then arrange the remaining elements [1, 3].
- Finally, fix 3 at index 0.

We use swapping to generate these arrangements without creating a new array at every recursive call.

## 4. Algorithm

1. Start recursion from index 0.
2. If index reaches nums.length, we have generated one complete permutation.
3. Convert the current array into a new List<Integer> and add it to the answer.
4. Otherwise, run a loop from the current index to the last index.
5. Swap the current index with j.
6. Recursively process the next index.
7. Swap back to restore the original arrangement (backtracking).

## 5. Corrected Code

class Solution {
    public List<List<Integer>> permute(int[] nums) {
        List<List<Integer>> ans = new ArrayList<>();

        func(nums, 0, ans);

        return ans;
    }

    public void func(int[] nums, int i, List<List<Integer>> ans) {

        // Base case
        if (i == nums.length) {
            List<Integer> temp = new ArrayList<>();

            for (int num : nums) {
                temp.add(num);
            }

            ans.add(temp);
            return;
        }

        // Try placing every remaining element at index i
        for (int j = i; j < nums.length; j++) {

            swap(nums, i, j);

            func(nums, i + 1, ans);

            // Backtrack
            swap(nums, i, j);
        }
    }

    public void swap(int[] nums, int i, int j) {
        int temp = nums[i];
        nums[i] = nums[j];
        nums[j] = temp;
    }
}

## 6. Dry Run

Input: nums = [1, 2, 3]

Initial call:
func(nums, 0)

### Step 1: i = 0

Loop j = 0, 1, 2.

First, j = 0:

Swap index 0 and 0.

[1, 2, 3]

Call func(nums, 1).

### Step 2: i = 1

First, j = 1:

Swap index 1 and 1.

[1, 2, 3]

Call func(nums, 2).

### Step 3: i = 2

First, j = 2:

Swap index 2 and 2.

[1, 2, 3]

Call func(nums, 3).

Now i == nums.length.

Add [1, 2, 3] to ans.

Backtrack by swapping index 2 and 2.

Next, j = 2 at i = 1:

Swap index 1 and 2.

[1, 3, 2]

Call func(nums, 2).

At i = 2, j = 2:

Add [1, 3, 2] to ans.

Backtrack.

Restore [1, 2, 3].

### Step 4: Back to i = 0

Next, j = 1:

Swap index 0 and 1.

[2, 1, 3]

Explore all arrangements starting with 2:

[2, 1, 3]
[2, 3, 1]

Backtrack and restore the original array.

### Step 5: j = 2

Swap index 0 and 2.

[3, 2, 1]

Explore all arrangements starting with 3:

[3, 2, 1]
[3, 1, 2]

Final answer:

[
  [1, 2, 3],
  [1, 3, 2],
  [2, 1, 3],
  [2, 3, 1],
  [3, 2, 1],
  [3, 1, 2]
]

## 7. Why do we swap back?

Consider:

[1, 2, 3]

After exploring the branch starting with 1, we need to restore the original array before trying 2 at index 0.

If we don't swap back, changes from the previous recursive branch will affect the next branch.

This restoration step is called BACKTRACKING.

## 8. Complexity Analysis

Let n be the number of elements.

- Number of permutations = n!
- Each permutation takes O(n) time to copy into the answer.

Time Complexity: O(n × n!)

Auxiliary Space: O(n) for recursion stack.

Output Space: O(n × n!) to store all permutations.

## 9. Important Revision Points

- Swapping places a selected element at the current index.
- Recursion moves to the next index.
- The base case means one complete permutation is generated.
- Always copy the current array into a separate list before adding it to the answer.
- Swap back after recursion to restore the previous state.
