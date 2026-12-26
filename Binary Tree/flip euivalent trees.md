
# Flip Equivalent Binary Trees — LeetCode 951

## Pattern
Tree Recursion + DFS + Two Possibilities (With Flip / Without Flip)

## Problem
Two binary trees are flip equivalent if we can make them identical by swapping the left and right children of any nodes.

At every node, we have two possibilities:
1. Without flipping: Left matches left and right matches right.
2. With flipping: Left matches right and right matches left.

If either possibility works recursively, the trees are flip equivalent.

## Approach

### Step 1: Base cases
- Both nodes are NULL -> true.
- Only one node is NULL -> false.

### Step 2: Compare values
If current node values differ, return false.

### Step 3: Without flip
Compare:
- root1.left with root2.left
- root1.right with root2.right

Both comparisons must be true.

### Step 4: With flip
Compare:
- root1.left with root2.right
- root1.right with root2.left

Both comparisons must be true.

### Step 5: Final result
Return true if either configuration works.

## Java Code

```java
class Solution {
    public boolean flipEquiv(TreeNode root1, TreeNode root2) {

        if (root1 == null && root2 == null) {
            return true;
        }

        if (root1 == null || root2 == null) {
            return false;
        }

        if (root1.val != root2.val) {
            return false;
        }

        // Without flipping
        boolean withoutflip =
            flipEquiv(root1.left, root2.left) &&
            flipEquiv(root1.right, root2.right);

        // With flipping
        boolean withflip =
            flipEquiv(root1.left, root2.right) &&
            flipEquiv(root1.right, root2.left);

        return withoutflip || withflip;
    }
}
```

## Important Concepts

### 1. Why two possibilities?
Because at every node, its left and right child subtrees may be in their original positions or swapped.

### 2. Why use &&?
Both child subtree comparisons must succeed in a particular configuration.

### 3. Why use ||?
Either the flipped or unflipped configuration can make the trees equivalent.

### 4. Do we actually swap nodes?
No. We only compare the two possible arrangements. The original trees remain unchanged.

## Complexity

Let n and m be the number of nodes in the two trees.

- Time: O(n * m) worst case.
- Auxiliary Space: O(h), where h is the maximum recursion depth.
- Worst-case recursion depth: O(n + m).

## Key Takeaway

At every pair of nodes:
1. Compare their values.
2. Check without flip.
3. Check with flip.
4. Return true if either configuration matches.

Remember:

Without flip -> (left, left) AND (right, right)

With flip -> (left, right) AND (right, left)

Final answer -> withoutflip OR withflip.
