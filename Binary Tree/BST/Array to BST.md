
# Convert Sorted Array to Height Balanced BST

**Platform:** GeeksforGeeks

**Problem Link:** https://www.geeksforgeeks.org/problems/array-to-bst4443/1

## 1. Problem

Given a sorted array, convert it into a Height Balanced Binary Search Tree (BST).

A height-balanced BST is a binary tree in which the heights of the left and right subtrees of every node differ by at most 1.

Example:

Input:
arr = [1, 2, 3, 4, 5, 6, 7]

Output:

              4
            /   \
           2     6
          / \   / \
         1   3 5   7

## 2. Pattern

Recursion + Divide and Conquer + Binary Search

## 3. Intuition

We are given a sorted array.

To construct a height-balanced BST, we select the middle element as the root.

Why?

Because:
- All elements smaller than the middle element go to the left subtree.
- All elements greater than the middle element go to the right subtree.
- Choosing the middle keeps both subtrees approximately equal in size.

We repeat the same process recursively for the left and right portions.

## 4. Algorithm

1. Start with the complete array.
2. Calculate the middle index.
3. Create a new node using arr[mid].
4. Recursively construct the left subtree using:
   - start to mid - 1
5. Recursively construct the right subtree using:
   - mid + 1 to end
6. Return the root.

Base Case:
- If start > end, return null.

## 5. Code (My Approach)

class Solution {
    public Node sortedArrayToBST(int[] arr) {
        return func(arr, 0, arr.length - 1);
    }

    public Node func(int[] arr, int start, int end) {

        // Base case
        if (start > end) {
            return null;
        }

        // Find middle element
        int mid = start + (end - start) / 2;

        // Create root
        Node root = new Node(arr[mid]);

        // Construct left subtree
        root.left = func(arr, start, mid - 1);

        // Construct right subtree
        root.right = func(arr, mid + 1, end);

        return root;
    }
}

## 6. Dry Run

Input:

arr = [1, 2, 3, 4, 5, 6, 7]

Initial call:

func(arr, 0, 6)

### Step 1: Find Root

start = 0
end = 6

mid = 0 + (6 - 0) / 2
mid = 3

root = 4

Now:

             4

### Step 2: Construct Left Subtree

Call:

func(arr, 0, 2)

mid = 1

root = 2

Tree:

             4
            /
           2

### Step 3: Construct Right Subtree

Call:

func(arr, 4, 6)

mid = 5

root = 6

Tree:

             4
            / \
           2   6

### Step 4: Construct Remaining Nodes

For node 2:

Left:
func(arr, 0, 0)

Creates node 1.

Right:
func(arr, 2, 2)

Creates node 3.

For node 6:

Left:
func(arr, 4, 4)

Creates node 5.

Right:
func(arr, 6, 6)

Creates node 7.

Final BST:

              4
            /   \
           2     6
          / \   / \
         1   3 5   7

## 7. Understanding the Recursive Calls

root.left = func(arr, start, mid - 1);

This constructs the left subtree using elements smaller than the root.

root.right = func(arr, mid + 1, end);

This constructs the right subtree using elements greater than the root.

Each recursive call returns a node, which is connected to the current root.

## 8. Why do we use start > end?

if (start > end) {
    return null;
}

When there are no elements left in the current range, we return null.

This tells the parent node that there is no child on that side.

For example:

func(arr, 0, -1)

Since start > end, it returns null.

## 9. Why do we calculate mid like this?

int mid = start + (end - start) / 2;

This calculates the middle index.

It is preferred over:

int mid = (start + end) / 2;

because start + end could overflow for very large integer indices.

## 10. Complexity Analysis

Let n = number of elements.

Time Complexity: O(n)

Every array element is processed exactly once to create one tree node.

Auxiliary Space: O(log n)

The recursion depth is O(log n) because the array is divided approximately in half at every step.

Output Space: O(n)

The resulting BST contains n nodes.

## 11. Important Revision Points

- The input array is already sorted.
- Always select the middle element as the root.
- Left subtree contains smaller elements.
- Right subtree contains larger elements.
- Recursively divide the array into two halves.
- Base case: start > end.
- Every element becomes exactly one tree node.
- Time Complexity: O(n).
- Auxiliary Space: O(log n) for a balanced tree.

## 12. Interview Explanation

"We use recursion and divide and conquer. Since the array is sorted, we select the middle element as the root. All elements before the middle belong to the left subtree, and all elements after the middle belong to the right subtree. We recursively apply the same process to both halves. By repeatedly choosing the middle element, we ensure that the resulting BST is height-balanced."
