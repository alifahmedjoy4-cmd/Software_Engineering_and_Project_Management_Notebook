# Competitive Programming Solutions (Java)

Two problems solved in Java, with the approach, complexity, and sample I/O for each.

## Contents

| Problem | Topic | Technique |
|---|---|---|
| [A. Beautiful Number](#a-beautiful-number) | Math / Greedy | Case analysis |
| [B. Palindrome Machine](#b-palindrome-machine) | Strings | Interval DP + reconstruction |

---

## A. Beautiful Number

### Problem
All integers from `l` to `r` (inclusive) are written on the board. A number is **beautiful** if it equals the sum of all numbers currently on the board (including itself). You may erase any numbers, but at least one must remain. Find the minimum number of erasures so that a beautiful number exists.

**Constraints:** `1 ≤ t ≤ 10^4`, `-100 ≤ l ≤ r ≤ 100`

### Key Idea
A number `x` is beautiful when all the *other* remaining numbers sum to `0`.

- **`l` and `r` have the same sign (0 not in range):** the other numbers can never sum to 0, so keep just one number and erase the rest. Answer: `r - l`.
- **`l ≤ 0 ≤ r`:**
  - Keep `0` and every pair `(-k, k)` for `k = 1..min(-l, r)`. These sum to 0, which gives `2·pairs + 1` numbers.
  - Add one extra number `x` that is not in a pair, which is possible whenever `-l ≠ r`. This keeps `2·pairs + 2` numbers.
  - Answer: `max(0, n - (2·pairs + 2))`, where `n = r - l + 1` and `pairs = min(-l, r)`.
  - When `-l == r`, nothing needs erasing: the whole board sums to 0 and `0` is beautiful. The `max(0, ...)` covers this.

### Complexity
`O(1)` per test case.

### Example
```
Input            Output
8
0 0              0
2 6              4
-5 -3            2
-2 2             0
-2 3             0
-2 5             2
-6 2             3
0 4              3
```

---

## B. Palindrome Machine

### Problem
Given a string `S`, add the **minimum number of characters** (at any position) to make it a palindrome. If several palindromes are possible, output the **lexicographically smallest**. Print the number of added characters and the resulting palindrome.

**Constraints:** `1 ≤ T ≤ 2000`, `1 ≤ |S| ≤ 100`

### Approach
1. **DP for the minimum insertions** — `dp[i][j]` is the minimum insertions to make `s[i..j]` a palindrome:
   - `s[i] == s[j]` → `dp[i][j] = dp[i+1][j-1]`
   - otherwise → `dp[i][j] = 1 + min(dp[i+1][j], dp[i][j-1])`
   - base case: `i >= j` → `0`
2. **Reconstruction** (`build`) — walk the DP table to build the palindrome:
   - equal ends → keep both and recurse inward
   - unequal ends → mirror whichever end leads to the cheaper subproblem
   - on a tie, mirror the lexicographically smaller end character, since that character becomes the outermost one

### Complexity
- Time: `O(n²)` per test case for the DP, plus `O(n)` recursion steps to build the answer.
- Memory: `O(n²)`.

### Example
```
Input      Output
4
ab         Case 1: 1 aba
aba        Case 2: 0 aba
abcd       Case 3: 3 abcdcba
bca        Case 4: 2 abcba
```

> **Note:** the tie-breaking in `build` is greedy (it compares only the outer characters). It passes the samples. For full rigor, compare the actual candidate strings when both options have equal cost.

---

## How to Run

```bash
javac Main.java
java Main < input.txt
```

Each solution is a standalone `Main.java` that reads from standard input and writes to standard output. Keep the two problems in separate folders or files, since both use the class name `Main`.

## Suggested Structure

```
.
├── README.md
├── A_BeautifulNumber/
│   └── Main.java
└── B_PalindromeMachine/
    └── Main.java
```
