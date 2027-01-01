
# Count Triplets With Sum Smaller Than Target

**GeeksforGeeks**

## 1. Problem

Given an array of distinct integers `arr[]` and an integer `sum`, count the number of unique triplets whose total is strictly less than `sum`.

A triplet is identified by its three elements, so different permutations of the same elements are counted only once.

## 2. Pattern

- Sorting
- Two Pointers
- Counting Valid Pairs

## 3. Approach

We use Sorting + Two Pointers to reduce the brute-force O(n³) approach to O(n²).

### Steps

1. Sort the array.
2. Fix one element using the outer loop (`i`).
3. Initialize two pointers:
   - `l = i + 1`
   - `r = n - 1`
4. Calculate the sum of three elements.
5. If the sum is smaller than the target:
   - All pairs between `l` and `r` are valid with the fixed element.
   - Add `r - l` to the count.
   - Move `l` forward.
6. Otherwise:
   - Move `r` backward.

## 4. Java Code

```java id="v4pw8x"
class Solution {
    int countTriplets(int sum, int arr[]) {

        int n = arr.length;
        int count = 0;

        Arrays.sort(arr);

        for (int i = 0; i < n - 2; i++) {

            int l = i + 1;
            int r = n - 1;

            while (l < r) {

                int new_sum = arr[i] + arr[l] + arr[r];

                if (new_sum < sum) {

                    count += r - l;

                    l++;

                } else {

                    r--;
                }
            }
        }

        return count;
    }
}
```

## 5. Understanding the Important Condition

```java
if (new_sum < sum) {
    count += r - l;
    l++;
}
```

This is the most important optimization in this problem.

### Why do we add r - l?

Consider:

```text
arr = [1, 2, 3, 4, 5]
sum = 8
```

After sorting:

```text
[1, 2, 3, 4, 5]
```

Fix the first element:

```text
i = 0 → arr[i] = 1
l = 1 → arr[l] = 2
r = 4 → arr[r] = 5
```

Current sum:

```text
1 + 2 + 5 = 8
```

Since the condition is strictly less than 8, this triplet is not valid.

Move `r` backward:

```text
r = 3 → arr[r] = 4
```

Now:

```text
1 + 2 + 4 = 7
```

This is valid.

Because the array is sorted, all elements between `l` and `r` will also form valid triplets with the fixed `i` and `l`.

Valid triplets:

```text
[1, 2, 3]
[1, 2, 4]
```

Therefore:

```java
count += r - l;
```

Here:

```text
count += 3 - 1
count += 2
```

Instead of checking every pair individually, we count them together.

## 6. Dry Run

Input:

```text
arr = [1, 2, 3, 4, 5]
sum = 8
```

| i | l | r | Triplet sum | Action | Count |
|---:|---:|---:|---:|---|---:|
| 0 | 1 | 4 | 8 | r-- | 0 |
| 0 | 1 | 3 | 7 | count += 2, l++ | 2 |
| 0 | 2 | 3 | 8 | r-- | 2 |
| 1 | 2 | 4 | 9 | r-- | 2 |
| 1 | 2 | 3 | 9 | r-- | 2 |

Final output:

```text
2
```

Valid triplets:

```text
[1, 2, 3]
[1, 2, 4]
```

## 7. Why Do We Move the Pointers?

| Condition | Action | Reason |
|---|---|---|
| `new_sum < sum` | `count += r - l`, then `l++` | All pairs from `l+1` to `r` are valid |
| `new_sum >= sum` | `r--` | Current largest element is too large |

### Important Concept

If the current sum is smaller than the target, every pair formed by:

```text
arr[l] + arr[l+1]
arr[l] + arr[l+2]
...
arr[l] + arr[r]
```

will also be valid because the array is sorted.

That is why we can add `r - l` directly.

## 8. Complexity Analysis

Let `n` be the length of the array.

| Operation | Complexity |
|---|---|
| Sorting | O(n log n) |
| Outer loop | O(n) |
| Two-pointer traversal | O(n) per iteration |
| Overall | O(n²) |

**Time Complexity:** O(n²)

**Auxiliary Space:** O(1), excluding sorting implementation details.

## 9. Important Interview Takeaways

1. Sort the array before using two pointers.
2. Fix one element and use two pointers for the remaining two.
3. If the sum is smaller than the target, count all valid pairs using `r - l`.
4. If the sum is greater than or equal to the target, move `r` backward.
5. The condition is strictly less than (`<`), not less than or equal to (`<=`).
6. Since the array contains distinct integers, duplicate handling is not required.
7. This approach avoids checking every triplet individually.

## 10. Remember

**Count Triplets With Smaller Sum = Sorting + Fix One Element + Two Pointers + Count r - l**

Brute Force: O(n³)

Optimized: **O(n²)**
