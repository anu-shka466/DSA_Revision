
# Subtree of Another Tree — LeetCode 572

## Pattern
Tree Recursion + DFS + Same Tree Comparison

## Problem
Given two binary trees, root and subRoot, check whether subRoot exists as a subtree inside root.

A subtree must have:
- Same node values.
- Same tree structure.
- All descendants of the matching node.

## Approach

We use two recursive functions:

### 1. isSubtree(root, subRoot)

Searches for a node in the main tree from which the subtree matches.

Steps:
1. If root is NULL, return false.
2. Check whether the trees starting at root and subRoot are identical.
3. If sameTree() returns true, return true.
4. Otherwise, recursively search the left subtree.
5. Recursively search the right subtree.
6. Return true if either side finds a match.

### 2. sameTree(root, subRoot)

Checks whether two trees are exactly identical.

Base cases:
- Both NULL → true.
- Only one NULL → false.
- Values differ → false.

Otherwise:
- Compare left subtrees.
- Compare right subtrees.
- Both must match.

## Java Code

```java
class Solution {
    public boolean isSubtree(TreeNode root, TreeNode subroot) {

        if (root == null) return false;

        if (sameTree(root, subroot)) {
            return true;
        }

        return isSubtree(root.left, subroot) ||
               isSubtree(root.right, subroot);
    }

    public boolean sameTree(TreeNode root, TreeNode subroot) {

        if (root == null && subroot == null) {
            return true;
        }

        if (root == null || subroot == null) {
            return false;
        }

        if (root.val != subroot.val) {
            return false;
        }

        return sameTree(root.left, subroot.left) &&
               sameTree(root.right, subroot.right);
    }
}
```

## Important Concepts

### Why two functions?
- isSubtree() searches for a matching starting node.
- sameTree() checks whether two complete trees are identical.

### Why use || in isSubtree()?
The subtree can exist on either the left or right side.
Only one side needs to return true.

### Why use && in sameTree()?
Both left and right subtrees must be identical.

### Difference between || and &&
- || → At least one condition must be true.
- && → Both conditions must be true.

## Complexity

Let:
- n = nodes in the main tree.
- m = nodes in subRoot.

Time: O(n * m)

Auxiliary Space: O(h + k)
- h = height of main tree.
- k = height of subRoot.

Worst-case auxiliary space: O(n + m).

## Key Takeaway

Remember the two responsibilities:

1. Search every possible starting node using isSubtree().
2. Verify complete structure and values using sameTree().

This is a common pattern in binary tree recursion problems.
