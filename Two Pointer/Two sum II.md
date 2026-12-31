
# Two Sum II – Input Array Is Sorted — LeetCode 167

## Problem

You are given a **1-indexed sorted array** `numbers` and an integer `target`.

Find two numbers whose sum equals the target.

Return their 1-based indices.

Conditions:
- Exactly one solution exists.
- You cannot use the same element twice.
- Use only constant extra space.

## Pattern

- Two Pointers
- Sorted Array
- Opposite Direction Traversal

## 1. Key Concept

Since the array is already sorted, we can use two pointers.

- `left` starts from the beginning.
- `right` starts from the end.
- Calculate the sum of both elements.
- Move one pointer depending on the sum.

```text
left →                  ← right
[2, 7, 11, 15]
```

## 2. Java Solution

```java
class Solution {
    public int[] twoSum(int[] numbers, int target) {
        int left = 0;
        int right = numbers.length - 1;

        while(left < right) {
            int sum = numbers[left] + numbers[right];

            if(sum == target) {
                return new int[]{left + 1, right + 1};
            }
            else if(sum < target) {
                left++;
            }
            else {
                right--;
            }
        }

        return new int[]{-1, -1};
    }
}
```

## 3. Code Explanation

### Step 1: Initialize two pointers

```java
int left = 0;
int right = numbers.length - 1;
```

- `left` points to the first element.
- `right` points to the last element.

### Step 2: Iterate while pointers don't cross

```java
while(left < right)
```

We need two different elements, so both pointers cannot point to the same index.

### Step 3: Calculate the sum

```java
int sum = numbers[left] + numbers[right];
```

Calculate the sum of the elements at both pointers.

### Step 4: Compare with target

**Case 1: Sum equals target**

```java
if(sum == target) {
    return new int[]{left + 1, right + 1};
}
```

We found the answer.

Why `+1`?

Java arrays use 0-based indexing, but the problem requires 1-based indices.

**Case 2: Sum is smaller than target**

```java
else if(sum < target) {
    left++;
}
```

We need a bigger sum.

Since the array is sorted, moving `left` forward gives us a greater or equal value.

**Case 3: Sum is greater than target**

```java
else {
    right--;
}
```

We need a smaller sum.

Moving `right` backward gives us a smaller or equal value.

## 4. Dry Run

```text
numbers = [2, 7, 11, 15]
target = 9
```

### Initial State

```text
left = 0
right = 3

[2, 7, 11, 15]
 ↑           ↑
left        right
```

### Iteration 1

```text
sum = 2 + 15 = 17
```

`17 > 9`

Move `right--`.

```text
[2, 7, 11, 15]
 ↑       ↑
left    right
```

### Iteration 2

```text
sum = 2 + 11 = 13
```

`13 > 9`

Move `right--`.

```text
[2, 7, 11, 15]
 ↑  ↑
left right
```

### Iteration 3

```text
sum = 2 + 7 = 9
```

`9 == target`

Target found!

Return:

```java
new int[]{left + 1, right + 1}
```

Final Answer:

```text
[1, 2]
```

## 5. Why Does the Two-Pointer Approach Work?

This is the most important concept.

The array is sorted in non-decreasing order.

### When sum < target

We need a bigger sum.

Moving `left` forward can increase the sum.

We don't need to move `right` because moving it backward would make the sum even smaller.

### When sum > target

We need a smaller sum.

Moving `right` backward can decrease the sum.

We don't need to move `left` because moving it forward would make the sum even bigger.

This allows us to eliminate one pointer position in every iteration without missing a valid pair.

## 6. Complexity Analysis

Let `n` be the length of the array.

| Complexity | Value | Reason |
|---|---|---|
| Time | O(n) | Each pointer moves at most n times |
| Auxiliary Space | O(1) | Only constant extra variables are used |

**Optimal:** O(n) time and O(1) auxiliary space.

## 7. Comparison of Approaches

| Approach | Time | Extra Space | Requirement |
|---|---|---|---|
| Brute Force | O(n²) | O(1) | Any array |
| HashMap | O(n) | O(n) | Any array |
| Two Pointers | O(n) | O(1) | Sorted array |
| Binary Search | O(n log n) | O(1) | Sorted array |

## 8. Important Interview Points

1. Check whether the array is sorted.
2. For a sorted array, consider the two-pointer approach.
3. Start one pointer at the beginning and another at the end.
4. If sum is smaller, move `left`.
5. If sum is greater, move `right`.
6. Use `left + 1` and `right + 1` because the answer requires 1-based indices.
7. Use `left < right` to avoid using the same element twice.

## 9. Pattern to Remember

**Two Pointers – Opposite Direction**

Useful for:
- Two Sum in a sorted array.
- Pair with a given target.
- Finding pairs with minimum or maximum sum.
- Container With Most Water.
- 3Sum (after sorting and fixing one element).

**Key idea:** In a sorted array, use the relationship between the current sum and target to decide which pointer to move.
