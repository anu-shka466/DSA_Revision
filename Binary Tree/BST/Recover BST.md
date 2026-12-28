
# Recover Binary Search Tree — LeetCode 99

## Problem
Two nodes of a Binary Search Tree (BST) are swapped by mistake.

Recover the tree by swapping their values back.

**Important:** Do not change the tree structure.

## Pattern
- Inorder Traversal
- BST
- Finding Inversions
- DFS (Recursion)

## 1. Key Concept

The inorder traversal of a valid BST always gives values in **ascending order**.

Example of a valid BST:

```text
        3
       / \
      1   4
       \
        2
```

Inorder traversal:

```text
1 → 2 → 3 → 4
```

If two nodes are swapped, the inorder sequence will no longer be sorted.

Example:

```text
        3
       / \
      1   4
       \
        2
```

Suppose values `2` and `3` are swapped.

Inorder sequence:

```text
1 → 3 → 2 → 4
```

Here, `3 > 2` is an inversion.

Our task is to identify the two incorrect nodes and swap their values.

## 2. Your Approach

```java
class Solution {
    int wrong = 0;
    TreeNode node1, node2, node3, node4, prev = null;

    public void recoverTree(TreeNode root) {
        if(root == null) return;

        func(root);

        if(wrong == 1) {
            swap(node1, node2);
        } else {
            swap(node1, node4);
        }
    }

    public void func(TreeNode root) {
        if(root == null) return;

        func(root.left);

        if(prev != null && prev.val >= root.val) {
            if(wrong == 0) {
                node1 = prev;
                node2 = root;
                wrong++;
            } else {
                node3 = prev;
                node4 = root;
                wrong++;
            }
        }

        prev = root;

        func(root.right);
    }

    public void swap(TreeNode node1, TreeNode node2) {
        int temp = node1.val;
        node1.val = node2.val;
        node2.val = temp;
    }
}
```

### How does it work?

**Step 1: Inorder traversal**

```java
func(root.left);
```
First visit the left subtree.

**Step 2: Find an incorrect order**

```java
if(prev != null && prev.val >= root.val)
```

- `prev` stores the previously visited node.
- `root` is the current node.
- If the previous value is greater than or equal to the current value, we found an inversion.

**Step 3: Store the incorrect nodes**

```java
if(wrong == 0) {
    node1 = prev;
    node2 = root;
    wrong++;
} else {
    node3 = prev;
    node4 = root;
    wrong++;
}
```

- First inversion: store `node1` and `node2`.
- Second inversion: store `node3` and `node4`.

**Step 4: Update previous node**

```java
prev = root;
```

The current node becomes the previous node for the next comparison.

**Step 5: Visit right subtree**

```java
func(root.right);
```

Continue inorder traversal.

**Step 6: Swap the incorrect values**

```java
if(wrong == 1) {
    swap(node1, node2);
} else {
    swap(node1, node4);
}
```

There are two possible cases.

## 3. Two Important Cases

### Case 1: Adjacent nodes are swapped

Inorder sequence:

```text
1 → 3 → 2 → 4
```

Only one inversion:

```text
3 > 2
```

Stored nodes:

```text
node1 = 3
node2 = 2
```

Swap `node1` and `node2`.

Correct sequence:

```text
1 → 2 → 3 → 4
```

### Case 2: Non-adjacent nodes are swapped

Inorder sequence:

```text
1 → 5 → 3 → 4 → 2 → 6
```

Two inversions:

```text
5 > 3
5 > 2
```

First inversion:

```text
node1 = 5
node2 = 3
```

Second inversion:

```text
node3 = 4
node4 = 2
```

Swap `node1` and `node4`.

Correct sequence:

```text
1 → 2 → 3 → 4 → 5 → 6
```

**Why do we swap `node1` and `node4`?**

The first incorrect larger value is `5`, and the last incorrect smaller value is `2`. These are the two values that were originally swapped.

## 4. Simpler and Standard Approach

We can solve the same problem using only three pointers:

```java
class Solution {
    TreeNode first = null;
    TreeNode second = null;
    TreeNode prev = null;

    public void recoverTree(TreeNode root) {
        func(root);
        swap(first, second);
    }

    public void func(TreeNode root) {
        if(root == null) return;

        func(root.left);

        if(prev != null && prev.val > root.val) {
            if(first == null) {
                first = prev;
            }
            second = root;
        }

        prev = root;

        func(root.right);
    }

    public void swap(TreeNode a, TreeNode b) {
        int temp = a.val;
        a.val = b.val;
        b.val = temp;
    }
}
```

### Why is this simpler?

- `first` is assigned only during the first inversion.
- `second` is updated whenever an inversion is found.
- For adjacent swapped nodes, `second` is the current node at the first inversion.
- For non-adjacent swapped nodes, `second` gets updated at the second inversion.

Therefore, we only need to swap:

```java
swap(first, second);
```

## 5. Complexity Analysis

Let `n` be the number of nodes and `h` be the height of the tree.

| Complexity | Value | Reason |
|---|---|---|
| Time | O(n) | Every node is visited once |
| Auxiliary Space | O(h) | Recursive call stack |

- Balanced BST: O(log n) recursion space.
- Skewed BST: O(n) recursion space.

## 6. Important Interview Points

1. Inorder traversal of a BST produces sorted values.
2. A swapped pair creates one or two inversions in the inorder sequence.
3. Adjacent swapped nodes produce one inversion.
4. Non-adjacent swapped nodes produce two inversions.
5. We only swap node values, not the actual tree structure.
6. The standard solution uses three pointers: `first`, `second`, and `prev`.

**Remember:** Inorder traversal + inversion detection + swapping = Recover BST.
