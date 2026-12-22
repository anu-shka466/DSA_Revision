
# Subsets – LeetCode 78

## 1. Problem

Given an array of unique elements, return all possible subsets (power set).

Example:

Input: nums = [1, 2, 3]

Output:

[
  [],
  [1],
  [2],
  [3],
  [1, 2],
  [1, 3],
  [2, 3],
  [1, 2, 3]
]

## 2. Pattern

Recursion + Backtracking (Include / Exclude)

## 3. Intuition

For every element, we have exactly two choices:

1. Exclude the current element.
2. Include the current element.

We recursively explore both choices.

For example, nums = [1, 2]:

For element 1:
- Exclude 1.
- Include 1.

For element 2:
- Exclude 2.
- Include 2.

This gives us:

[]
[2]
[1]
[1, 2]

Since every element has two choices, total subsets = 2^n.

## 4. Algorithm

1. Create an empty answer list and an empty temporary list.
2. Start recursion from index 0.
3. If index reaches nums.length:
   - We have considered every element.
   - Add a COPY of temp to ans.
   - Return.
4. First, exclude the current element and make a recursive call.
5. Include the current element in temp.
6. Make another recursive call.
7. Remove the last element from temp to backtrack.

## 5. Code

class Solution {
    public List<List<Integer>> subsets(int[] nums) {

        List<List<Integer>> ans = new ArrayList<>();
        List<Integer> temp = new ArrayList<>();

        func(nums, 0, ans, temp);

        return ans;
    }

    public void func(int[] nums, int i,
                     List<List<Integer>> ans,
                     List<Integer> temp) {

        // Base case
        if (i == nums.length) {
            ans.add(new ArrayList<>(temp));
            return;
        }

        // Choice 1: Exclude current element
        func(nums, i + 1, ans, temp);

        // Choice 2: Include current element
        temp.add(nums[i]);

        func(nums, i + 1, ans, temp);

        // Backtracking: Remove the included element
        temp.remove(temp.size() - 1);
    }
}

## 6. Dry Run

Input: nums = [1, 2]

Initial state:

i = 0
temp = []

### Step 1: Element 1

First choice: Exclude 1.

Call func(nums, 1).

temp = []

### Step 2: Element 2

First choice: Exclude 2.

Call func(nums, 2).

Now i == nums.length.

Add [] to ans.

Backtrack.

Second choice: Include 2.

temp = [2]

Call func(nums, 2).

Add [2] to ans.

Backtrack and remove 2.

Now temp = [].

### Step 3: Back to element 1

Now explore the second choice: Include 1.

temp = [1]

Call func(nums, 1).

### Step 4: Element 2

First choice: Exclude 2.

Call func(nums, 2).

Add [1] to ans.

Backtrack.

Second choice: Include 2.

temp = [1, 2]

Call func(nums, 2).

Add [1, 2] to ans.

Backtrack and remove 2.

Final answer:

[
  [],
  [2],
  [1],
  [1, 2]
]

## 7. Recursion Tree

                         []
                       /    \
                  Exclude 1  Include 1
                     []          [1]
                   /   \        /   \
             Exclude 2 Include 2 Exclude 2 Include 2
                []       [2]       [1]      [1,2]

Each leaf represents one subset.

## 8. Why do we use new ArrayList<>(temp)?

ans.add(new ArrayList<>(temp));

This is very important.

We need to store a separate copy of the current subset.

If we write:

ans.add(temp);

Every answer entry refers to the same temporary list.

When we backtrack and modify temp, previously stored subsets also change.

Creating a new ArrayList ensures every subset is stored independently.

## 9. Why do we remove the last element?

temp.add(nums[i]);

func(nums, i + 1, ans, temp);

temp.remove(temp.size() - 1);

After exploring the include choice, we must restore temp to its previous state.

This allows other recursive branches to work correctly.

This process is called BACKTRACKING.

## 10. Complexity Analysis

Let n = nums.length.

Number of subsets = 2^n.

Each subset can contain at most n elements.

Time Complexity: O(n × 2^n)

Auxiliary Space: O(n) for recursion stack and temporary list.

Output Space: O(n × 2^n)

## 11. Important Revision Points

- Every element has two choices: Include or Exclude.
- No swapping is required.
- The recursion moves to the next index.
- Base case occurs when i == nums.length.
- Always create a copy using new ArrayList<>(temp).
- Remove the last element after the include recursive call.
- Total subsets for n elements = 2^n.
