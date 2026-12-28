
# Sum Root to Leaf Numbers — LeetCode 129

## Problem

You are given the root of a binary tree containing digits from `0` to `9`.

Each root-to-leaf path represents a number.

Return the sum of all root-to-leaf numbers.

Example:

```text
        1
       / \
      2   3
```

Root-to-leaf paths:

- `1 → 2` = 12
- `1 → 3` = 13

Answer = `12 + 13 = 25`

## Pattern

- Binary Tree
- DFS (Depth First Search)
- Recursion
- Passing State Through Recursion

## 1. Key Concept

We need to build a number while traversing from the root to each leaf.

The most important line:

```java
sum = (sum * 10) + root.val;
```

It appends the current node's digit to the existing number.

Example:

| Node | Calculation | Number |
|---|---|---:|
| 1 | 0 * 10 + 1 | 1 |
| 2 | 1 * 10 + 2 | 12 |
| 3 | 12 * 10 + 3 | 123 |

## 2. Java Solution

```java
class Solution {
    int ans = 0;

    public int sumNumbers(TreeNode root) {
        if(root == null) return 0;

        sum(root, 0);
        return ans;
    }

    public void sum(TreeNode root, int sum) {
        if(root == null) return;

        sum = (sum * 10) + root.val;

        if(root.left == null && root.right == null) {
            ans += sum;
            return;
        }

        sum(root.left, sum);
        sum(root.right, sum);
    }
}
```

## 3. Code Explanation

### Step 1: Initialize the answer

```java
int ans = 0;
```

Stores the total sum of all root-to-leaf numbers.

### Step 2: Start DFS

```java
sum(root, 0);
```

Initially, the number is `0` because no node has been visited yet.

### Step 3: Build the number

```java
sum = (sum * 10) + root.val;
```

Append the current node's digit to the number.

For example:

```text
Previous sum = 12
Current node = 5

New sum = 12 * 10 + 5
        = 125
```

### Step 4: Check whether the current node is a leaf

```java
if(root.left == null && root.right == null) {
    ans += sum;
    return;
}
```

A leaf node has no left or right child.

When we reach a leaf:
- The root-to-leaf number is complete.
- Add that number to `ans`.
- Return because this path is complete.

### Step 5: Explore both subtrees

```java
sum(root.left, sum);
sum(root.right, sum);
```

Recursively explore the left and right paths.

**Important:** Java passes primitive `int` arguments by value. Each recursive call gets its own copy of `sum`.

Therefore, changes in the left subtree do not affect the right subtree.

## 4. Dry Run

Consider this tree:

```text
          1
         / \
        2   3
       / \   \
      4   5   6
```

Root-to-leaf paths:

- `1 → 2 → 4` = 124
- `1 → 2 → 5` = 125
- `1 → 3 → 6` = 136

### DFS Execution

**Path 1: 1 → 2 → 4**

```text
Node 1: sum = 0 * 10 + 1 = 1
Node 2: sum = 1 * 10 + 2 = 12
Node 4: sum = 12 * 10 + 4 = 124
```

Node 4 is a leaf.

```text
ans = 124
```

**Path 2: 1 → 2 → 5**

```text
Node 1: sum = 1
Node 2: sum = 12
Node 5: sum = 12 * 10 + 5 = 125
```

Node 5 is a leaf.

```text
ans = 124 + 125 = 249
```

**Path 3: 1 → 3 → 6**

```text
Node 1: sum = 1
Node 3: sum = 1 * 10 + 3 = 13
Node 6: sum = 13 * 10 + 6 = 136
```

Node 6 is a leaf.

```text
ans = 249 + 136 = 385
```

### Final Answer

```text
124 + 125 + 136 = 385
```

## 5. Complexity Analysis

Let `n` be the number of nodes and `h` be the height of the tree.

| Complexity | Value | Reason |
|---|---|---|
| Time | O(n) | Every node is visited once |
| Auxiliary Space | O(h) | Recursive call stack |

- Balanced tree: O(log n) recursion space.
- Skewed tree: O(n) recursion space.

## 6. Important Interview Points

1. A root-to-leaf path represents a number.
2. Multiply the previous number by 10 and add the current digit.
3. Add the number to the answer only when a leaf is reached.
4. Explore both left and right subtrees.
5. Passing `sum` as a parameter avoids maintaining a separate path list.
6. Each recursive call gets its own copy of the integer parameter.

## 7. Pattern to Remember

**DFS + Passing State Through Recursion**

This pattern is useful when a problem asks you to:

- Calculate root-to-leaf path sums.
- Build numbers from root-to-leaf paths.
- Find maximum or minimum path values.
- Check whether a particular root-to-leaf path exists.

**Key idea:** Carry the required information (here, the number formed so far) as a parameter during DFS.
