
# Minimum Depth of Binary Tree

**LeetCode 111**

## 1. Problem

Given the root of a binary tree, find its minimum depth.

Minimum depth is the number of nodes along the shortest path from the root node to the nearest leaf node.

**Important:** A leaf node is a node that has no left or right child.

## 2. Approaches

There are two approaches:

1. BFS (Level Order Traversal)
2. DFS (Recursion)

## 3. Approach 1: BFS (Recommended)

### Code

```java
class Solution {
    public int minDepth(TreeNode root) {
        if (root == null) return 0;

        Queue<TreeNode> q = new ArrayDeque<>();
        q.offer(root);

        int level = 1;

        while (!q.isEmpty()) {
            int size = q.size();

            for (int i = 0; i < size; i++) {
                TreeNode node = q.poll();

                // First leaf found gives minimum depth
                if (node.left == null && node.right == null) {
                    return level;
                }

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

- Use a queue to traverse the tree level by level.
- Start with depth = 1 because the root itself is at level 1.
- Process all nodes at the current level.
- Check whether the current node is a leaf.
- If it is a leaf, return the current level.
- Otherwise, add its non-null children to the queue.
- Increase the level after processing all nodes at that level.

### Why Does BFS Work?

BFS visits nodes level by level.

Therefore, the first leaf node found is guaranteed to be at the minimum depth.

We can return immediately without exploring the remaining nodes.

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

| Level | Nodes | Leaf found? |
|---|---|---|
| 1 | 1 | No |
| 2 | 2, 3 | Yes, node 3 |

Node 3 is the first leaf encountered.

**Output: 2**

We don't need to explore the deeper left subtree.

### Complexity

- **Time:** O(n) worst case, because every node may need to be visited.
- **Auxiliary Space:** O(w), where w is the maximum width of the tree. Worst case O(n).

## 4. Approach 2: DFS (Recursion)

### Code

```java
class Solution {
    public int minDepth(TreeNode root) {
        if (root == null) return 0;

        // If left subtree is empty, go right
        if (root.left == null) {
            return 1 + minDepth(root.right);
        }

        // If right subtree is empty, go left
        if (root.right == null) {
            return 1 + minDepth(root.left);
        }

        // Both children exist
        return 1 + Math.min(
            minDepth(root.left),
            minDepth(root.right)
        );
    }
}
```

### How It Works

- If the root is null, return 0.
- If the left child is null, calculate the depth through the right subtree.
- If the right child is null, calculate the depth through the left subtree.
- If both children exist, calculate both depths and return the smaller one plus 1.

### Important Concept

We cannot simply write:

```java
return 1 + Math.min(
    minDepth(root.left),
    minDepth(root.right)
);
```

Why?

Consider:

```text
        1
       /
      2
     /
    3
```

The right subtree is null, so its depth is 0.

Using `Math.min()` would incorrectly return 1.

But the actual minimum depth is 3 because node 3 is the nearest leaf.

Therefore, we must handle the missing-child cases separately.

### Complexity

- **Time:** O(n), because every node may be visited.
- **Auxiliary Space:** O(h), due to the recursion stack.
  - Balanced tree: O(log n)
  - Skewed tree: O(n)

## 5. BFS vs DFS

| Comparison | BFS | DFS |
|---|---|---|
| Technique | Queue | Recursion |
| Time | O(n) | O(n) |
| Auxiliary space | O(w) | O(h) |
| Early stopping | Yes, at first leaf | Generally no |
| Best use | Finding nearest leaf | Recursive tree-depth calculation |

## 6. Which Approach Is Better?

**BFS is recommended for Minimum Depth of Binary Tree.**

Reasons:

1. It visits nodes level by level.
2. The first leaf found is guaranteed to have minimum depth.
3. It can stop immediately after finding that leaf.
4. It avoids exploring unnecessary deeper levels.

DFS is also correct and is useful for understanding recursive tree problems.

## 7. Interview Takeaways

- Minimum depth means the shortest path from root to a leaf.
- A leaf must have both children null.
- BFS is a natural choice when searching for the nearest or shortest-level node.
- DFS must handle missing children carefully.
- Never treat a null child as a leaf when calculating minimum depth.
