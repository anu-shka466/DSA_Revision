
# Maximum Depth of Binary Tree

**LeetCode 104**

## 1. Problem

Given the root of a binary tree, find its maximum depth.

Maximum depth is the number of nodes along the longest path from the root node to the farthest leaf node.

## 2. Approaches

1. DFS (Depth First Search) - Recursion
2. BFS (Breadth First Search) - Level Order Traversal

## 3. Approach 1: DFS (Recursion) — Recommended

### Code

```java
class Solution {
    public int maxDepth(TreeNode root) {
        if (root == null) return 0;

        int lheight = maxDepth(root.left);
        int rheight = maxDepth(root.right);

        return Math.max(lheight, rheight) + 1;
    }
}
```

### How It Works

1. If the root is null, return 0.
2. Calculate the maximum depth of the left subtree.
3. Calculate the maximum depth of the right subtree.
4. Return the maximum of both heights + 1 for the current node.

### Dry Run

Consider:

```text
        1
       / \
      2   3
     /
    4
   /
  5
```

Recursion calculates the height from bottom to top.

| Node | Left Height | Right Height | Returned Height |
|---|---:|---:|---:|
| 5 | 0 | 0 | 1 |
| 4 | 1 | 0 | 2 |
| 2 | 2 | 0 | 3 |
| 3 | 0 | 0 | 1 |
| 1 | 3 | 1 | 4 |

**Output: 4**

### Complexity

- Time: O(n) — Every node is visited once.
- Auxiliary Space: O(h) — Recursion stack.
  - Balanced tree: O(log n)
  - Skewed tree: O(n)

## 4. Approach 2: BFS (Level Order Traversal)

### Code

```java
class Solution {
    public int maxDepth(TreeNode root) {
        if (root == null) return 0;

        Queue<TreeNode> q = new ArrayDeque<>();
        q.offer(root);

        int level = 0;

        while (!q.isEmpty()) {
            int size = q.size();

            for (int i = 0; i < size; i++) {
                TreeNode node = q.poll();

                if (node.left != null) {
                    q.offer(node.left);
                }

                if (node.right != null) {
                    q.offer(node.right);
                }
            }

            level++;
        }

        return level;
    }
}
```

### How It Works

1. If the root is null, return 0.
2. Create a queue and insert the root.
3. Initialize `level = 0`.
4. Process all nodes at the current level.
5. Add their non-null children to the queue.
6. After processing the entire level, increment `level`.
7. When the queue becomes empty, return `level`.

### Dry Run

Consider:

```text
        1          Level 1
       / \
      2   3        Level 2
     /
    4              Level 3
   /
  5                Level 4
```

| Iteration | Nodes Processed | Level |
|---|---|---:|
| 1 | 1 | 1 |
| 2 | 2, 3 | 2 |
| 3 | 4 | 3 |
| 4 | 5 | 4 |

After processing all levels, the queue becomes empty.

**Output: 4**

### Complexity

- Time: O(n) — Every node is visited once.
- Auxiliary Space: O(w) — Queue stores nodes at a level.
  - Worst case: O(n).

## 5. DFS vs BFS Comparison

| Comparison | DFS | BFS |
|---|---|---|
| Technique | Recursion | Queue |
| Time | O(n) | O(n) |
| Auxiliary Space | O(h) | O(w) |
| Processing | Subtree by subtree | Level by level |
| Code | Shorter | Slightly longer |

Where:
- n = Number of nodes
- h = Height of tree
- w = Maximum width of tree

## 6. Which Approach Is Better?

**DFS (Recursion) is recommended for Maximum Depth.**

Reasons:

1. Directly follows the recursive definition of tree height.
2. Simple and concise implementation.
3. Helps understand recursion and postorder DFS.
4. Useful for solving other tree problems like Diameter of Binary Tree and Balanced Binary Tree.

BFS is also correct and useful when we need to calculate depth level by level.

## 7. Important Interview Takeaways

- Maximum depth = 1 + max(left height, right height).
- Minimum depth = shortest path from root to a leaf.
- DFS calculates subtree heights recursively.
- BFS calculates depth by counting levels.
- In DFS, the answer is calculated while recursion returns from children.
- In BFS, the answer is calculated by counting completed levels.
