
# Palindrome Partitioning – LeetCode 131

## 1. Problem

Given a string s, partition it such that every substring in the partition is a palindrome.

Return all possible palindrome partitions.

Example:

Input:
s = "aab"

Output:
[
  ["a", "a", "b"],
  ["aa", "b"]
]

## 2. Pattern

Recursion + Backtracking + Two Pointers

## 3. Intuition

We need to divide the string into different substrings.

But there is one condition:

Every substring must be a palindrome.

For every starting index i, we try all possible ending indices j.

We create a substring:

s.substring(i, j + 1)

Then check whether it is a palindrome.

- If it is a palindrome, add it to temp and recursively process the remaining string.
- If it is not a palindrome, skip it.
- After recursion, remove the selected substring to backtrack.

We continue until the entire string is partitioned.

## 4. Algorithm

1. Create an empty answer list and temporary list.
2. Start recursion from index 0.
3. Base case:
   - If i == s.length(), the entire string has been partitioned.
   - Add a copy of temp to ans.
   - Return.
4. Run a loop from j = i to s.length() - 1.
5. Extract the substring from i to j.
6. Check whether the substring is a palindrome.
7. If it is a palindrome:
   - Add the substring to temp.
   - Recursively process the remaining string starting from j + 1.
   - Remove the last substring to backtrack.

## 5. Code (My Approach)

class Solution {
    public List<List<String>> partition(String s) {

        List<List<String>> ans = new ArrayList<>();
        List<String> temp = new ArrayList<>();

        func(s, 0, ans, temp);

        return ans;
    }

    public void func(String s, int i,
                     List<List<String>> ans,
                     List<String> temp) {

        // Base case
        if (i == s.length()) {
            ans.add(new ArrayList<>(temp));
            return;
        }

        // Try every possible substring
        for (int j = i; j < s.length(); j++) {

            String sub = s.substring(i, j + 1);

            if (isPalindrome(sub)) {

                // Choose
                temp.add(sub);

                // Explore remaining string
                func(s, j + 1, ans, temp);

                // Backtrack
                temp.remove(temp.size() - 1);
            }
        }
    }

    boolean isPalindrome(String s) {

        int l = 0;
        int r = s.length() - 1;

        return checkPalindrome(s, l, r);
    }

    boolean checkPalindrome(String s, int l, int r) {

        if (l >= r) {
            return true;
        }

        if (s.charAt(l) != s.charAt(r)) {
            return false;
        }

        return checkPalindrome(s, l + 1, r - 1);
    }
}

## 6. Dry Run

Input:

s = "aab"

Initial call:

func("aab", 0)

temp = []

### Step 1: i = 0

Loop j = 0 to 2.

j = 0:

substring(0, 1) = "a"

Check palindrome:

"a" is a palindrome.

Add it to temp.

temp = ["a"]

Call:

func("aab", 1)

### Step 2: i = 1

j = 1:

substring(1, 2) = "a"

It is a palindrome.

temp = ["a", "a"]

Call:

func("aab", 2)

### Step 3: i = 2

j = 2:

substring(2, 3) = "b"

It is a palindrome.

temp = ["a", "a", "b"]

Call:

func("aab", 3)

Now:

i == s.length()

Add a copy of temp to ans.

First answer:

["a", "a", "b"]

Backtrack:

Remove "b".

temp = ["a", "a"]

Return to index 1.

### Step 4: Back to i = 1

Next j = 2:

substring(1, 3) = "ab"

Check palindrome:

"a" != "b"

Not a palindrome.

Skip it.

Backtrack:

Remove the previously selected "a".

temp = ["a"]

Return to index 0.

### Step 5: Back to i = 0

Next j = 1:

substring(0, 2) = "aa"

Check palindrome:

"a" == "a"

It is a palindrome.

Add it to temp.

temp = ["aa"]

Call:

func("aab", 2)

### Step 6: i = 2

substring(2, 3) = "b"

It is a palindrome.

temp = ["aa", "b"]

Call func("aab", 3).

Base case reached.

Add:

["aa", "b"]

Backtrack.

### Step 7: i = 0, j = 2

substring(0, 3) = "aab"

Check palindrome:

"a" != "b"

Not a palindrome.

Skip it.

Final Answer:

[
  ["a", "a", "b"],
  ["aa", "b"]
]

## 7. Recursion Tree

Input: "aab"

                         ""
                    /     |      \
                  "a"    "aa"   "aab"
                   |       |       X
                 "a"      "b"
                  |        |
                 "b"      VALID
                  |
                VALID

Valid partitions:

["a", "a", "b"]
["aa", "b"]

The invalid branches are skipped because their selected substring is not a palindrome.

## 8. Understanding substring(i, j + 1)

Java's substring method uses:

substring(start, end)

The start index is included, but the end index is excluded.

Therefore:

s.substring(i, j + 1)

is used to include the character at index j.

Example:

s = "aab"

i = 0, j = 1

s.substring(0, 2) = "aa"

## 9. Understanding the Recursive Call

func(s, j + 1, ans, temp);

Why j + 1?

Because we have already selected the substring from index i to j.

The next recursive call must start from the next unprocessed character.

Example:

s = "aab"

Selected substring = "aa"

Selected indices = 0 and 1.

Remaining string = "b"

Therefore, next index = 2.

## 10. Why do we backtrack?

temp.add(sub);

func(s, j + 1, ans, temp);

temp.remove(temp.size() - 1);

After exploring one valid substring, we remove it so that we can try another possible partition.

Example:

temp = ["a", "a", "b"]

After storing the answer:

Remove "b".

temp = ["a", "a"]

This restores the previous state.

## 11. Complexity Analysis

Let n = length of the string.

There can be up to 2^(n-1) possible ways to partition a string because every gap between adjacent characters can either be a partition point or not.

Palindrome checking in your recursive implementation takes O(n) in the worst case per check.

Time Complexity: O(n × 2^n) for the recursive search and palindrome checks, excluding the cost of materializing all output strings. A conservative bound including substring creation and copying is O(n^2 × 2^n).

Auxiliary Space: O(n) for recursion and the temporary partition, excluding output.

Output Space: Depends on the number and sizes of valid partitions.

## 12. Important Revision Points

- Use a for loop to try every possible substring.
- Start the loop from j = i.
- Use substring(i, j + 1) because Java excludes the ending index.
- Check every substring for palindrome.
- Only choose a substring if it is a palindrome.
- Move to j + 1 after selecting a substring.
- Use temp.add() to choose.
- Use temp.remove() to backtrack.
- Base case occurs when i == s.length().
- Always add a copy using new ArrayList<>(temp).

## 13. Interview Explanation

"We use recursion and backtracking to generate all possible palindrome partitions. Starting from index i, we try every possible ending index j and extract the substring from i to j. If that substring is a palindrome, we add it to our temporary list and recursively process the remaining string from j + 1. After exploring that branch, we remove the selected substring to backtrack. When the starting index reaches the string length, we have found a complete valid partition, so we add a copy of it to the answer."
