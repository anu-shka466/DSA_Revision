
# Generate Parentheses

## 1. Problem Statement

Given `n` pairs of parentheses, write a function to generate all combinations of well-formed parentheses.

A well-formed combination means:
- Every opening bracket `(` must have a corresponding closing bracket `)`.
- Closing brackets must never exceed opening brackets at any point.
- Total opening and closing brackets must both be equal to `n`.

### Examples

**Example 1:**

```text
Input: n = 3

Output:
["((()))","(()())","(())()","()(())","()()()"]
```

**Example 2:**

```text
Input: n = 1

Output:
["()"]
```

---

## 2. Pattern

**Pattern:** Recursion + Backtracking

**Approach:** At every step, we have two choices: add an opening bracket or add a closing bracket. We can add an opening bracket only if `open < n`, and a closing bracket only if `close < open`.

These conditions ensure that we generate only valid parentheses combinations.

---

## 3. My Initial Approach

### Intuition

We need to generate all possible valid combinations of parentheses.

We maintain two counters:

- `open`: Number of opening brackets used.
- `close`: Number of closing brackets used.

Initially:

```text
open = 0
close = 0
s = ""
```

We have two possible choices.

**Choice 1: Add opening bracket `(`**

Condition:

```java
if (open < n)
```

We can add an opening bracket as long as we have not used all `n` opening brackets.

After adding it:

```text
open = open + 1
```

**Choice 2: Add closing bracket `)`**

Condition:

```java
if (close < open)
```

We can add a closing bracket only when the number of closing brackets is less than the number of opening brackets.

Why?

Because we should never close a bracket that has not been opened.

After adding it:

```text
close = close + 1
```

### My Code

```java
class Solution {

    public List<String> generateParenthesis(int n) {

        List<String> ans = new ArrayList<>();

        func(n, 0, 0, "", ans);

        return ans;
    }

    public List<String> func(
        int n,
        int open,
        int close,
        String s,
        List<String> ans
    ) {

        if (open == n && close == n) {
            ans.add(s);
        }

        if (open < n) {
            func(n, open + 1, close, s + "(", ans);
        }

        if (close < open) {
            func(n, open, close + 1, s + ")", ans);
        }

        return ans;
    }
}
```

### Code Explanation

**1. Initial Function**

```java
List<String> ans = new ArrayList<>();

func(n, 0, 0, "", ans);
```

We create an answer list and start recursion with:

- No opening brackets used.
- No closing brackets used.
- Empty string.

**2. Base Case**

```java
if (open == n && close == n) {
    ans.add(s);
}
```

When both opening and closing brackets reach `n`, our combination is complete.

Add it to the answer list.

**3. Adding Opening Bracket**

```java
if (open < n) {
    func(n, open + 1, close, s + "(", ans);
}
```

If we still have opening brackets available, add `(` and increase the opening counter.

**4. Adding Closing Bracket**

```java
if (close < open) {
    func(n, open, close + 1, s + ")", ans);
}
```

If the number of closing brackets is less than the number of opening brackets, add `)` and increase the closing counter.

---

## 4. Important Conditions – Why Do We Need Them?

### Condition 1: `open < n`

This ensures that we never use more than `n` opening brackets.

For example, if:

```text
n = 3
open = 3
```

We cannot add another opening bracket.

### Condition 2: `close < open`

This is the most important condition.

It ensures that we never add a closing bracket without having an unmatched opening bracket.

Example:

```text
s = "())"
open = 1
close = 2
```

This is invalid because closing brackets are greater than opening brackets.

Our condition prevents this situation.

**Remember:**

```text
open >= close
```

must always be maintained.

---

## 5. Dry Run – My Recursive Approach

Let's take:

```text
n = 2
```

Initially:

```text
open = 0
close = 0
s = ""
```

### Step 1: First Opening Bracket

Since:

```text
open < n
0 < 2
```

Add `(`.

```text
s = "("
open = 1
close = 0
```

### Step 2: Explore Both Choices

Now we have:

```text
open = 1
close = 0
```

**Choice A: Add another opening bracket**

Since `open < n`:

```text
s = "(("
open = 2
close = 0
```

Now opening brackets cannot be added because `open == n`.

But closing brackets can be added because:

```text
close < open
0 < 2
```

Add `)`:

```text
s = "(()"
open = 2
close = 1
```

Again:

```text
close < open
1 < 2
```

Add another `)`:

```text
s = "(())"
open = 2
close = 2
```

Base case reached.

Add `(())` to the answer.

### Step 3: Backtrack

Return to:

```text
s = "(("
```

Now return to the previous decision and explore the closing bracket choice from:

```text
s = "("
open = 1
close = 0
```

Since `close < open`, add `)`.

```text
s = "()"
open = 1
close = 1
```

Now we can add another opening bracket:

```text
s = "()("
open = 2
close = 1
```

Then add closing bracket:

```text
s = "()()"
open = 2
close = 2
```

Base case reached.

Add `()()` to the answer.

### Final Answer

```text
["(())", "()()"]
```

---

## 6. Recursion Tree

For `n = 3`:

```text
                         ""
                          |
                         (
                       /   \
                     ((     ()
                    /        |
                  (((       ()(
                   |        /  \
                 ((()     ()((  ()()
                   |        |     |
                 ((())    ()(()  ()()
                   |        |
                ((()))   ()(())
```

The valid combinations generated are:

```text
((()))
(()())
(())()
()(())
()()()
```

**Note:** The tree is a conceptual illustration of the branching. Invalid branches are prevented by the two conditions in the code.

---

## 7. Complexity Analysis – My Approach

Let `n` be the number of pairs of parentheses.

The number of valid combinations is given by the nth Catalan number.

```text
C(n) = (2n)! / ((n+1)! * n!)
```

### Time Complexity: O(n × C(n))

- We generate all valid combinations.
- There are `C(n)` valid combinations.
- Each combination contains `2n` characters.

Therefore:

```text
O(n × C(n))
```

The asymptotic complexity is also commonly expressed as:

```text
O(4^n / √n)
```

### Space Complexity

- Maximum recursion depth: O(n).
- Output storage: O(n × C(n)).

Your code uses String concatenation, so intermediate immutable strings are created along recursive paths.

---

## 8. Optimized Approach – StringBuilder + Backtracking

### Why Optimize?

In your original code:

```java
s + "("
s + ")"
```

Every concatenation creates a new String object.

Instead, we can use one StringBuilder and undo our previous choice after returning from recursion.

### Intuition

We follow three steps:

1. Choose: Append a bracket.
2. Explore: Recursively generate the remaining combinations.
3. Undo: Remove the last appended bracket.

### Optimized Code

```java
class Solution {

    public List<String> generateParenthesis(int n) {

        List<String> ans = new ArrayList<>();

        StringBuilder sb = new StringBuilder();

        func(n, 0, 0, sb, ans);

        return ans;
    }

    public void func(
        int n,
        int open,
        int close,
        StringBuilder sb,
        List<String> ans
    ) {

        if (open == n && close == n) {
            ans.add(sb.toString());
            return;
        }

        if (open < n) {

            sb.append('(');

            func(n, open + 1, close, sb, ans);

            sb.deleteCharAt(sb.length() - 1);
        }

        if (close < open) {

            sb.append(')');

            func(n, open, close + 1, sb, ans);

            sb.deleteCharAt(sb.length() - 1);
        }
    }
}
```

### Understanding Backtracking

Consider:

```java
sb.append('(');

func(n, open + 1, close, sb, ans);

sb.deleteCharAt(sb.length() - 1);
```

**Step 1: Choose**

Append an opening bracket.

**Step 2: Explore**

Recursively explore the next possibilities.

**Step 3: Undo**

Remove the opening bracket so that we can explore another choice.

This is exactly how backtracking works.

---

## 9. Complexity Comparison

| Approach | Time Complexity | Auxiliary Space |
|---|---|---|
| Original String Concatenation | O(n × C(n)) | O(n) recursion, excluding intermediate strings |
| StringBuilder + Backtracking | O(n × C(n)) | O(n) |

Output space for both:

```text
O(n × C(n))
```

The optimized solution avoids repeated string concatenation and reuses the same StringBuilder.

Both have the same asymptotic time complexity because every valid combination must be generated.

---

## 10. Edge Cases

| n | Output |
|---|---|
| 1 | `["()"]` |
| 2 | `["(())","()()"]` |
| 3 | 5 valid combinations |
| 4 | 14 valid combinations |

---

## 11. Important Revision Notes

1. This problem uses Recursion + Backtracking.
2. Maintain two counters: `open` and `close`.
3. `open < n` controls the number of opening brackets.
4. `close < open` ensures valid closing brackets.
5. A valid combination is completed when `open == n && close == n`.
6. We generate only valid combinations instead of generating all possibilities and filtering invalid ones.
7. StringBuilder can reduce intermediate String creation.
8. The number of valid combinations follows the Catalan number sequence.

### Key Takeaway

Remember these two conditions:

```java
if (open < n) {
    // Add opening bracket
}

if (close < open) {
    // Add closing bracket
}
```

**Most Important Concept:**

Unlike ordinary recursion, where we may explore every possible choice, backtracking can restrict choices using conditions.

Here, these two conditions ensure that every generated combination is valid.
