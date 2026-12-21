
# Check Whether a String Is a Palindrome

## 1. Problem Statement

Given a string `s`, check whether it is a palindrome.

A string is considered a palindrome if it reads the same forwards and backwards.

### Examples

**Example 1:**
```text
Input:  s = "madam"
Output: true
Explanation: "madam" reads the same forwards and backwards.
```

**Example 2:**
```text
Input:  s = "hello"
Output: false
Explanation: "hello" and "olleh" are different.
```

**Example 3:**
```text
Input:  s = "racecar"
Output: true
```

---

## 2. Pattern

**Pattern:** Recursion + Two Pointers

**Approach:** Compare the first and last characters. If they are equal, move both pointers towards the middle. If they are different, return false.

---

## 3. My Initial Approach

### Intuition

We can check whether a string is a palindrome using two pointers.

- `l` starts from index 0.
- `r` starts from the last index.
- Compare `s.charAt(l)` and `s.charAt(r)`.
- If both characters are equal, move `l` forward and `r` backward.
- If they are different, return false.
- If both pointers meet or cross each other, the string is a palindrome.

### Mistakes in My Code

**1. Incorrect function parameters**

You called:

```java
return checkPalindrome(s, l, r);
```

But your function declaration is:

```java
boolean checkPalindrome(String s, int l)
```

You need to pass both `l` and `r`.

**2. Using `arr` instead of `s`**

You declared a string `s`, but inside the recursive function you used `arr`.

Use:

```java
s.charAt(l)
```

**3. Incorrect base condition**

You wrote:

```java
if (l >= arr.length) return true;
```

Instead, we need to stop when both pointers meet or cross:

```java
if (l >= r) return true;
```

**4. Missing character comparison**

We need to compare:

```java
s.charAt(l) != s.charAt(r)
```

If they are different, return false.

### Corrected Recursive Code

```java
class Solution {

    boolean isPalindrome(String s) {

        int l = 0;
        int r = s.length() - 1;

        return checkPalindrome(s, l, r);
    }

    boolean checkPalindrome(String s, int l, int r) {

        if (l >= r) return true;

        if (s.charAt(l) != s.charAt(r)) {
            return false;
        }

        return checkPalindrome(s, l + 1, r - 1);
    }
}
```

---

## 4. Dry Run – Recursive Approach

**Input:**

```text
s = "madam"
```

Initially:

```text
l = 0
r = 4
```

| Recursive Call | l | r | Characters Compared | Result |
|---|---:|---:|---|---|
| checkPalindrome(s, 0, 4) | 0 | 4 | m == m | Continue |
| checkPalindrome(s, 1, 3) | 1 | 3 | a == a | Continue |
| checkPalindrome(s, 2, 2) | 2 | 2 | Base case | true |

### Visual Understanding

```text
String:  m  a  d  a  m
         ↑           ↑
         l           r

         m == m
```

Move both pointers:

```text
String:  m  a  d  a  m
            ↑     ↑
            l     r

            a == a
```

Move both pointers again:

```text
String:  m  a  d  a  m
               ↑
             l = r

          Base Case
```

Since `l >= r`, return true.

**Output:**

```text
true
```

### Dry Run – Not a Palindrome

**Input:**

```text
s = "hello"
```

| l | r | Comparison | Result |
|---|---|---|---|
| 0 | 4 | h == o? | False |

As soon as the first mismatch is found, return false.

**Output:**

```text
false
```

---

## 5. Complexity Analysis – Recursive Approach

Let `n` be the length of the string.

**Time Complexity: O(n)**

- Each recursive call compares two characters.
- Both pointers move towards the middle.
- At most n/2 comparisons are required.

Therefore, O(n/2) = O(n).

**Space Complexity: O(n)**

- Recursive calls use the call stack.
- Maximum recursion depth is approximately n/2.

Therefore, O(n) auxiliary space.

---

## 6. Optimized Approach – Iterative Two Pointers

### Intuition

We can avoid recursion and use a simple while loop.

1. Initialize `l = 0` and `r = s.length() - 1`.
2. Run a loop while `l < r`.
3. Compare the characters at both pointers.
4. If they are different, return false.
5. Otherwise, increment `l` and decrement `r`.
6. If the loop completes, return true.

### Optimized Code

```java
class Solution {

    boolean isPalindrome(String s) {

        int l = 0;
        int r = s.length() - 1;

        while (l < r) {

            if (s.charAt(l) != s.charAt(r)) {
                return false;
            }

            l++;
            r--;
        }

        return true;
    }
}
```

---

## 7. Dry Run – Optimized Approach

**Input:**

```text
s = "racecar"
```

Initially:

```text
l = 0
r = 6
```

| l | r | Left Character | Right Character | Action |
|---|---|---|---|---|
| 0 | 6 | r | r | Match |
| 1 | 5 | a | a | Match |
| 2 | 4 | c | c | Match |
| 3 | 3 | e | e | Loop stops |

After three successful comparisons:

```text
l = 3
r = 3
```

Since `l < r` is false, the loop terminates.

**Output:**

```text
true
```

---

## 8. Complexity Comparison

| Approach | Time Complexity | Space Complexity |
|---|---|---|
| Recursive Two Pointers | O(n) | O(n) |
| Iterative Two Pointers | O(n) | O(1) |

The iterative solution is more space-efficient because it does not use the recursive call stack.

---

## 9. Edge Cases

| Input | Output | Reason |
|---|---|---|
| `"madam"` | true | Palindrome |
| `"racecar"` | true | Palindrome |
| `"hello"` | false | Not a palindrome |
| `"a"` | true | Single character |
| `""` | true | Empty string |
| `"aa"` | true | Both characters match |
| `"ab"` | false | Characters differ |

---

## 10. Important Revision Notes

1. Initialize two pointers from opposite ends.
2. Compare characters using `charAt()`.
3. If characters mismatch, return false immediately.
4. If characters match, move both pointers towards the middle.
5. Base condition for recursion is `l >= r`.
6. Only half of the string needs to be checked.
7. Iterative Two Pointers provides O(1) auxiliary space.

### Key Takeaway

```java
if (s.charAt(l) != s.charAt(r)) {
    return false;
}

return checkPalindrome(s, l + 1, r - 1);
```

**Remember:** Compare both ends, move towards the middle, and stop at the first mismatch.
