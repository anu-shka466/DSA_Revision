
# Letter Combinations of a Phone Number

## 1. Problem Statement

Given a string containing digits from `2-9` inclusive, return all possible letter combinations that the number could represent.

A mapping of digits to letters, just like on telephone buttons, is given.

Note: Digit `1` does not map to any letters.

### Digit Mapping

| Digit | Characters |
|---|---|
| 2 | abc |
| 3 | def |
| 4 | ghi |
| 5 | jkl |
| 6 | mno |
| 7 | pqrs |
| 8 | tuv |
| 9 | wxyz |

### Examples

**Example 1:**

```text
Input: digits = "23"

Output: ["ad","ae","af","bd","be","bf","cd","ce","cf"]
```

**Explanation:**

- Digit 2 represents `abc`.
- Digit 3 represents `def`.
- Every character of `abc` is combined with every character of `def`.

**Example 2:**

```text
Input: digits = ""

Output: []
```

**Example 3:**

```text
Input: digits = "2"

Output: ["a","b","c"]
```

---

## 2. Pattern

**Pattern:** Recursion + Backtracking

**Approach:** For every digit, take all possible characters mapped to that digit. Recursively move to the next digit after choosing a character. Once all digits are processed, add the formed combination to the answer list.

---

## 3. My Initial Approach

### Intuition

We need to generate all possible combinations of characters corresponding to the given digits.

For example:

```text
digits = "23"

2 -> abc
3 -> def
```

We first select one character from `abc`.

For every selected character, we try all characters from `def`.

This generates:

```text
a -> ad, ae, af
b -> bd, be, bf
c -> cd, ce, cf
```

### My Code

```java
class Solution {
    public List<String> letterCombinations(String digits) {

        Map<Character, String> map = new HashMap<>();
        List<String> ans = new ArrayList<>();

        map.put('2', "abc");
        map.put('3', "def");
        map.put('4', "ghi");
        map.put('5', "jkl");
        map.put('6', "mno");
        map.put('7', "pqrs");
        map.put('8', "tuv");
        map.put('9', "wxyz");

        int n = digits.length();

        func(n, 0, map, digits, "", ans);

        return ans;
    }

    public void func(
        int n,
        int i,
        Map<Character, String> map,
        String digits,
        String s,
        List<String> ans
    ) {

        if (i == n) {
            ans.add(s);
            return;
        }

        String choice = map.get(digits.charAt(i));

        for (int j = 0; j < choice.length(); j++) {

            func(
                n,
                i + 1,
                map,
                digits,
                s + choice.charAt(j),
                ans
            );
        }
    }
}
```

### Code Explanation

**1. Creating the Mapping**

```java
Map<Character, String> map = new HashMap<>();
```

We store the relationship between each digit and its corresponding characters.

For example:

```java
map.put('2', "abc");
map.put('3', "def");
```

**2. Initializing the Answer List**

```java
List<String> ans = new ArrayList<>();
```

This stores all the generated combinations.

**3. Starting Recursion**

```java
func(n, 0, map, digits, "", ans);
```

Parameters:

- `n`: Total number of digits.
- `i`: Current digit index.
- `map`: Digit-to-character mapping.
- `digits`: Original input.
- `s`: Current combination being formed.
- `ans`: Stores all completed combinations.

Initially:

```text
i = 0
s = ""
```

**4. Base Case**

```java
if (i == n) {
    ans.add(s);
    return;
}
```

When `i == n`, it means we have processed every digit.

Therefore, the current combination is complete, and we add it to the answer list.

**5. Getting Available Characters**

```java
String choice = map.get(digits.charAt(i));
```

We get all the characters corresponding to the current digit.

For example:

```text
digits = "23"
i = 0

digits.charAt(0) = '2'

choice = "abc"
```

**6. Exploring All Choices**

```java
for (int j = 0; j < choice.length(); j++) {

    func(n, i + 1, map, digits,
         s + choice.charAt(j), ans);
}
```

We iterate through every available character.

For each character:

1. Append it to the current combination.
2. Move to the next digit.
3. Recursively generate the remaining combinations.

---

## 4. Dry Run – My Recursive Approach

**Input:**

```text
digits = "23"
```

Initially:

```text
n = 2
i = 0
s = ""
```

### Step 1: First Digit = 2

```text
choice = "abc"
```

The loop selects each character one by one.

**First choice: a**

```text
s = "a"
i = 1
```

Now process digit `3`.

```text
choice = "def"
```

Try every character:

```text
a + d = ad
a + e = ae
a + f = af
```

When `i = 2`, the base case executes and adds each combination to `ans`.

Current answer:

```text
[ad, ae, af]
```

### Step 2: Second Choice = b

Return to the previous recursive call.

The next character is `b`.

```text
s = "b"
i = 1
```

Again, process digit `3`.

```text
b + d = bd
b + e = be
b + f = bf
```

Current answer:

```text
[ad, ae, af, bd, be, bf]
```

### Step 3: Third Choice = c

Return again and select `c`.

```text
s = "c"
i = 1
```

Process digit `3`:

```text
c + d = cd
c + e = ce
c + f = cf
```

Final answer:

```text
[ad, ae, af, bd, be, bf, cd, ce, cf]
```

### Recursion Tree

```text
                         ""
                    /     |     \
                   a      b      c
                 / | \  / | \  / | \
                d  e f d  e f d  e f
                |  | | |  | | |  | |
               ad ae af bd be bf cd ce cf
```

**Important observation:**

For every character selected from the current digit, we explore all possible characters of the next digit.

This is why recursion generates all combinations.

---

## 5. Complexity Analysis – My Approach

Let `n` be the number of digits.

Each digit can have either 3 or 4 possible characters.

Let `P` be the total number of combinations.

```text
P = k1 * k2 * k3 * ... * kn
```

Where each `ki` is either 3 or 4.

### Time Complexity: O(n × P)

- Every possible combination is generated.
- There are `P` combinations.
- Each combination has length `n`.
- String concatenation also creates intermediate strings.

Therefore, time complexity is O(n × P).

For the worst case:

```text
P = 4^n

Time = O(n × 4^n)
```

### Space Complexity

- Recursion depth: O(n).
- Output storage: O(n × P).
- Intermediate strings are also created during recursion.

Auxiliary recursion space is O(n), excluding the output list.

---

## 6. Optimized Approach – Backtracking with StringBuilder

### Why Optimize?

In your original code:

```java
s + choice.charAt(j)
```

Java creates a new String whenever we append a character.

This creates additional String objects during recursion.

We can use a single StringBuilder and modify it during recursion.

### Intuition

Instead of creating a new string at every recursive call:

1. Append a character to StringBuilder.
2. Recursively process the next digit.
3. Remove the last appended character when recursion returns.
4. Try the next character.

This process is called **Backtracking**.

### Optimized Code

```java
class Solution {

    public List<String> letterCombinations(String digits) {

        List<String> ans = new ArrayList<>();

        if (digits.length() == 0) {
            return ans;
        }

        String[] map = {
            "", "", "abc", "def",
            "ghi", "jkl", "mno",
            "pqrs", "tuv", "wxyz"
        };

        StringBuilder sb = new StringBuilder();

        func(digits, 0, map, sb, ans);

        return ans;
    }

    public void func(
        String digits,
        int i,
        String[] map,
        StringBuilder sb,
        List<String> ans
    ) {

        if (i == digits.length()) {
            ans.add(sb.toString());
            return;
        }

        String choice = map[digits.charAt(i) - '0'];

        for (int j = 0; j < choice.length(); j++) {

            sb.append(choice.charAt(j));

            func(digits, i + 1, map, sb, ans);

            sb.deleteCharAt(sb.length() - 1);
        }
    }
}
```

### Understanding Backtracking

Consider:

```java
sb.append(choice.charAt(j));

func(digits, i + 1, map, sb, ans);

sb.deleteCharAt(sb.length() - 1);
```

There are three important steps:

**1. Choose**

```java
sb.append(choice.charAt(j));
```

Add the selected character.

**2. Explore**

```java
func(digits, i + 1, map, sb, ans);
```

Move to the next digit and generate combinations.

**3. Undo**

```java
sb.deleteCharAt(sb.length() - 1);
```

Remove the previously selected character so that we can try another choice.

This is the core concept of Backtracking:

```text
Choose -> Explore -> Undo
```

---

## 7. Dry Run – Backtracking Approach

Input:

```text
digits = "23"
```

Initially:

```text
sb = ""
i = 0
```

Digit `2` has:

```text
choice = "abc"
```

### First Choice: a

```java
sb.append('a');
```

Now:

```text
sb = "a"
i = 1
```

Digit `3` has:

```text
choice = "def"
```

Try `d`:

```text
sb = "ad"
```

Base case reached.

```java
ans.add(sb.toString());
```

Answer:

```text
[ad]
```

Now backtrack:

```java
sb.deleteCharAt(sb.length() - 1);
```

Result:

```text
sb = "a"
```

Try `e`:

```text
sb = "ae"
```

Answer:

```text
[ad, ae]
```

Backtrack again:

```text
sb = "a"
```

Try `f`:

```text
sb = "af"
```

Answer:

```text
[ad, ae, af]
```

Backtrack:

```text
sb = "a"
```

After finishing all choices for `a`, backtrack to the first digit and remove `a`.

```text
sb = ""
```

### Second Choice: b

```text
sb = "b"
```

Explore digit `3`:

```text
bd
be
bf
```

Answer:

```text
[ad, ae, af, bd, be, bf]
```

After completing `b`, undo it.

```text
sb = ""
```

### Third Choice: c

Explore digit `3`:

```text
cd
ce
cf
```

Final Answer:

```text
[ad, ae, af, bd, be, bf, cd, ce, cf]
```

---

## 8. Complexity Comparison

| Approach | Time Complexity | Auxiliary Space |
|---|---|---|
| Original String Concatenation | O(n × 4^n) | O(n) recursion, excluding output |
| StringBuilder Backtracking | O(n × 4^n) | O(n) recursion + builder |

Output space for both approaches:

```text
O(n × 4^n)
```

**Why is StringBuilder better?**

- Avoids repeated String concatenation.
- Reuses the same StringBuilder.
- Appends and removes characters during backtracking.
- Reduces intermediate String object creation.

Both approaches have the same asymptotic time complexity because generating all combinations is unavoidable.

---

## 9. Edge Cases

| Input | Expected Output |
|---|---|
| `""` | `[]` |
| `"2"` | `["a","b","c"]` |
| `"23"` | 9 combinations |
| `"7"` | `["p","q","r","s"]` |
| `"79"` | 16 combinations |
| `"234"` | 27 combinations |

**Important:** Your original code needs an empty-input check.

Without it, when `digits = ""`, the base case immediately executes and adds an empty string to the answer:

```text
[""]
```

But the expected result is:

```text
[]
```

Therefore, add:

```java
if (digits.length() == 0) return ans;
```

Also, the problem guarantees digits from `2` to `9`, so we don't need to handle `0` and `1` in the recursive mapping.

---

## 10. Important Revision Notes

1. This problem uses Recursion + Backtracking.
2. Each digit represents multiple possible characters.
3. We select one character from each digit.
4. Recursion moves to the next digit.
5. Base case occurs when all digits are processed.
6. Add the completed combination to the answer.
7. Backtracking means undoing the previous choice.
8. StringBuilder avoids repeated String concatenation.
9. The number of combinations is the product of the number of choices for each digit.

### Key Takeaway

Remember the three steps of Backtracking:

```text
1. Choose
2. Explore
3. Undo
```

```java
sb.append(choice.charAt(j));

func(digits, i + 1, map, sb, ans);

sb.deleteCharAt(sb.length() - 1);
```

**Interview Tip:** Whenever a problem asks you to generate all possible combinations, permutations, or subsets, think about Recursion + Backtracking.
