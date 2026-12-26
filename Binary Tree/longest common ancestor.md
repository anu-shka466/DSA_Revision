
# Lowest Common Ancestor of Deepest Leaves — LeetCode 1123

## Pattern
Tree Recursion + Postorder DFS + Pair (Node + Height)

## Problem

Given the root of a binary tree, find the Lowest Common Ancestor (LCA) of all the deepest leaves.

### Important Definitions

**1. Leaf Node**
A node that has no left and right children.

```java
root.left == null && root.right == null
```

**2. Depth**
- Root has depth 0.
- Its children have depth 1.
- Their children have depth 2, and so on.

**3. Deepest Leaves**
The leaf nodes having the maximum depth in the entire tree.

**4. Lowest Common Ancestor (LCA)**
The deepest node that is an ancestor of all the given nodes.

---

## Main Approach: Postorder DFS + Pair

We use a Pair class to return two values from every recursive call:

```java
class Pair {
    TreeNode node;
    int height;

    Pair(TreeNode node, int height) {
        this.node = node;
        this.height = height;
    }
}
```

### What does Pair store?

| Variable | Meaning |
|---|---|
| node | LCA of the deepest leaves in the current subtree |
| height | Height of the current subtree |

**Important:** We calculate the answer from the bottom to the top of the tree.

That is why we use Postorder DFS:

1. Process left subtree.
2. Process right subtree.
3. Process current node.

---

## Step-by-Step Conditions

### Step 1: Base Case

```java
if (root == null) {
    return new Pair(null, 0);
}
```

If the current node is NULL:

- There is no LCA, so node = null.
- Height = 0.

Why 0?

A NULL subtree has height 0 in this approach.

### Step 2: Recursive Calls

```java
Pair left = LCA(root.left);
Pair right = LCA(root.right);
```

We recursively calculate two things for both subtrees:

- Left subtree's LCA and height.
- Right subtree's LCA and height.

Now we have three possible conditions.

### Step 3: Condition 1 — Both Heights Are Equal

```java
if (left.height == right.height) {
    return new Pair(root, left.height + 1);
}
```

**Meaning:**

The left and right subtrees have equal heights.

Therefore, their deepest leaves are at the same depth.

The current root becomes the LCA because it is the common ancestor of the deepest leaves on both sides.

Height of the current subtree:

```java
left.height + 1
```

Why +1?

Because the current root adds one level to the subtree height.

**Example:**

```text
          1
         / \
        2   3
       /     \
      4       5
```

- Left height = 2
- Right height = 2
- Both sides have deepest leaves at equal depth.

Therefore:

```java
LCA = 1
height = 3
```

### Step 4: Condition 2 — Left Height Is Greater

```java
if (left.height > right.height) {
    return new Pair(left.node, left.height + 1);
}
```

**Meaning:**

The left subtree is deeper than the right subtree.

Therefore, the deepest leaves of the current subtree must be present in the left subtree.

So we simply carry forward:

- LCA from the left subtree.
- Left subtree height + 1.

Why don't we return the current root?

Because the deepest leaves are only present on the left side. Their LCA has already been determined inside the left subtree.

**Example:**

```text
          1
         /
        2
       /
      4
```

- Left height = 2
- Right height = 0

Therefore:

```java
LCA = left.node
height = left.height + 1
```

### Step 5: Condition 3 — Right Height Is Greater

```java
return new Pair(right.node, right.height + 1);
```

**Meaning:**

The right subtree is deeper than the left subtree.

Therefore, the deepest leaves are present in the right subtree.

We carry forward:

- LCA from the right subtree.
- Right subtree height + 1.

**Example:**

```text
       1
        \
         3
          \
           5
```

- Left height = 0
- Right height = 2

Therefore:

```java
LCA = right.node
height = right.height + 1
```

---

## Complete Java Code

```java
class Pair {
    TreeNode node;
    int height;

    Pair(TreeNode node, int height) {
        this.node = node;
        this.height = height;
    }
}

class Solution {

    public TreeNode lcaDeepestLeaves(TreeNode root) {

        Pair ans = LCA(root);

        return ans.node;
    }

    public Pair LCA(TreeNode root) {

        // Base case
        if (root == null) {
            return new Pair(null, 0);
        }

        // Postorder: first process left and right
        Pair left = LCA(root.left);
        Pair right = LCA(root.right);

        // Condition 1: Both heights are equal
        if (left.height == right.height) {
            return new Pair(root, left.height + 1);
        }

        // Condition 2: Left subtree is deeper
        if (left.height > right.height) {
            return new Pair(left.node, left.height + 1);
        }

        // Condition 3: Right subtree is deeper
        return new Pair(right.node, right.height + 1);
    }
}
```

---

## Dry Run

Consider this tree:

```text
             3
            / \
           5   1
          / \ / \
         6  2 0  8
           / \
          7   4
```

Deepest leaves are:

```text
7 and 4
```

Their LCA is node `2`.

### Step 1: Node 6

Both children are NULL.

- Left height = 0
- Right height = 0

Condition 1:

```java
return new Pair(6, 1);
```

### Step 2: Node 7 and Node 4

Both are leaf nodes.

For each leaf:

```java
return new Pair(leaf, 1);
```

### Step 3: Node 2

Its children are 7 and 4.

- Left height = 1
- Right height = 1

Condition 1:

```java
return new Pair(2, 2);
```

Why node 2?

Because both deepest leaves are on its left and right sides. Node 2 is their LCA.

### Step 4: Node 5

Its children are 6 and 2.

- Left height = 1
- Right height = 2

Condition 2:

```java
return new Pair(2, 3);
```

The deepest leaves are inside the right subtree, so carry forward node 2.

### Step 5: Node 1

Its children are 0 and 8.

- Left height = 1
- Right height = 1

Condition 1:

```java
return new Pair(1, 2);
```

### Step 6: Node 3

Its children are 5 and 1.

- Left height = 3
- Right height = 2

Condition 2:

```java
return new Pair(2, 4);
```

Final result:

```java
return ans.node;
```

**Output: Node 2**

---

## All Three Conditions — Quick Revision

| Condition | What it means | What we return |
|---|---|---|
| left.height == right.height | Both sides equally deep | Current root |
| left.height > right.height | Left side is deeper | left.node |
| right.height > left.height | Right side is deeper | right.node |

In every condition, the returned height is:

```java
Math.max(left.height, right.height) + 1
```

---

## Why Does This Approach Work?

At every node, we compare the heights of its left and right subtrees.

**Case 1: Equal heights**

The deepest leaves exist on both sides. Therefore, the current node is their LCA.

**Case 2: Left side is deeper**

All deepest leaves must be inside the left subtree. Their LCA is already calculated by the left recursive call.

**Case 3: Right side is deeper**

All deepest leaves must be inside the right subtree. Their LCA is already calculated by the right recursive call.

So, every node can calculate its answer using only the results returned by its children.

---

## Complexity Analysis

Let n = number of nodes and h = height of the tree.

**Time Complexity: O(n)**

- Every node is visited exactly once.
- Each node performs constant-time comparisons and operations.

**Auxiliary Space: O(h)**

- Recursive call stack depends on the height of the tree.
- Balanced tree: O(log n).
- Skewed tree: O(n).

---

## Important Interview Points

1. We use Postorder DFS because we need the left and right subtree information before processing the current node.
2. Pair is used because we need to return both height and LCA.
3. Equal heights mean the current node becomes the LCA.
4. Greater left height means carry forward the left LCA.
5. Greater right height means carry forward the right LCA.
6. We do not need to separately collect all deepest leaves.

## Key Takeaway

**One recursive call returns two answers:**

- Height tells us where the deepest leaves are.
- Node tells us the LCA of those deepest leaves.

This is a useful Tree DP pattern: return multiple pieces of information from each subtree and combine them at the parent.
