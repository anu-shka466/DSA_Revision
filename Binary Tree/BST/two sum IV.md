
# Two Sum IV – Input is a BST

**LeetCode 653**

## 1. Problem

Given the root of a Binary Search Tree (BST) and an integer `k`, return `true` if there exist two different elements whose sum equals `k`. Otherwise, return `false`.

## 2. Pattern

- BST
- Two Pointers
- Iterative Inorder Traversal
- Two Stacks

## 3. Main Idea

A BST has an important property:

- Inorder traversal gives values in ascending order.
- Reverse inorder traversal gives values in descending order.

We can use two stacks to maintain two pointers:

- `st1`: Moves from the smallest value towards larger values.
- `st2`: Moves from the largest value towards smaller values.

This is similar to the Two Sum problem on a sorted array, but we don't need to store all BST values in an array.

## 4. Code

```java
class Solution {

    // Push all left-side nodes
    public void pushleft(Stack<TreeNode> st1, TreeNode root) {
        while (root != null) {
            st1.push(root);
            root = root.left;
        }
    }

    // Push all right-side nodes
    public void pushright(Stack<TreeNode> st2, TreeNode root) {
        while (root != null) {
            st2.push(root);
            root = root.right;
        }
    }

    // Get the next greater element (Inorder)
    public TreeNode after(Stack<TreeNode> st1) {
        TreeNode node = st1.peek();
        st1.pop();

        pushleft(st1, node.right);

        return node;
    }

    // Get the next smaller element (Reverse Inorder)
    public TreeNode before(Stack<TreeNode> st2) {
        TreeNode node = st2.peek();
        st2.pop();

        pushright(st2, node.left);

        return node;
    }

    public boolean findTarget(TreeNode root, int k) {

        Stack<TreeNode> st1 = new Stack<>();
        Stack<TreeNode> st2 = new Stack<>();

        // Initialize both traversals
        pushleft(st1, root);
        pushright(st2, root);

        while (!st1.isEmpty() && !st2.isEmpty()) {

            TreeNode left = st1.peek();
            TreeNode right = st2.peek();

            // Stop if pointers meet or cross
            if (left.val >= right.val) break;

            long sum = (long) left.val + right.val;

            if (sum == k) {
                return true;
            }
            else if (sum < k) {
                // Need a bigger sum
                after(st1);
            }
            else {
                // Need a smaller sum
                before(st2);
            }
        }

        return false;
    }
}
```

## 5. Understanding the Two Stacks

Consider this BST:

```text
          5
         / \
        3   7
       / \ / \
      2  4 6  8
```

Inorder traversal:

```text
2 → 3 → 4 → 5 → 6 → 7 → 8
```

Reverse inorder traversal:

```text
8 → 7 → 6 → 5 → 4 → 3 → 2
```

Initial stack contents (top to bottom):

**Stack 1:**

```text
Top → 2
      3
      5
```

**Stack 2:**

```text
Top → 8
      7
      5
```

Therefore:

- Left pointer starts at 2 (smallest).
- Right pointer starts at 8 (largest).

## 6. Understanding Helper Functions

### A. pushleft()

```java
public void pushleft(Stack<TreeNode> st1, TreeNode root) {
    while (root != null) {
        st1.push(root);
        root = root.left;
    }
}
```

- Pushes the current node.
- Moves towards its left child.
- Continues until it reaches null.

**Purpose:** Finds the smallest available node in the current subtree.

### B. pushright()

```java
public void pushright(Stack<TreeNode> st2, TreeNode root) {
    while (root != null) {
        st2.push(root);
        root = root.right;
    }
}
```

- Pushes the current node.
- Moves towards its right child.
- Continues until it reaches null.

**Purpose:** Finds the largest available node in the current subtree.

### C. after()

```java
public TreeNode after(Stack<TreeNode> st1) {
    TreeNode node = st1.peek();
    st1.pop();

    pushleft(st1, node.right);

    return node;
}
```

Gets the next greater node in inorder traversal.

Steps:

1. Pop the current node.
2. Move to its right subtree.
3. Push the entire left path of that right subtree.
4. Return the popped node.

Example:

When node 3 is popped, its right subtree contains 4.

So the next available node becomes 4.

### D. before()

```java
public TreeNode before(Stack<TreeNode> st2) {
    TreeNode node = st2.peek();
    st2.pop();

    pushright(st2, node.left);

    return node;
}
```

Gets the next smaller node in reverse inorder traversal.

Steps:

1. Pop the current node.
2. Move to its left subtree.
3. Push the entire right path of that left subtree.
4. Return the popped node.

Example:

When node 8 is popped, the next available node becomes 7.

## 7. Main Logic

```java
if (left.val >= right.val) break;
```

**Why?**

We need two different nodes.

When the left pointer meets or crosses the right pointer, no valid pair remains.

```java
if (sum == k) {
    return true;
}
```

If the sum equals k, we found our answer.

```java
else if (sum < k) {
    after(st1);
}
```

If the sum is smaller than k, we need a bigger value.

So move the left pointer forward to the next greater element.

```java
else {
    before(st2);
}
```

If the sum is greater than k, we need a smaller value.

So move the right pointer backward to the next smaller element.

## 8. Dry Run

BST:

```text
          5
         / \
        3   7
       / \ / \
      2  4 6  8
```

Target:

```text
k = 12
```

Initial pointers:

```text
left = 2
right = 8
```

| Iteration | Left | Right | Sum | Action |
|---|---:|---:|---:|---|
| 1 | 2 | 8 | 10 | Sum < k, move left |
| 2 | 3 | 8 | 11 | Sum < k, move left |
| 3 | 4 | 8 | 12 | Found! |

**Output:**

```text
true
```

Because:

```text
4 + 8 = 12
```

## 9. Why Do We Use Two Stacks?

| Two-stack approach | Array approach |
|---|---|
| Traverses BST directly | Stores all BST values |
| Uses two stacks | Uses an array/list |
| O(h) auxiliary space | O(n) auxiliary space |
| O(n) worst-case time | O(n) time |

## 10. Complexity Analysis

Let:
- n = Number of nodes
- h = Height of the BST

**Time Complexity: O(n)**

Each node is pushed and popped at most once in each traversal. The two traversals together take O(n) time.

**Auxiliary Space: O(h)**

Both stacks store traversal paths.

- Balanced BST: O(log n)
- Skewed BST: O(n)

## 11. Important Interview Points

1. Inorder traversal of BST produces sorted ascending values.
2. Reverse inorder traversal produces sorted descending values.
3. Two stacks help implement two pointers without creating an array.
4. If sum < k, move the left pointer forward.
5. If sum > k, move the right pointer backward.
6. `left.val >= right.val` prevents using the same node twice and stops pointer crossing.
7. Use `long` for the sum to avoid integer overflow.

## 12. Remember

This solution is essentially **Two Sum on a sorted array**, but instead of using array indices, we use two BST iterators implemented with stacks.
