
# Backspace String Compare — LeetCode 844

## 1. Problem

Given two strings `s` and `t`, determine whether they are equal after applying all backspace operations.

- `#` represents a backspace.
- A backspace on an empty string does nothing.
- Return `true` if both processed strings are equal; otherwise, return `false`.

Example:

```text
s = "ab#c"
t = "ad#c"

After backspaces:

s = "ac"
t = "ac"

Output = true
```

## 2. Pattern

- Two Pointers
- Backward Traversal
- In-place Logical Processing

## 3. Approach: Two Pointers (Without Extra Space)

Instead of actually removing characters from both strings, we traverse them from right to left.

Why right to left?

When we encounter `#`, it deletes the character immediately before it. Traversing backward allows us to count how many characters must be skipped.

### Steps

1. Initialize two pointers:
   - `i = s.length() - 1`
   - `j = t.length() - 1`
2. Use a counter `back` to track pending backspaces.
3. If we encounter `#`, increment `back`.
4. If `back > 0` and we encounter a normal character, skip it and decrement `back`.
5. Repeat this process until we reach a valid character or the beginning of the string.
6. Compare the valid characters from both strings.
7. If they are equal, move both pointers backward.
8. If they are different, return `false`.
9. If both pointers are exhausted, return `true`.

## 4. Java Code

```java
class Solution {
    public boolean backspaceCompare(String s, String t) {

        int i = s.length() - 1;
        int j = t.length() - 1;

        while (true) {

            int back = 0;

            while (i >= 0 && (s.charAt(i) == '#' || back > 0)) {

                if (s.charAt(i) == '#') {
                    back++;
                } else {
                    back--;
                }

                i--;
            }

            back = 0;

            while (j >= 0 && (t.charAt(j) == '#' || back > 0)) {

                if (t.charAt(j) == '#') {
                    back++;
                } else {
                    back--;
                }

                j--;
            }

            if (i >= 0 && j >= 0 &&
                s.charAt(i) == t.charAt(j)) {

                i--;
                j--;

            } else {
                break;
            }
        }

        return i < 0 && j < 0;
    }
}
```

## 5. Understanding the Important Logic

### A. Why do we use `back`?

```java
int back = 0;
```

It counts how many normal characters must be skipped because of backspaces.

Example:

```text
s = "abc##"
```

Traverse backward:

| Character | back | Action |
|---|---:|---|
| `#` | 1 | Increase back |
| `#` | 2 | Increase back |
| `c` | 1 | Skip character |
| `b` | 0 | Skip character |
| `a` | 0 | Valid character |

The resulting string is:

```text
"a"
```

### B. Why this while condition?

```java
while (i >= 0 && (s.charAt(i) == '#' || back > 0))
```

We continue processing while:

- The current character is `#`, or
- There are pending backspaces that must delete normal characters.

If neither condition is true, we have found a valid character.

### C. Why increment and decrement?

```java
if (s.charAt(i) == '#') {
    back++;
} else {
    back--;
}
```

- `#` means one character must be deleted, so increment `back`.
- A normal character gets deleted when `back > 0`, so decrement `back`.

### D. Why compare only after processing backspaces?

```java
if (i >= 0 && j >= 0 &&
    s.charAt(i) == t.charAt(j))
```

At this point, both pointers refer to valid characters that would remain after all applicable backspaces.

If they match, move both pointers backward.

If they don't match, the final strings cannot be equal.

## 6. Dry Run

Input:

```text
s = "ab#c"
t = "ad#c"
```

Initial pointers:

```text
i = 3 → c
j = 3 → c
```

### Iteration 1

Both characters are `c`.

```text
s.charAt(i) = c
t.charAt(j) = c
```

They match.

Move both pointers:

```text
i = 2
j = 2
```

### Iteration 2

Now both characters are `#`.

For `s`:

```text
back = 1
i = 1
```

The character at index 1 is `b`.

Since `back > 0`, skip it:

```text
back = 0
i = 0
```

Now `a` is a valid character.

For `t`:

```text
back = 1
j = 1
```

The character at index 1 is `d`.

Skip it:

```text
back = 0
j = 0
```

Now `a` is a valid character.

Both valid characters match:

```text
a == a
```

Move both pointers:

```text
i = -1
j = -1
```

Both strings are exhausted.

Output:

```text
true
```

## 7. Important Edge Cases

| Input | Output | Reason |
|---|---|---|
| `"ab#c"`, `"ad#c"` | `true` | Both become `"ac"` |
| `"ab##"`, `"c#d#"` | `true` | Both become empty |
| `"a#c"`, `"b"` | `false` | They become `"c"` and `"b"` |
| `"a##c"`, `"#a#c"` | `true` | Both become `"c"` |
| `"###"`, `""` | `true` | Both become empty |

## 8. Complexity Analysis

Let `n` be the length of `s` and `m` be the length of `t`.

**Time Complexity: O(n + m)**

Each pointer moves only backward. Every character is processed at most once.

**Auxiliary Space: O(1)**

We use only pointers and a backspace counter. No extra strings or data structures are created.

## 9. Important Interview Takeaways

1. We don't need to construct the final strings.
2. Traversing backward helps process backspaces efficiently.
3. Maintain a counter for pending backspaces.
4. Skip deleted characters before comparing valid characters.
5. Each pointer moves only in one direction.
6. This approach achieves O(n + m) time and O(1) auxiliary space.

## 10. Remember

**Backspace String Compare = Two Pointers + Backward Traversal + Backspace Counter**

Time Complexity: **O(n + m)**

Auxiliary Space: **O(1)**
