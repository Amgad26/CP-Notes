# Binary Search: Session 2

## Agenda

1. [[#1. The Intuition of Binary Search]]
2. [[#2. Lower & Upper Bounds]]
3. [[#3. Correctness and Monotonicity]]
4. [[#4. Binary Search on Answers]]
5. [[#5. Binary Search on Real Numbers]]
6. [[#6. Interactive Problems]]
7. [[#➕ Cheat Sheet]]
8. [[#➕ Practice Problems]]

---

## 1. The Intuition of Binary Search

**Question:** how can we check whether `x` exists in a (sorted) array?

- **Linear search:** check every element → `O(n)`.
- **Binary search:** look at the **middle**, throw away the half that cannot contain `x` → `O(log n)`.

> [!warning] Requirement
> The array must be **sorted**. More generally, the thing you search over must be *monotonic* (see [[#3. Correctness and Monotonicity]]).

### Idea

Array: `[4, 21, 34, 42, 55, 67, 89, 96, 105]` (indices 0..8)

```
mid = (left + right) / 2
```

- `a[mid] == target` → found.
- `a[mid] > target` → target must be on the **left**, so `r = mid - 1`.
- `a[mid] < target` → target must be on the **right**, so `l = mid + 1`.

### Code (from the slides)

```cpp
int l = 0, r = n - 1, mid, ans = -1;
while (l <= r) {
    mid = (l + r) / 2;
    if (a[mid] == target) {
        ans = mid;
        break;
    } else if (a[mid] > target) {
        r = mid - 1;
    } else if (a[mid] < target) {
        l = mid + 1;
    }
}
// ans == -1  → not found
```

> [!tip] ➕ Safer midpoint
> `(l + r) / 2` can overflow `int` when `l + r > 2^31 - 1`. Prefer:
> ```cpp
> int mid = l + (r - l) / 2;
> ```
> (The slides use this form later in the "pages of a book" solution.)

### ➕ Flow

```mermaid
flowchart TD
    A[l = 0, r = n-1] --> B{l <= r ?}
    B -- no --> Z[not found]
    B -- yes --> C[mid = l + r-l / 2]
    C --> D{a mid vs target}
    D -- equal --> E[found at mid]
    D -- a mid > target --> F[r = mid - 1] --> B
    D -- a mid < target --> G[l = mid + 1] --> B
```

### Complexity

| Algorithm | Time |
|---|---|
| Linear search | `O(n)` |
| Binary search | `O(log n)` |

Growth ordering (slow → fast): `O(1) < O(log n) < O(n) < O(n²) < O(2ⁿ)`.

### How good is it? (worst case)

| Array size | Binary search (# compares) | Linear search (# compares) |
|---:|---:|---:|
| 1,000 | 10 | 1,000 |
| 1,000,000 | 20 | 1,000,000 |
| 10,000,000 | 24 | 10,000,000 |
| 100,000,000 | 27 | 100,000,000 |
| 200,000,000 | 28 | 200,000,000 |
| 400,000,000 | 29 | 400,000,000 |
| 800,000,000 | 30 | 800,000,000 |
| 1,600,000,000 | 31 | 1,600,000,000 |

*(assuming an optimized implementation with 1 comparison per iteration)*

> [!note] Takeaway
> Doubling the input size adds only **one** extra step. Number of steps ≈ `⌈log₂ n⌉`.

---

## 2. Lower & Upper Bounds

Both work on a **sorted** range and return a **position** (not just yes/no).

| Function | Returns |
|---|---|
| **Lower bound** | the first element **≥ x** |
| **Upper bound** | the first element **> x** |

> [!bug] Slide typo
> The Upper Bound slide shows "greater than ~~or equal~~": the strike-through is the correction, so upper bound means **strictly greater**.

If no such element exists, both return the **end** position (`n` / `v.end()`).

### ➕ Hand-written versions

```cpp
// first index i with a[i] >= x   (n if none)
int lower_bound_idx(vector<int>& a, int x) {
    int l = 0, r = (int)a.size();      // search space is [l, r)
    while (l < r) {
        int mid = l + (r - l) / 2;
        if (a[mid] >= x) r = mid;      // mid could be the answer
        else             l = mid + 1;
    }
    return l;
}

// first index i with a[i] > x    (n if none)
int upper_bound_idx(vector<int>& a, int x) {
    int l = 0, r = (int)a.size();
    while (l < r) {
        int mid = l + (r - l) / 2;
        if (a[mid] > x) r = mid;
        else            l = mid + 1;
    }
    return l;
}
```

### Problem: LeetCode 34, Find First and Last Position of Element in Sorted Array

Given a non-decreasing array `nums` and a `target`, return `[first, last]` positions of `target`, or `[-1, -1]` if absent. Must be `O(log n)`.

- `[5,7,7,8,8,10]`, target `8` → `[3,4]`
- `[5,7,7,8,8,10]`, target `6` → `[-1,-1]`

**➕ Solution idea:** `first = lower_bound(target)`, `last = upper_bound(target) - 1`. If `first == n` or `a[first] != target`, return `[-1, -1]`.

```cpp
vector<int> searchRange(vector<int>& nums, int target) {
    int lo = lower_bound(nums.begin(), nums.end(), target) - nums.begin();
    if (lo == (int)nums.size() || nums[lo] != target) return {-1, -1};
    int hi = upper_bound(nums.begin(), nums.end(), target) - nums.begin() - 1;
    return {lo, hi};
}
```

---

### Built-in functions (C++ STL)

| Function | Returns |
|---|---|
| `binary_search(first, last, value)` | `bool`: does `value` exist in the sorted range? |
| `lower_bound(first, last, value)` | iterator to the first element `>= value` |
| `upper_bound(first, last, value)` | iterator to the first element `> value` |
| `equal_range(first, last, value)` | `pair` of iterators `{lower_bound, upper_bound}` |

```cpp
vector<int> v = {4, 6, 3, 7, 2, 9, 2, 1, 6, 2};

// Always sort before applying binary search functions on a vector
sort(v.begin(), v.end());
// v = {1, 2, 2, 2, 3, 4, 6, 6, 7, 9}

bool exists = binary_search(v.begin(), v.end(), 3);   // true
auto lb = lower_bound(v.begin(), v.end(), 3);         // points to 3
auto ub = upper_bound(v.begin(), v.end(), 3);         // points to 4
auto range = equal_range(v.begin(), v.end(), 2);
// range.first  -> first "2"
// range.second -> element after last "2"

cout << "binary_search(3): " << (exists ? "YES" : "NO") << "\n";
cout << "lower_bound(3): " << *lb << "\n";
cout << "upper_bound(3): " << *ub << "\n";
cout << "equal_range(2): from " << distance(v.begin(), range.first)
     << " to " << distance(v.begin(), range.second) - 1 << "\n";
```

#### On `set` and `map`: use the **member** functions

```cpp
set<int> s = {1, 2, 4, 6, 7, 9};
auto slb = s.lower_bound(5);   // first element >= 5 -> 6
auto sub = s.upper_bound(6);   // first element >  6 -> 7

map<int, string> mp = {{1,"one"}, {3,"three"}, {5,"five"}, {7,"seven"}};
auto mlb = mp.lower_bound(4);  // first key >= 4 -> {5, "five"}
auto mub = mp.upper_bound(5);  // first key >  5 -> {7, "seven"}
cout << mlb->first << " " << mlb->second;
```

> [!warning] ➕ `std::lower_bound(s.begin(), s.end(), x)` on a `set` still compiles but is **O(n)**
> (sets don't have random-access iterators). Use `s.lower_bound(x)` for `O(log n)`.

> [!tip] ➕ Deref safety
> If the result equals `end()`, dereferencing is undefined behavior. Check `it != v.end()` first.

### Challenges (counting with bounds)

For a sorted vector and value `x`:

| # | Question | Formula |
|---|---|---|
| 1 | How many elements **< x** | `lower_bound(x) - begin` |
| 2 | How many elements **≤ x** | `upper_bound(x) - begin` |
| 3 | How many elements **≥ x** | `end - lower_bound(x)` |
| 4 | How many elements **> x** | `end - upper_bound(x)` |

```cpp
vector<int> v = {1, 2, 2, 2, 3, 4, 6, 6, 7, 9};
int x = 2;

int countLess      = lower_bound(v.begin(), v.end(), x) - v.begin();
int countLessEqual = upper_bound(v.begin(), v.end(), x) - v.begin();
int countGreaterEq = v.end() - lower_bound(v.begin(), v.end(), x);
int countGreater   = v.end() - upper_bound(v.begin(), v.end(), x);

/* Output:
   Less than 2: 1
   Less than or equal 2: 4
   Greater than or equal 2: 9
   Greater than 2: 6
*/
```

> [!note] ➕ Frequency of `x`
> `count of x = upper_bound(x) - lower_bound(x)` (= `4 - 1 = 3` above).

---

## 3. Correctness and Monotonicity

**How can we guarantee binary search always returns the right answer?**

- **Correctness:** making sure the algorithm always returns the right answer.
- **Monotonicity:** the condition moves in **one direction only**.

### What is a monotonic function?

| Type | Meaning |
|---|---|
| Strictly increasing | always goes up |
| Strictly decreasing | always goes down |
| Non-decreasing | goes up or stays flat, never down |
| Non-increasing | goes down or stays flat, never up |

### Why binary search works: the boolean view

Evaluate a yes/no check over the search space. If it is monotonic, the values look like one of these:

```
Always NON-INCREASING :  T T T T F F F F F F   → find the LAST  TRUE
Always NON-DECREASING :  F F F F F T T T T T   → find the FIRST TRUE
```

Binary search finds the **boundary** between `F` and `T`. At each `mid`, one check lets you discard half the space *with certainty*, because everything on the far side of the boundary has the same value.

> [!success] The Golden Rule
> **If your function is monotonic → you can apply Binary Search.**

### ➕ Two templates

**First TRUE** (`F F F T T T`):

```cpp
int l = lo, r = hi, ans = -1;
while (l <= r) {
    int mid = l + (r - l) / 2;
    if (check(mid)) { ans = mid; r = mid - 1; }   // try to go smaller
    else            { l = mid + 1; }
}
```

**Last TRUE** (`T T T F F F`):

```cpp
int l = lo, r = hi, ans = -1;
while (l <= r) {
    int mid = l + (r - l) / 2;
    if (check(mid)) { ans = mid; l = mid + 1; }   // try to go bigger
    else            { r = mid - 1; }
}
```

> [!tip] Lower bound / upper bound are just "first TRUE" with specific checks
> - lower bound: `check(i) = a[i] >= x`
> - upper bound: `check(i) = a[i] > x`

---

## 4. Binary Search on Answers

Instead of searching an **array**, search the **range of possible answers**. You never build the array; you only need a function `can(x)` that says whether `x` is feasible.

### The 3 ingredients (from the "Binary search" summary slide)

1. **Search space** `(L, R)`: smallest and largest possible answers.
2. **Boolean function** check of `mid`: is `mid` good enough?
3. **Monotonic**: if `mid` works, then everything larger (or smaller) also works.

### Problem: pages of a book

You have `n` pages. You can read **at most `k` pages per day**. Find the **minimum number of days** to finish.

- `n = 23, k = 5` → `5`
- `n = 9,  k = 3` → `3`

**Why it is monotonic:** if you can finish in `d` days, you can finish in `d+1` days. So `can(d)` is `F F F T T T`, and we want the **first TRUE**.

```cpp
#include <bits/stdc++.h>
using namespace std;

bool can(int days, int n, int k) {
    return 1LL * days * k >= n;
}

int main() {
    long long n, k;
    cin >> n >> k;
    int l = 1, r = n, ans = n;
    while (l <= r) {
        int mid = l + (r - l) / 2;
        if (can(mid, n, k)) {
            ans = mid;     // feasible
            r = mid - 1;   // try smaller
        } else {
            l = mid + 1;   // need more days
        }
    }
    cout << ans << "\n";
    return 0;
}
```

> [!note] ➕ This one has a closed form
> The answer is just `⌈n / k⌉`. It is used as a teaching example because the *structure* (search space + `can()` + monotonic) is exactly what you will reuse on harder problems.

> [!warning] ➕ Overflow
> `1LL * days * k` casts to `long long` before multiplying. Without it, `days * k` can overflow `int`.

### Problem: Codeforces, *Burning Midnight Oil* (Problem B)

Vasya writes `v` lines of code, then `⌊v/k⌋`, then `⌊v/k²⌋`, and so on, until the value becomes `0` and he falls asleep. Find the **minimum `v`** such that he writes **at least `n`** lines.

- Input: `1 ≤ n ≤ 10⁹`, `2 ≤ k ≤ 10`.
- `7 2` → `4` (4 + 2 + 1 = 7)
- `59 9` → `54` (54 + 6 + 0 = 60 ≥ 59)

**➕ Solution:** bigger `v` never writes fewer lines, so it is monotonic: `F F F T T T`. Search `v ∈ [1, n]` for the first `v` with `total(v) >= n`.

```cpp
#include <bits/stdc++.h>
using namespace std;

bool can(long long v, long long n, long long k) {
    long long total = 0, p = 1;          // p = k^0, k^1, ...
    while (v / p > 0) {
        total += v / p;
        p *= k;
    }
    return total >= n;
}

int main() {
    long long n, k;
    cin >> n >> k;
    long long l = 1, r = n, ans = n;
    while (l <= r) {
        long long mid = l + (r - l) / 2;
        if (can(mid, n, k)) { ans = mid; r = mid - 1; }
        else                { l = mid + 1; }
    }
    cout << ans << "\n";
}
```

Complexity: `O(log n · log_k n)`.

### ➕ Recipe for "binary search on the answer" problems

1. Spot the words **"minimum possible maximum"**, **"maximum possible minimum"**, **"smallest x such that…"**, **"largest x such that…"**.
2. Decide the search range `[L, R]`.
3. Write `can(x)` (usually a greedy `O(n)` check).
4. Confirm monotonicity (`x` works ⇒ `x+1` works, or the reverse).
5. Pick **first TRUE** or **last TRUE** template.

---

## 5. Binary Search on Real Numbers

Sometimes the answer is **continuous** (a fraction / `double`).

### The problem with `while (l <= r)`

With integers, `l` and `r` are discrete, so they eventually cross. With doubles:

> `l` and `r` **might never become exactly equal**, and floating-point issues can cause **infinite loops**.

### Two solutions

**1. Use an EPS value**

```cpp
while (r - l > EPS) { ... }   // e.g. EPS = 1e-9
```

**2. Use a fixed number of iterations**

```cpp
for (int i = 0; i < 100; i++) { ... }
```

> [!tip] ➕ Which to prefer?
> A fixed iteration count (60 to 100) is the safest in contests. It avoids precision traps where `EPS` is too small for the magnitude of the numbers. Each iteration halves the interval, so 100 iterations shrinks it by about `2⁻¹⁰⁰`, far more than `double` can represent.

### ➕ Template

```cpp
double l = 0, r = 1e9;
for (int it = 0; it < 100; it++) {
    double mid = (l + r) / 2;
    if (check(mid)) l = mid;   // maximizing: keep the good side
    else            r = mid;
}
cout << fixed << setprecision(6) << l << "\n";
```

(Note: no `±1` here, since `mid` is a real number.)

### Problem: SPOJ **PIE**

You have `N` cylindrical pies (height 1, different radii) and `F` friends. Everyone (friends **and you**, so `F + 1` people) gets an equal-size piece. A piece must come from **one** pie (no gluing). Leftovers are wasted. Find the **largest possible piece volume**.

- Input: `T` test cases; each has `N F` (`1 ≤ N, F ≤ 10000`) and `N` radii (`1 ≤ rᵢ ≤ 10000`).
- Output: the max volume with absolute error ≤ `10⁻³`.
- Sample answers: `25.1327`, `3.1416`, `50.2655`.

**➕ Solution**

- Volume of pie `i` = `π · rᵢ²` (height is 1).
- `can(V)`: `Σ ⌊ π rᵢ² / V ⌋ ≥ F + 1`.
- If volume `V` works, any smaller volume also works → `T T T F F F` → find the **last TRUE**.
- Search `V ∈ [0, max(π rᵢ²)]`.

```cpp
#include <bits/stdc++.h>
using namespace std;
const double PI = acos(-1.0);

int main() {
    int T; cin >> T;
    while (T--) {
        int n, f; cin >> n >> f;
        f++;                                  // friends + me
        vector<double> area(n);
        double hi = 0;
        for (auto &x : area) {
            int r; cin >> r;
            x = PI * r * r;
            hi = max(hi, x);
        }
        double lo = 0;
        for (int it = 0; it < 100; it++) {
            double mid = (lo + hi) / 2;
            long long cnt = 0;
            for (double a : area) cnt += (long long)(a / mid);
            if (cnt >= f) lo = mid;           // enough pieces → try bigger
            else          hi = mid;
        }
        cout << fixed << setprecision(4) << lo << "\n";
    }
}
```

> [!warning] ➕ Classic traps
> - Don't forget **you** are one of the `F + 1` people.
> - `mid` can be tiny; guard against division by `0` (starting `lo = 0` is fine because `mid > 0` after the first step).

---

## 6. Interactive Problems

In an interactive problem the input is **not given up front**. You talk to a judge program by printing **queries** and reading **responses**.

> [!danger] Must-know rules
> - **Flush** after every output: `cout << ... << endl;` (endl flushes) or `fflush(stdout)` / `cout.flush()`.
> - Never print extra debug text to stdout (use `cerr`).
> - Respect the **query limit**; exceeding it is a Wrong Answer.
> - Stop immediately after printing the final answer.

### Problem from the slides: guess the hidden number

- A hidden integer in `[1, 1 000 000]`.
- You may query any `x ∈ [1, 10⁶]`. The judge replies:
  - `"<"` if hidden `< x`
  - `">="` if hidden `≥ x`
- When sure, print `! x` and terminate.
- At most **25 queries** (not counting the final answer).

**Why 25 is enough:** `⌈log₂(10⁶)⌉ = 20 ≤ 25`.

**➕ Solution:** the response is a monotonic predicate on `x` (`">="` for all `x ≤ hidden`, `"<"` after). We want the **last `x` with `">="`**, which is the hidden number.

```cpp
#include <bits/stdc++.h>
using namespace std;

int main() {
    int l = 1, r = 1000000;
    while (l < r) {
        int mid = l + (r - l + 1) / 2;       // upper mid → avoids infinite loop
        cout << mid << endl;                  // endl flushes
        string res; cin >> res;
        if (res == ">=") l = mid;             // hidden >= mid
        else             r = mid - 1;         // hidden <  mid
    }
    cout << "! " << l << endl;
}
```

> [!tip] ➕ Upper vs lower mid
> When you do `l = mid` (not `mid + 1`), use the **upper** mid `(l + r + 1) / 2`. Otherwise when `r = l + 1`, `mid == l` and the loop never ends.

---

## ➕ Cheat Sheet

| Situation | What to do |
|---|---|
| Is `x` in the sorted array? | `binary_search` |
| Position of first `≥ x` | `lower_bound` |
| Position of first `> x` | `upper_bound` |
| Count of `x` | `upper_bound - lower_bound` (or `equal_range`) |
| First/last occurrence | `lower_bound` / `upper_bound - 1` |
| Minimize/maximize something with a feasibility check | binary search on the answer |
| Answer is real | 100 iterations (or EPS) |
| Interactive guess | binary search + flush |

**Loop invariants to remember**

- `while (l <= r)` with `r = mid - 1` / `l = mid + 1`: search space is `[l, r]` (inclusive).
- `while (l < r)` with `r = mid` / `l = mid + 1`: search space is `[l, r)` or converges to one point (first TRUE).
- `l = mid` needs the **upper** mid.

**Common bugs**

- [ ] Unsorted input.
- [ ] `(l + r)` overflow.
- [ ] Infinite loop from `l = mid` with lower mid.
- [ ] Non-monotonic `check()`.
- [ ] Wrong initial range (answer outside `[L, R]`).
- [ ] Forgetting `long long` in `can()`.
- [ ] Dereferencing `end()`.

**Python equivalents (`bisect`)**

```python
from bisect import bisect_left, bisect_right
bisect_left(a, x)    # lower_bound
bisect_right(a, x)   # upper_bound
```

---
## Summary

1. Binary search = repeatedly halve the search space → `O(log n)`.
2. `lower_bound` = first `≥ x`; `upper_bound` = first `> x`.
3. It works whenever the condition is **monotonic** (`F…F T…T` or `T…T F…F`).
4. You can binary search the **answer** itself using a `can(x)` function.
5. For doubles, use **EPS** or a **fixed iteration count**.
6. For interactive problems, always **flush** and mind the query limit.
