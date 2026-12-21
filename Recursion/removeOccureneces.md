
# Remove All Occurrences of a Character

## 1. Problem Statement

Given a string `s` and a character `c`, remove all occurrences of the given character from the string.

### Examples

**Example 1:**
```text
Input:  s = "geeksforgeeks", c = 'e'
Output: "gksforgks"
```

**Example 2:**
```text
Input:  s = "geeksforgeeks", c = 'g'
Output: "eeksforeeks"
```

---

## 2. Pattern

**Pattern:** Recursion + String Processing

**Approach:** Traverse the string recursively. If the current character is not equal to `c`, append it to a new StringBuilder.

**Optimized Pattern:** Two Pointers (In-Place Modification)

---

## 3. My Initial Approach

### Intuition

1. Traverse the string character by character.
2. Check whether the current character is equal to `c`.
3. If it is equal, skip it.
4. Otherwise, append it to a new StringBuilder.
5. Once the complete string is traversed, replace the original string with the new string.

### My Code

```java
class Solution {
    public void removeCharacter(StringBuilder s, char c) {
        remove(s, c, 0, new StringBuilder());
    }

    public void remove(StringBuilder s, char c, int i, StringBuilder snew) {

        if (i == s.length()) {
            s.setLength(0);
            s.append(snew);
            return;
        }

        if (s.charAt(i) != c) {
            snew.append(s.charAt(i));
        }

        remove(s, c, i + 1, snew);
    }
}
```

### Explanation

- `s`: Original string.
- `c`: Character that needs to be removed.
- `i`: Current index.
- `snew`: Stores characters that are not equal to `c`.

**Base Case:**

```java
if (i == s.length()) {
    s.setLength(0);
    s.append(snew);
    return;
}
```

When all characters are processed, clear the original StringBuilder and copy the new string into it.

**Recursive Case:**

```java
if (s.charAt(i) != c) {
    snew.append(s.charAt(i));
}

remove(s, c, i + 1, snew);
```

If the current character is not equal to `c`, append it. Then recursively process the next index.

---

## 4. Dry Run – My Approach

**Input:**

```text
s = "geeksforgeeks"
c = 'e'
```

Initially:

```text
i = 0
snew = ""
```

| Index | Character | Condition | Action | snew |
|---|---|---|---|---|
| 0 | g | g != e | Append g | g |
| 1 | e | e == e | Skip | g |
| 2 | e | e == e | Skip | g |
| 3 | k | k != e | Append k | gk |
| 4 | s | s != e | Append s | gks |
| 5 | f | f != e | Append f | gksf |
| 6 | o | o != e | Append o | gksfo |
| 7 | r | r != e | Append r | gksfor |
| 8 | g | g != e | Append g | gksforg |
| 9 | e | e == e | Skip | gksforg |
| 10 | e | e == e | Skip | gksforg |
| 11 | k | k != e | Append k | gksforgk |
| 12 | s | s != e | Append s | gksforgks |

After processing all characters:

```text
i = 13
s.length() = 13
```

Base case executes:

```java
s.setLength(0);
s.append(snew);
```

**Final Output:**

```text
"gksforgks"
```

---

## 5. Complexity Analysis – My Approach

Let `n` be the length of the string.

**Time Complexity: O(n)**

- Every character is visited exactly once.
- Appending characters takes amortized O(1) time.
- Copying the result back takes O(n) time.

**Space Complexity: O(n)**

- New StringBuilder requires O(n) space.
- Recursive call stack requires O(n) space.

Total auxiliary space: O(n).

---

## 6. Optimized Approach – Two Pointers

### Intuition

Instead of creating a new StringBuilder, we can modify the original StringBuilder itself.

Use two pointers:

- `read`: Reads every character.
- `write`: Keeps track of the position where the next valid character should be placed.

If the character is not equal to `c`, copy it to the `write` position and increment `write`.

After processing all characters, reduce the length of the StringBuilder using `setLength(write)`.

### Optimized Code

```java
class Solution {
    public void removeCharacter(StringBuilder s, char c) {

        int write = 0;

        for (int read = 0; read < s.length(); read++) {

            if (s.charAt(read) != c) {
                s.setCharAt(write, s.charAt(read));
                write++;
            }
        }

        s.setLength(write);
    }
}
```

---

## 7. Dry Run – Optimized Approach

**Input:**

```text
s = "geeksforgeeks"
c = 'e'
```

Initially:

```text
read = 0
write = 0
```

| read | Character | Action | write after action |
|---|---|---|---|
| 0 | g | Write g at index 0 | 1 |
| 1 | e | Skip | 1 |
| 2 | e | Skip | 1 |
| 3 | k | Write k at index 1 | 2 |
| 4 | s | Write s at index 2 | 3 |
| 5 | f | Write f at index 3 | 4 |
| 6 | o | Write o at index 4 | 5 |
| 7 | r | Write r at index 5 | 6 |
| 8 | g | Write g at index 6 | 7 |
| 9 | e | Skip | 7 |
| 10 | e | Skip | 7 |
| 11 | k | Write k at index 7 | 8 |
| 12 | s | Write s at index 8 | 9 |

After the loop:

```java
s.setLength(write);
```

Therefore:

```text
s.setLength(9);
```

**Final Output:**

```text
"gksforgks"
```

---

## 8. Complexity Comparison

| Approach | Time Complexity | Space Complexity |
|---|---|---|
| Recursive + New StringBuilder | O(n) | O(n) |
| Two Pointers (In-Place) | O(n) | O(1) |

The optimized approach avoids:
- Creating an additional StringBuilder.
- Recursive function calls.
- Extra O(n) auxiliary space.

---

## 9. Edge Cases

| Input | Character | Output |
|---|---|---|
| "geeksforgeeks" | 'e' | "gksforgks" |
| "aaaa" | 'a' | "" |
| "abc" | 'x' | "abc" |
| "a" | 'a' | "" |
| "" | 'a' | "" |
| "aabbcc" | 'b' | "aacc" |

---

## 10. Important Revision Notes

1. This is a string traversal and filtering problem.
2. Recursion processes one character at a time.
3. Always check the base case before accessing the current index.
4. Use `StringBuilder` for efficient string modification.
5. Two pointers can optimize the solution by modifying the original string.
6. `read` processes every character, while `write` tracks the next valid position.
7. `setLength(write)` removes the unwanted characters remaining at the end.

### Key Takeaway

Keep only those characters that are not equal to the character we want to remove.

**Remember:** Read every character, write only valid characters.
