
# Combination Sum – LeetCode 39

## 1. Problem

Given an array of distinct integers `candidates` and a target integer `target`, find all unique combinations whose sum equals the target.

The same candidate can be selected unlimited times.

Example:

Input:
candidates = [2, 3, 6, 7]
target = 7

Output:
[
  [2, 2, 3],
  [7]
]

## 2. Pattern

Recursion + Backtracking (Include / Exclude)

## 3. Intuition

At every index, we have two choices:

1. Exclude the current element.
2. Include the current element.

The important difference is that we can select the same element multiple times.

Therefore:

- When we EXCLUDE an element, move to the next index (i + 1).
- When we INCLUDE an element, stay at the same index (i).

We maintain a variable `sum` to track the current sum of selected elements.

When sum becomes equal to target, we have found a valid combination.

## 4. Algorithm

1. Create an empty answer list and temporary list.
2. Start recursion with:
   - sum = 0
   - i = 0
3. Base case:
   - If i == candidates.length:
   - Check whether sum == target.
   - If true, add a copy of temp to ans.
   - Return.
4. First, exclude the current element and move to i + 1.
5. Check whether adding the current candidate keeps the sum within the target.
6. If valid:
   - Add candidates[i] to temp.
   - Update sum.
   - Recursively call the same index i because reuse is allowed.
7. Backtrack:
   - Subtract the last selected element from sum.
   - Remove the last element from temp.

## 5. Code (My Approach)

class Solution {
    public List<List<Integer>> combinationSum(int[] candidates, int target) {

        List<List<Integer>> ans = new ArrayList<>();
        List<Integer> temp = new ArrayList<>();

        func(candidates, target, 0, 0, ans, temp);

        return ans;
    }

    public void func(int[] candidates, int target,
                     int sum, int i,
                     List<List<Integer>> ans,
                     List<Integer> temp) {

        if (i == candidates.length) {
            if (sum == target) {
                ans.add(new ArrayList<>(temp));
            }
            return;
        }

        // Choice 1: Exclude current element
        func(candidates, target, sum, i + 1, ans, temp);

        // Choice 2: Include current element
        if (candidates[i] + sum <= target) {

            temp.add(candidates[i]);
            sum += candidates[i];

            // Stay at the same index because reuse is allowed
            func(candidates, target, sum, i, ans, temp);

            // Backtracking
            sum -= temp.get(temp.size() - 1);
            temp.remove(temp.size() - 1);
        }
    }
}

## 6. Dry Run

Input:

candidates = [2, 3, 6, 7]
target = 7

Initial call:

func(candidates, 7, 0, 0)

sum = 0
i = 0
temp = []

### Step 1: Index 0, Element 2

First choice: Exclude 2.

Move to index 1.

func(candidates, 7, 0, 1)

### Step 2: Index 1, Element 3

First choice: Exclude 3.

Move to index 2.

### Step 3: Index 2, Element 6

First choice: Exclude 6.

Move to index 3.

### Step 4: Index 3, Element 7

First choice: Exclude 7.

Move to index 4.

Now i == candidates.length.

sum = 0

No combination is added.

Backtrack to index 3.

Now include 7.

temp = [7]
sum = 7

Call func(candidates, 7, 7, 3).

The next recursive call stays at index 3.

But 7 + 7 > target, so inclusion is not possible.

Eventually, the recursive call skips 7 and reaches the base case.

sum == target.

Add [7] to ans.

Backtrack and remove 7.

### Step 5: Back to Index 0

Now we explore the second choice: Include 2.

temp = [2]
sum = 2

Call func(candidates, 7, 2, 0).

Notice that the index is still 0.

This allows us to select 2 again.

Include 2:

temp = [2, 2]
sum = 4

Call func(candidates, 7, 4, 0).

Again include 2:

temp = [2, 2, 2]
sum = 6

Now 2 + 6 > 7, so we cannot include another 2.

The recursion explores the exclude choice and reaches candidate 3.

Include 3:

temp = [2, 2, 3]
sum = 7

Continue recursion until the base case is reached.

Add [2, 2, 3] to ans.

Backtrack and restore temp and sum.

Final Answer:

[
  [7],
  [2, 2, 3]
]

The order can vary.

## 7. Understanding the Two Recursive Calls

### Exclude

func(candidates, target, sum, i + 1, ans, temp);

We skip the current element and move to the next index.

### Include

temp.add(candidates[i]);
sum += candidates[i];

func(candidates, target, sum, i, ans, temp);

We select the current element.

Notice that we pass `i`, not `i + 1`.

WHY?

Because the same candidate can be selected unlimited times.

## 8. Why do we backtrack?

After exploring the include choice, we need to restore the previous state.

sum -= temp.get(temp.size() - 1);
temp.remove(temp.size() - 1);

Example:

Before inclusion:

temp = [2]
sum = 2

After inclusion:

temp = [2, 2]
sum = 4

After backtracking:

temp = [2]
sum = 2

This ensures that the next recursive branch starts with the correct previous state.

## 9. Why do we use new ArrayList<>(temp)?

ans.add(new ArrayList<>(temp));

We need to store a separate copy of every valid combination.

If we directly add temp, all answer entries would refer to the same list.

Backtracking would then modify previously stored combinations.

Therefore, always create a copy.

## 10. Complexity Analysis

Let:
- n = number of candidates.
- T = target.
- m = smallest candidate.

Since every candidate is positive, the maximum number of elements in a combination is bounded by T / m.

Time Complexity: Exponential in the worst case. The exact work depends on the number of recursive branches and valid combinations generated.

Auxiliary Space: O(T / m) for recursion stack and temporary list.

Output Space: Depends on the number and size of valid combinations.

## 11. Important Revision Points

- Every element has two choices: Include or Exclude.
- Exclude means move to i + 1.
- Include means stay at i.
- Staying at the same index allows unlimited reuse.
- `sum` maintains the current combination total.
- `sum <= target` prevents exploring combinations that exceed the target.
- Base case checks whether all candidates have been considered.
- Always backtrack by restoring sum and temp.
- Use `new ArrayList<>(temp)` to store a separate copy.

## 12. Comparison with Subsets

| Subsets | Combination Sum |
|---|---|
| Include / Exclude | Include / Exclude |
| Every element used at most once | Same element can be reused |
| Include moves to i + 1 | Include stays at i |
| No target condition | Must achieve target sum |
| Generates all subsets | Generates valid combinations |

## 13. Interview Explanation

"We use recursion with an include-exclude approach. At every index, we have two choices: either exclude the current candidate and move to the next index, or include it and stay at the same index because unlimited reuse is allowed. We maintain a sum variable to track the current total. Once all candidates are processed, if the sum equals the target, we store a copy of the current combination. We backtrack after every inclusion to restore the previous state."
