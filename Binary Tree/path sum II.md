
# Path Sum II — LeetCode 113

## Problem

Given the root of a binary tree and an integer `targetSum`, return all root-to-leaf paths where the sum of node values equals `targetSum`.

Each path should contain node values, not node references.

A leaf is a node with no children.

## Pattern

- Binary Tree
- DFS (Depth First Search)
- Recursion
- Backtracking

## 1. Key Concept

We need to find all root-to-leaf paths whose sum equals the target.

We use two variables:

- `sum`: Stores the sum of the current path.
- `temp`: Stores the nodes of the current path.

Whenever we reach a leaf:
1. Check whether `sum == targetSum`.
2. If true, store a copy of `temp`.
3. Remove the last node while backtracking.

## 2. Java Solution

```java
class Solution {
    List<List<Integer>> list = new ArrayList<>();

    public List<List<Integer>> pathSum(TreeNode root, int targetSum) {
        List<Integer> temp = new ArrayList<>();

        func(root, targetSum, temp, 0);

        return list;
    }

    public void func(TreeNode root, int targetSum,
                     List<Integer> temp, int sum) {

        if(root == null) return;

        sum += root.val;
        temp.add(root.val);

        if(root.left == null && root.right == null) {
            if(sum == targetSum) {
                list.add(new ArrayList<>(temp));
            }

            temp.remove(temp.size() - 1);
            return;
        }

        func(root.left, targetSum, temp, sum);
        func(root.right, targetSum, temp, sum);

        temp.remove(temp.size() - 1);
    }
}
```

## 3. Code Explanation

### Step 1: Initialize the lists

```java
List<List<Integer>> list = new ArrayList<>();
List<Integer> temp = new ArrayList<>();
```

- `list` stores all valid root-to-leaf paths.
- `temp` stores the current path.

### Step 2: Start DFS

```java
func(root, targetSum, temp, 0);
```

Initially, the path sum is `0`.

### Step 3: Handle null nodes

```java
if(root == null) return;
```

If the current node doesn't exist, stop that recursive call.

### Step 4: Update sum and path

```java
sum += root.val;
temp.add(root.val);
```

For every visited node:

- Add its value to `sum`.
- Add its value to `temp`.

Example:

```text
5 → 4 → 11

sum = 5 + 4 + 11 = 20

temp = [5, 4, 11]
```

### Step 5: Check whether it is a leaf

```java
if(root.left == null && root.right == null)
```

A leaf node has no left or right child.

Check whether the current path sum matches the target:

```java
if(sum == targetSum) {
    list.add(new ArrayList<>(temp));
}
```

If the sum matches, store a copy of the current path.

**Why `new ArrayList<>(temp)`?**

Because `temp` is reused during recursion and backtracking.

If we write:

```java
list.add(temp);
```

we store the same list reference. Later modifications to `temp` can affect the previously stored paths.

Creating a new list preserves the current path.

### Step 6: Backtracking at a leaf

```java
temp.remove(temp.size() - 1);
return;
```

After processing a leaf, remove its value from `temp`.

Example:

```text
Before:
temp = [5, 4, 11, 7]

After removing 7:
temp = [5, 4, 11]
```

Now the recursion can explore another branch.

### Step 7: Explore left and right subtrees

```java
func(root.left, targetSum, temp, sum);
func(root.right, targetSum, temp, sum);
```

Explore both children recursively.

### Step 8: Backtrack at an internal node

```java
temp.remove(temp.size() - 1);
```

After exploring both children, remove the current node from the path.

This restores the path to its previous state.

## 4. Dry Run

Consider this tree:

```text
          5
         / \
        4   8
       /   / \
      11  13  4
     /  \     / \
    7    2   5   1
```

Target sum = `22`

Valid paths:

```text
5 → 4 → 11 → 2 = 22

5 → 8 → 4 → 5 = 22
```

Expected output:

```java
[
    [5, 4, 11, 2],
    [5, 8, 4, 5]
]
```

### Execution of the first valid path

```text
Visit 5:
sum = 5
temp = [5]

Visit 4:
sum = 9
temp = [5, 4]

Visit 11:
sum = 20
temp = [5, 4, 11]

Visit 7:
sum = 27
temp = [5, 4, 11, 7]
```

Node 7 is a leaf, but sum is not 22.

Backtrack:

```text
temp = [5, 4, 11]
```

Now visit node 2:

```text
sum = 20 + 2 = 22
temp = [5, 4, 11, 2]
```

Node 2 is a leaf and sum matches the target.

Store:

```java
list.add(new ArrayList<>(temp));
```

Backtrack by removing node 2.

### Important: Why don't we restore sum?

Because `sum` is an `int`, and Java passes primitive values by value.

Every recursive call receives its own copy of `sum`.

However, `temp` is a list object shared by recursive calls, so we must manually remove elements while backtracking.

## 5. Backtracking Flow

```text
          5
         / \
        4   8
       / 
      11
     /  \
    7    2
```

```text
Visit 5
  temp = [5]

  Visit 4
    temp = [5, 4]

    Visit 11
      temp = [5, 4, 11]

      Visit 7
        temp = [5, 4, 11, 7]
      Remove 7
        temp = [5, 4, 11]

      Visit 2
        temp = [5, 4, 11, 2]
      Remove 2
        temp = [5, 4, 11]

    Remove 11
      temp = [5, 4]

  Remove 4
    temp = [5]
```

The path is restored after every subtree is explored.

## 6. Complexity Analysis

Let `n` be the number of nodes, `h` be the height of the tree, and `k` be the number of valid paths.

| Complexity | Value | Reason |
|---|---|---|
| Time | O(n × h) | Traversal plus copying valid paths |
| Auxiliary Space | O(h) | Recursion stack and current path |
| Output Space | O(k × h) | Storing k valid paths |

- Balanced tree: recursion space O(log n).
- Skewed tree: recursion space O(n).
- In the worst case, output storage can be O(n × h).

## 7. Small Improvement

Instead of declaring `list` as a class-level variable:

```java
List<List<Integer>> list = new ArrayList<>();
```

You can initialize it inside `pathSum()`.

This prevents old results from remaining if the same `Solution` object is used for multiple calls.

Pass `list` as an additional argument to `func()`.

## 8. Important Interview Points

1. Use DFS to explore every root-to-leaf path.
2. Use `sum` to maintain the current path sum.
3. Use `temp` to maintain the current path.
4. Check the target sum only at leaf nodes.
5. Store `new ArrayList<>(temp)`, not `temp`.
6. Backtracking removes the last visited node after exploring its subtree.
7. Primitive variables like `int sum` are passed by value, while lists are shared references.

## 9. Pattern to Remember

**DFS + Backtracking + Path Tracking**

This pattern is useful when problems ask you to:

- Find all root-to-leaf paths.
- Find paths with a given sum.
- Generate all valid paths.
- Explore all possible combinations in a tree.

**Key idea:** Add the current node, explore its children, and remove the current node while backtracking.
