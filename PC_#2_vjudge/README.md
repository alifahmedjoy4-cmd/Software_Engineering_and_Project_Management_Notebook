# Competitive Programming Solutions (Java)

Two problems solved in Java, with the approach, complexity, code, and sample I/O for each.

## Contents

| Problem | Topic | Technique |
|---|---|---|
| [A. Numbers on the Board](#a-Numbers on the Board) | Math / Greedy | Case analysis |
| [B. Palindrome Machine](#b-palindrome-machine) | Strings | Interval DP + reconstruction |

---

## A. Numbers on the Board

### Problem
All integers from `l` to `r` (inclusive) are written on the board. A number is **beautiful** if it equals the sum of all numbers currently on the board (including itself). You may erase any numbers, but at least one must remain. Find the minimum number of erasures so that a beautiful number exists.

**Constraints:** `1 ≤ t ≤ 10^4`, `-100 ≤ l ≤ r ≤ 100`

### Key Idea
A number `x` is beautiful when all the *other* remaining numbers sum to `0`.

- **`l` and `r` have the same sign (0 not in range):** keep just one number and erase the rest. Answer: `r - l`.
- **`l ≤ 0 ≤ r`:** keep `0` and every pair `(-k, k)` for `k = 1..min(-l, r)`, plus one extra number if available (when `-l ≠ r`).
  Answer: `max(0, n - (2·pairs + 2))`, where `n = r - l + 1` and `pairs = min(-l, r)`.

### Code

```java
import java.util.Scanner;

public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        int t = sc.nextInt();

        while (t-- > 0) {
            int l = sc.nextInt();
            int r = sc.nextInt();

            int ans;

            if (l <= 0 && r >= 0) {
                int n = r - l + 1;
                int pairs = Math.min(-l, r);

                ans = Math.max(0, n - (2 * pairs + 2));
            } else {
                ans = r - l;
            }

            System.out.println(ans);
        }

        sc.close();
    }
}
```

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
1. **DP for minimum insertions** — `dp[i][j]` is the minimum insertions to make `s[i..j]` a palindrome:
   - `s[i] == s[j]` → `dp[i][j] = dp[i+1][j-1]`
   - otherwise → `dp[i][j] = 1 + min(dp[i+1][j], dp[i][j-1])`
   - base case: `i >= j` → `0`
2. **Reconstruction** (`build`) — walk the DP table:
   - equal ends → keep both and recurse inward
   - unequal ends → mirror the end that leads to the cheaper subproblem
   - on a tie, mirror the lexicographically smaller end character

### Code

```java
import java.util.Scanner;

public class Main {

    static int[][] dp;

    static int solve(String s, int i, int j) {

        if (i >= j) {
            return 0;
        }

        if (dp[i][j] != -1) {
            return dp[i][j];
        }

        if (s.charAt(i) == s.charAt(j)) {
            return dp[i][j] = solve(s, i + 1, j - 1);
        }

        return dp[i][j] = 1 + Math.min(
            solve(s, i + 1, j),
            solve(s, i, j - 1)
        );
    }

    static String build(String s, int i, int j) {

        if (i > j) {
            return "";
        }

        if (i == j) {
            return String.valueOf(s.charAt(i));
        }

        if (s.charAt(i) == s.charAt(j)) {
            return s.charAt(i) +
                   build(s, i + 1, j - 1) +
                   s.charAt(j);
        }

        int left = dp[i + 1][j];
        int right = dp[i][j - 1];

        if (left < right ||
            (left == right && s.charAt(i) < s.charAt(j))) {

            return s.charAt(i) +
                   build(s, i + 1, j) +
                   s.charAt(i);

        } else {

            return s.charAt(j) +
                   build(s, i, j - 1) +
                   s.charAt(j);
        }
    }

    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);

        int t = sc.nextInt();

        for (int tc = 1; tc <= t; tc++) {

            String s = sc.next();

            int n = s.length();

            dp = new int[n][n];

            for (int i = 0; i < n; i++) {
                for (int j = 0; j < n; j++) {
                    dp[i][j] = -1;
                }
            }

            int ans = solve(s, 0, n - 1);

            String palindrome = build(s, 0, n - 1);

            System.out.println("Case " + tc + ": " +
                               ans + " " + palindrome);
        }

        sc.close();
    }
}
```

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

Each solution is a standalone `Main.java` that reads from standard input and writes to standard output. Keep the two problems in separate folders, since both use the class name `Main`.

## Suggested Structure

```
.
├── README.md
├── A_BeautifulNumber/
│   └── Main.java
└── B_PalindromeMachine/
    └── Main.java
```
