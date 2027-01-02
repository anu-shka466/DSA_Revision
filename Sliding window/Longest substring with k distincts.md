
# Longest Substring with K Distinct Characters

## 1. Problem

Given a string `s` containing lowercase English alphabets and an integer `k`, find the length of the longest substring containing exactly `k` distinct characters.

If no such substring exists, return `-1`.

Example:

```text
Input:
s = "aabacbebebe"
k = 3

Output:
7
```

Explanation:

The longest substring with exactly 3 distinct characters is:

```text
"cbebebe"
```

Its distinct characters are:

```text
c, b, e
```

Length = 7.

## 2. Pattern

- Sliding Window
- Variable Size Window
- HashMap / Frequency Map

## 3. Approach

We use a variable-size sliding window with a HashMap to maintain the frequency of characters inside the current window.

### Steps

1. Initialize a HashMap to store character frequencies.
2. Use two pointers:
   - `l` = left boundary of the window.
   - `h` = right boundary of the window.
3. Expand the window by moving `h` forward.
4. Add the current character to the HashMap.
5. If the number of distinct characters becomes greater than `k`:
   - Decrease the frequency of the leftmost character.
   - Remove it from the map if its frequency becomes zero.
   - Move `l` forward.
6. Whenever the map size is exactly `k`, update the maximum window length.
7. Return the answer.

## 4. Java Code

```java
class Solution {
    public int longestKSubstr(String s, int k) {

        if (k <= 0) return -1;

        HashMap<Character, Integer> map = new HashMap<>();

        int l = 0;
        int ans = -1;

        for (int h = 0; h < s.length(); h++) {

            map.put(s.charAt(h),
                map.getOrDefault(s.charAt(h), 0) + 1);

            while (map.size() > k) {

                char ch = s.charAt(l);

                map.put(ch, map.get(ch) - 1);

                if (map.get(ch) == 0) {
                    map.remove(ch);
                }

                l++;
            }

            if (map.size() == k) {
                ans = Math.max(ans, h - l + 1);
            }
        }

        return ans;
    }
}
```

## 5. Understanding the Important Logic

### A. Store character frequency

```java
map.put(s.charAt(h),
    map.getOrDefault(s.charAt(h), 0) + 1);
```

We store how many times each character occurs in the current window.

Example:

```text
s = "aab"
```

HashMap:

```text
a → 2
b → 1
```

Map size = 2 distinct characters.

### B. Shrink the window when distinct characters exceed k

```java
while (map.size() > k) {

    char ch = s.charAt(l);

    map.put(ch, map.get(ch) - 1);

    if (map.get(ch) == 0) {
        map.remove(ch);
    }

    l++;
}
```

Why do we use `while` instead of `if`?

Because removing one character from the window might not be enough to bring the number of distinct characters back to `k`.

We continue shrinking until:

```text
map.size() <= k
```

### C. Why remove a character when its frequency becomes zero?

```java
if (map.get(ch) == 0) {
    map.remove(ch);
}
```

The HashMap should contain only characters currently present in the window.

If a character's frequency becomes zero, it is no longer present.

Therefore, we remove its entry.

Remember:

```text
map.size() = number of distinct characters
```

### D. Update the answer

```java
if (map.size() == k) {
    ans = Math.max(ans, h - l + 1);
}
```

We update the answer only when the current window contains exactly `k` distinct characters.

Window length:

```text
h - l + 1
```

If the map size is smaller than `k`, the current window is not a valid answer.

## 6. Dry Run

Input:

```text
s = "aabacbebebe"
k = 3
```

| h | Character | Current window | Distinct characters | ans |
|---:|---|---|---:|---:|
| 0 | a | a | 1 | -1 |
| 1 | a | aa | 1 | -1 |
| 2 | b | aab | 2 | -1 |
| 3 | a | aaba | 2 | -1 |
| 4 | c | aabac | 3 | 5 |
| 5 | b | aabacb | 3 | 6 |
| 6 | e | acbe | 4 → shrink | 6 |
| 7 | b | cbeb | 3 | 6 |
| 8 | e | cbebe | 3 | 6 |
| 9 | b | cbebeb | 3 | 6 |
| 10 | e | cbebebe | 3 | 7 |

Final Answer:

```text
7
```

Longest valid substring:

```text
"cbebebe"
```

## 7. Why Do We Use Variable Size Sliding Window?

Here the window size is not fixed.

We expand the window while adding characters and shrink it whenever the number of distinct characters exceeds `k`.

The window always maintains at most `k` distinct characters.

We calculate the answer only when it has exactly `k` distinct characters.

## 8. Complexity Analysis

Let `n` be the length of the string.

| Complexity | Value |
|---|---|
| Time | O(n) average |
| Auxiliary Space | O(min(n, 26)) |

Why O(n) time?

- The right pointer visits every character once.
- The left pointer also moves forward at most `n` times.
- HashMap operations take O(1) average time.

Since the string contains only lowercase English letters, the map can contain at most 26 distinct characters.

## 9. Important Interview Takeaways

1. Use a HashMap to maintain character frequencies.
2. `map.size()` gives the number of distinct characters.
3. Expand the window using the right pointer.
4. Shrink the window while distinct characters exceed `k`.
5. Remove a character from the map when its frequency becomes zero.
6. Update the answer only when `map.size() == k`.
7. Initialize `ans = -1` because no valid substring may exist.

## 10. Remember

**Longest Substring with K Distinct Characters = Variable Sliding Window + HashMap**

Time Complexity: **O(n)** average

Auxiliary Space: **O(min(n, 26))**
