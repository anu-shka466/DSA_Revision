
# Kth Smallest Element in a BST — LeetCode 230

## Pattern
BST + Inorder Traversal + Iterative DFS + Stack

## Problem
Given the root of a Binary Search Tree and an integer k, return the kth smallest value.

K is 1-indexed.

Example:
- 1st smallest = smallest value.
- 2nd smallest = second smallest value.
- 3rd smallest = third smallest value.

## Important BST Property

Inorder traversal of a BST gives values in sorted ascending order.

Inorder:
Left → Root → Right

Example BST:

        5
       / \
      3   7
     / \ / \
    2  4 6  8

Inorder:
2 → 3 → 4 → 5 → 6 → 7 → 8

Therefore, the 3rd smallest element is 4.

## Approach: Iterative Inorder Traversal

Instead of storing all inorder values, we use a Stack.

We stop as soon as we visit the kth node.

### Function 1: pushleft()

```java
public void pushleft(Stack<TreeNode> st, TreeNode root) {

    while (root != null) {
        st.push(root);
        root = root.left;
    }
}
```

Purpose:
- Push the entire left path into the stack.
- The leftmost node will be at the top.
- This ensures we visit the smallest available node first.

### Function 2: after()

```java
public TreeNode after(Stack<TreeNode> st) {

    TreeNode node = st.peek();
    st.pop();

    pushleft(st, node.right);

    return node;
}
```

Purpose:
1. Get the top node.
2. Remove it from the stack.
3. If it has a right subtree, push its leftmost path.
4. Return the removed node.

Why push the left path of the right subtree?

Because inorder traversal follows:
Left → Root → Right.

After visiting the current node, we must visit the leftmost node of its right subtree.

### Function 3: kthSmallest()

```java
public int kthSmallest(TreeNode root, int k) {

    if (root == null) return -1;

    Stack<TreeNode> st = new Stack<>();

    pushleft(st, root);

    while (!st.isEmpty()) {

        TreeNode node = after(st);

        k--;

        if (k == 0) {
            return node.val;
        }
    }

    return -1;
}
```

Purpose:
- Get nodes in sorted order.
- Decrease k after every visited node.
- When k becomes zero, return the current node's value.

## Complete Java Code

```java
class Solution {

    public void pushleft(Stack<TreeNode> st, TreeNode root) {

        while (root != null) {
            st.push(root);
            root = root.left;
        }
    }

    public TreeNode after(Stack<TreeNode> st) {

        TreeNode node = st.peek();
        st.pop();

        pushleft(st, node.right);

        return node;
    }

    public int kthSmallest(TreeNode root, int k) {

        if (root == null) return -1;

        Stack<TreeNode> st = new Stack<>();

        pushleft(st, root);

        while (!st.isEmpty()) {

            TreeNode node = after(st);

            k--;

            if (k == 0) {
                return node.val;
            }
        }

        return -1;
    }
}
```

## Dry Run

BST:

        5
       / \
      3   7
     / \ / \
    2  4 6  8

Find k = 3.

Initial:
pushleft(root)

Stack (top to bottom):
2, 3, 5

| Call | Visited node | Stack after processing | k |
|---|---:|---|---:|
| 1 | 2 | 3, 5 | 2 |
| 2 | 3 | 4, 5 | 1 |
| 3 | 4 | 5 | 0 |

When k becomes 0, return 4.

Output: 4

## Important Concepts

### 1. Why Inorder Traversal?
Because inorder traversal of a BST produces sorted ascending values.

### 2. Why use Stack?
To implement recursive inorder traversal iteratively.

### 3. Why push the leftmost path?
The leftmost node is the smallest available node.

### 4. Why push the right child's left path?
After visiting a node, inorder traversal moves to its right subtree and then visits its leftmost node.

### 5. Why decrease k?
Every visited node represents the next smallest value.

When k becomes zero, we have found the kth smallest element.

### 6. Why stop early?
We don't need to visit the remaining nodes after finding the answer.

## Complexity Analysis

Let:
- n = total number of nodes.
- h = height of the tree.
- k = requested position.

Time Complexity: O(h + k)
- Initial left path takes O(h).
- We process at most k nodes.
- Each node is pushed and popped at most once.

Auxiliary Space: O(h)
- Stack stores nodes along the traversal path.

Balanced BST: O(log n) space.
Skewed BST: O(n) space.

## Key Takeaway

Inorder traversal of BST = Sorted ascending order.

To find the kth smallest:
1. Perform iterative inorder traversal.
2. Count every visited node.
3. Stop when k becomes zero.
4. Return that node's value.

We do not need to store the complete sorted array.
