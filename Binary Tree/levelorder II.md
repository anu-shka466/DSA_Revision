
# Binary Tree Level Order Traversal II — LeetCode 107

**Problem:** Binary Tree Level Order Traversal II

## Pattern
Tree + BFS + Queue

## Problem
Return the level order traversal of a binary tree from bottom to top.

- Traverse each level from left to right.
- Start the final answer from the leaf level.
- End with the root level.

## Approach: BFS + Reverse

1. Create an answer list and a queue.
2. If root is NULL, return an empty list.
3. Add root to the queue.
4. While the queue is not empty:
   - Store the current queue size.
   - Create a temporary list for the current level.
   - Process exactly `size` nodes.
   - Add each node's value to the temporary list.
   - Add its left and right children to the queue if they exist.
   - Add the temporary list to the answer.
5. Reverse the answer.
6. Return the answer.

## Java Code

```java
class Solution {
    public List<List<Integer>> levelOrderBottom(TreeNode root) {

        List<List<Integer>> ans = new ArrayList<>();
        Queue<TreeNode> q = new ArrayDeque<>();

        if (root == null) return ans;

        q.offer(root);

        while (!q.isEmpty()) {

            int size = q.size();
            List<Integer> temp = new ArrayList<>();

            while (size-- > 0) {

                TreeNode curr = q.poll();

                temp.add(curr.val);

                if (curr.left != null) {
                    q.offer(curr.left);
                }

                if (curr.right != null) {
                    q.offer(curr.right);
                }
            }

            ans.add(temp);
        }

        Collections.reverse(ans);

        return ans;
    }
}
```

## Important Concepts

### 1. Why use a Queue?
Queue follows FIFO (First In First Out), which helps us visit nodes level by level.

### 2. Why store `q.size()`?
It tells us how many nodes belong to the current level.

Children are added while processing, so we must not process those children in the same level.

### 3. Why use a temporary list?
To store all node values belonging to one particular level.

### 4. Why use Collections.reverse()?
Normal BFS gives top-to-bottom order. Reversing the list of levels gives bottom-to-top order.

## Complexity

- Time: O(n), every node is visited once.
- Space: O(n), for the queue and answer list.

## Key Takeaway

This problem uses normal BFS.

The only additional step compared to standard Level Order Traversal is:

`Collections.reverse(ans);`

**Remember:** Reverse the levels, not the elements inside each level.
