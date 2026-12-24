
# Permutations II – LeetCode 47

## 1. Problem

Given an array nums that may contain duplicate elements, return all possible unique permutations.

Example:

Input:
nums = [1, 1, 2]

Output:
[
  [1, 1, 2],
  [1, 2, 1],
  [2, 1, 1]
]

## 2. Pattern

Recursion + Backtracking + Swapping + HashSet

## 3. Intuition

In normal Permutations (LeetCode 46), we generate permutations by swapping every remaining element with the current index.

But here, the array may contain duplicate elements.

Example:

nums = [1, 1, 2]

If we swap both occurrences of 1 with index 0, we generate the same permutation again.

To avoid this, we use a HashSet at every recursive level.

The HashSet stores the values that we have already considered for the current index.

If a value is already present in the set, we skip it.

This ensures that we don't generate duplicate permutations.

## 4. Algorithm

1. Create an empty answer list.
2. Start recursion from index 0.
3. Base case:
   - If i == nums.length, we have generated one complete permutation.
   - Copy the current array into a new list.
   - Add it to ans.
4. Create a new HashSet at the current recursive level.
5. Run a loop from j = i to nums.length - 1.
6. Check whether nums[j] is already present in the set.
   - If yes, skip it.
   - Otherwise, add nums[j] to the set.
7. Swap nums[i] and nums[j].
8. Recursively process the next index.
9. Swap back to restore the original array.

## 5. Code (My Approach)

class Solution {
    public List<List<Integer>> permuteUnique(int[] nums) {

        List<List<Integer>> ans = new ArrayList<>();

        func(nums, 0, ans);

        return ans;
    }

    public void func(int[] nums, int i,
                     List<List<Integer>> ans) {

        // Base case
        if (i == nums.length) {

            List<Integer> temp = new ArrayList<>();

            for (int num : nums) {
                temp.add(num);
            }

            ans.add(temp);
            return;
        }

        // New set for every recursive level
        HashSet<Integer> set = new HashSet<>();

        for (int j = i; j < nums.length; j++) {

            // Skip duplicate values at this level
            if (set.contains(nums[j])) {
                continue;
            }

            set.add(nums[j]);

            // Choose
            swap(nums, i, j);

            // Explore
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

Input:

nums = [1, 1, 2]

Initial call:

func(nums, 0)

### Step 1: i = 0

Create a new HashSet.

set = {}

Loop j = 0 to 2.

First, j = 0:

nums[j] = 1

1 is not present in the set.

Add 1:

set = {1}

Swap index 0 and 0.

nums = [1, 1, 2]

Call func(nums, 1).

### Step 2: i = 1

Create a NEW HashSet.

set = {}

First, j = 1:

nums[j] = 1

1 is not present.

Add 1:

set = {1}

Swap index 1 and 1.

nums = [1, 1, 2]

Call func(nums, 2).

### Step 3: i = 2

Create another new HashSet.

set = {}

j = 2:

nums[j] = 2

Add 2 to the set.

Swap index 2 and 2.

nums = [1, 1, 2]

Call func(nums, 3).

Now:

i == nums.length

Create a new list and add:

[1, 1, 2]

Backtrack.

### Step 4: Back to i = 1

Next, j = 2:

nums[j] = 2

2 is not present in the current set.

Add 2:

set = {1, 2}

Swap index 1 and 2.

nums = [1, 2, 1]

Call func(nums, 2).

At index 2, the remaining element is 1.

Add:

[1, 2, 1]

Backtrack and restore the array.

### Step 5: Back to i = 0

Next, j = 1:

nums[j] = 1

But 1 is already present in the HashSet of index 0.

Therefore:

if (set.contains(nums[j])) continue;

Skip this branch.

This prevents generating duplicate permutations.

### Step 6: j = 2

nums[j] = 2

2 is not present in the set.

Add 2:

set = {1, 2}

Swap index 0 and 2.

nums = [2, 1, 1]

Call func(nums, 1).

Generate the remaining arrangement:

[2, 1, 1]

Final Answer:

[
  [1, 1, 2],
  [1, 2, 1],
  [2, 1, 1]
]

## 7. Understanding HashSet (Most Important)

HashSet<Integer> set = new HashSet<>();

Why do we create a HashSet?

Because we need to avoid selecting the same value more than once for the same index.

Example:

nums = [1, 1, 2]

At index 0:

First choice:
Select 1.

Second choice:
Select 1 again.

Both choices generate the same arrangements.

Therefore, we skip the second occurrence of 1 at this level.

## 8. Why do we create HashSet inside the recursive function?

This is extremely important.

HashSet<Integer> set = new HashSet<>();

The set must be created separately at every recursive level.

Example:

At index 0:
set = {1, 2}

At index 1:
set = {1, 2}

These are two different HashSets.

Why?

Because duplicate checking is required separately for every position.

A value may already have been used at index 0 but still be valid at index 1.

If we use one global HashSet, we may incorrectly skip valid permutations.

## 9. Why do we swap back?

swap(nums, i, j);

func(nums, i + 1, ans);

swap(nums, i, j);

First swap:
Choose an element for the current position.

Recursive call:
Explore the remaining positions.

Second swap:
Restore the original array.

This allows us to explore other possible arrangements.

This process is called BACKTRACKING.

## 10. Complexity Analysis

Let n = nums.length.

Let U be the number of unique permutations.

- There are U unique permutations.
- Each permutation contains n elements.
- Copying each permutation takes O(n).
- HashSet operations take O(1) average time.

Time Complexity: O(n × n!) is a safe worst-case upper bound.

Auxiliary Space: O(n²) in the worst case, considering recursion stack and the HashSets maintained at different levels.

Output Space: O(n × U).

## 11. Permutations I vs Permutations II

| Permutations I | Permutations II |
|---|---|
| All elements are distinct | Elements may contain duplicates |
| Simple swapping | Swapping + HashSet |
| No duplicate check | HashSet avoids duplicate choices |
| No sorting required | No sorting required in this approach |
| Generates n! permutations | Generates only unique permutations |

## 12. Important Revision Points

- Use swapping to generate permutations.
- Use a HashSet at every recursive level.
- The HashSet stores values already considered for the current index.
- If a value is already present, skip it.
- Create a new HashSet inside the recursive function.
- Always swap back after recursion.
- Copy the current array when adding a permutation to the answer.
- Sorting is not required when using this HashSet approach.

## 13. Interview Explanation

"We use recursion and backtracking with swapping to generate permutations. Since the input can contain duplicate values, we create a HashSet at every recursive level. Before selecting an element for the current index, we check whether its value has already been considered at that level. If it has, we skip it; otherwise, we add it to the set, swap it with the current index, and recursively process the next index. After recursion, we swap back to restore the original array. This ensures that every unique permutation is generated only once."
