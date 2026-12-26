
# Children Sum Property — GFG

**Problem:** https://www.geeksforgeeks.org/problems/children-sum-parent/1

## Pattern
Tree Recursion + DFS

## Problem
Check whether every non-leaf node has a value equal to the sum of its left and right child values.

Rules:
- NULL child has value 0.
- Leaf nodes are always valid.
- Every non-leaf node must satisfy:
  `root.data = root.left.data + root.right.data`

## Approach: Recursion

1. If root is NULL or a leaf node, return true.
2. Initialize left and right values to 0.
3. If the left child exists, get its value.
4. If the right child exists, get its value.
5. If left + right is not equal to root.data, return false.
6. Recursively check both subtrees.
7. Return true only if both subtrees are valid.

## Java Code

```java
class Solution {
    public boolean isSumProperty(Node root) {

        // Base case: NULL or leaf node
        if (root == null ||
            (root.left == null && root.right == null)) {
            return true;
        }

        int left = 0, right = 0;

        if (root.left != null) {
            left = root.left.data;
        }

        if (root.right != null) {
            right = root.right.data;
        }

        // Check current node
        if (left + right != root.data) {
            return false;
        }

        // Check both subtrees
        return isSumProperty(root.left) &&
               isSumProperty(root.right);
    }
}
```

## Important Concepts

### 1. Why initialize left and right with 0?
Because a NULL child is considered to have value 0.

### 2. Why return true for leaf nodes?
A leaf has no children, and the problem considers all leaf nodes valid by default.

### 3. Why check both subtrees?
Even if the current node satisfies the property, one of its descendants might violate it.

### 4. Why use &&?
Both left and right subtrees must satisfy the property.

## Complexity

- Time: O(n), every node is visited once.
- Auxiliary Space: O(h), recursion stack.
  - Balanced tree: O(log n)
  - Skewed tree: O(n)

## Key Takeaway

At every node:
1. Check the current node's children sum.
2. Recursively validate the left subtree.
3. Recursively validate the right subtree.

This is a DFS-based recursive tree validation problem.
