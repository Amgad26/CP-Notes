# Number Theory 1

> [!abstract] Today's agenda (from the slides)
> 1. [[#1. Divisors]]
> 2. [[#2. Prime Check]]
> 3. [[#3. Prime Factorization]]
> 4. [[#4. Sieve]] (+ [[#Linear Sieve]])
>
> Plus: [[#Quiz Time]], [[#Problems]], and [[#Extras (not in the slides)]].

**Complexity cheat table**

| Task | Naive | Better |
|---|---|---|
| All divisors of `n` | $O(n)$ (limit ≈ 1e7) | $O(\sqrt n)$ |
| Is `n` prime? | $O(n)$ | $O(\sqrt n)$ |
| Prime factorization of `n` | $O(n)$ | $O(\sqrt n)$ |
| Primality of many numbers up to `N` | $O(q\sqrt N)$ | Sieve $O(N\log\log N)$, then $O(1)$ per query |
| Sieve | – | Linear sieve $O(N)$ |

---

## 1. Divisors

### Naive approach
Try every `i` from 1 to `n`; if `n % i == 0`, it's a divisor.

- **Time:** $O(n)$
- **Limitation:** `n` at most about $10^7$.

> [!question] Is there a better approach?
> Let's find a pattern. Take `n = 12`, divisors: 1 2 3 4 6 12.

### The pattern: divisors come in pairs
Divisors of 12 pair up so that the product is 12:

$$1\leftrightarrow 12,\quad 2\leftrightarrow 6,\quad 3\leftrightarrow 4$$

If $i$ divides $n$, then so does $n/i$. One of the two is always $\le \sqrt n$. So we only loop $i$ up to $\sqrt n$ and collect **both** $i$ and $n/i$.

### Why it's better
Loop runs while `i * i <= n`, so it executes at most $\sqrt n$ times → **$O(\sqrt n)$**. For $n=10^{12}$ that's $10^6$ steps instead of $10^{12}$.

### Code (first version – has a subtle bug)
```cpp
vector<int> get_divisors(int n) {
    vector<int> divisors;
    for (int i = 1; i * i <= n; i++) {
        if (n % i == 0) {
            divisors.push_back(i);
            divisors.push_back(n / i);   // duplicates when i*i == n !
        }
    }
    return divisors;
}
```

### Code (fixed – what the slides end up with)
```cpp
vector<int> get_divisors(int n) {
    vector<int> divisors;
    for (int i = 1; i * i <= n; i++) {
        if (n % i == 0) {
            divisors.push_back(i);
            if (i * i != n) {            // don't add the square root twice
                divisors.push_back(n / i);
            }
        }
    }
    return divisors;                      // unsorted: small ones ascending, big ones descending
}
```

> [!warning] Practical notes
> - Use `long long` for `n` and `i` when `n` can be near $2^{31}$ or larger; `i * i` can overflow `int`.
> - Output is not sorted. Call `sort(divisors.begin(), divisors.end())` if the order matters.

### Pop quiz: is the number of divisors always even? Why?
> [!success]- Answer
> **No – it's even unless `n` is a perfect square.** Divisors pair up as $(i,\ n/i)$. The only way a divisor has no *different* partner is when $i = n/i$, i.e. $i=\sqrt n$. So perfect squares have an **odd** number of divisors (e.g. 36 → 1,2,3,4,6,9,12,18,36 = 9 divisors). This is exactly why the code has the `i * i != n` check.

---

## 2. Prime Check

A **prime** is an integer $>1$ with exactly two positive divisors: 1 and itself.

Idea: if `n` has any divisor other than 1 and `n`, it has one in $[2,\sqrt n]$ (because divisors come in pairs, see above). So test only up to $\sqrt n$.

```cpp
bool is_prime(int n) {
    if (n < 2) return false;                 // 0 and 1 are not prime
    for (int i = 2; i * i <= n; i++) {
        if (n % i == 0) return false;
    }
    return true;
}
```
**Time:** $O(\sqrt n)$.

> [!tip] Edge cases
> `n = 0, 1` → not prime. `n = 2` → prime (loop doesn't run). `n = 4` → caught at `i = 2` because `2*2 <= 4`; that's why the condition is `<=` and not `<`.

---

## 3. Prime Factorization

Write `n` as a product of primes: $n = p_1^{a_1}\,p_2^{a_2}\cdots p_k^{a_k}$.

### Trace for 12 (from the slides)
| divisor tried | value of n | step |
|---|---|---|
| 2 | 12 | 12 / 2 = 6 |
| 2 | 6 | 6 / 2 = 3 |
| 3 | 3 | 3 / 3 = 1 |
|  | 1 | stop |

Result: $12 = 2\cdot 2\cdot 3 = 2^2\cdot 3$.

### Code
```cpp
vector<int> prime_factorization(int n) {
    vector<int> prime_factors;
    for (int i = 2; i * i <= n; i++) {
        while (n % i == 0) {
            prime_factors.push_back(i);
            n /= i;
        }
    }
    if (n > 1)                         // leftover is a prime > sqrt(original n)
        prime_factors.push_back(n);
    return prime_factors;
}
```

### Why it works / time complexity
- Dividing out each factor completely means that when `i` reaches a composite number, its prime factors were already removed, so only primes ever divide `n`. No primality test needed.
- After the loop, whatever remains (`n > 1`) is a single prime larger than $\sqrt{n}$; there can be at most one such prime factor.
- **Time:** $O(\sqrt n)$.

### Useful formulas from the factorization
Given $n=\prod p_i^{a_i}$:

| Quantity | Formula |
|---|---|
| Number of divisors $d(n)$ | $\prod (a_i+1)$ |
| Sum of divisors $\sigma(n)$ | $\prod \dfrac{p_i^{a_i+1}-1}{p_i-1}$ |
| Number of **even** divisors | force at least one 2: $a_2\cdot\prod_{p\ne 2}(a_p+1)$ |
| Number of distinct primes | $k$ |

### Quiz Time
From the slides, with worked answers:

1. **How many factors (divisors) does 24750 have?**
   $24750 = 2\cdot 3^2\cdot 5^3\cdot 11$ → $(1+1)(2+1)(3+1)(1+1) = \mathbf{48}$
2. **How many even divisors does 168 have?**
   $168 = 2^3\cdot 3\cdot 7$ → must take at least one 2: $3\cdot(1+1)(1+1)=\mathbf{12}$
3. **How many consecutive integers between `m` and `n`?** (inclusive) → $\mathbf{n-m+1}$
4. **Multiples of 7 from 1 to 100?** → $\lfloor 100/7\rfloor = \mathbf{14}$ (7·1 … 7·14 = 98)
5. **Trailing zeros of 78!** – zeros come from pairs (2,5); 5s are the bottleneck:
   $\lfloor 78/5\rfloor+\lfloor 78/25\rfloor = 15+3 = \mathbf{18}$
6. **Trailing zeros of 1321!**
   $\lfloor 1321/5\rfloor+\lfloor 1321/25\rfloor+\lfloor 1321/125\rfloor+\lfloor 1321/625\rfloor = 264+52+10+2=\mathbf{328}$

> [!info] General rule (Legendre)
> Power of prime $p$ in $n!$: $\displaystyle \sum_{k\ge1}\left\lfloor \frac{n}{p^k}\right\rfloor$. Trailing zeros of $n!$ = power of 5 in $n!$.

---

## 4. Sieve

### The problem: prime check with queries
If you have up to $q$ queries, each asking "is $n_i$ prime?", doing $O(\sqrt n)$ per query is too slow (e.g. $q,n\le 10^6$ → about $10^9$ operations).

> [!question] What do we need? → **Preprocessing.**
> Compute primality of *every* number up to `N` once, then answer each query in $O(1)$.

### Sieve of Eratosthenes – the idea
1. Assume every number from 2 to `N` is prime (all `true`). 0 and 1 are **not** prime.
2. Take the smallest number still marked `true` → it's prime.
3. Mark **all its multiples** as `false` (not prime).
4. Move to the next number. If it's `false`, skip it. If `true`, repeat step 3.
5. At the end, the array tells you which numbers are prime.

Walk-through of the slides' idea:
- `2` is true → prime → cross out 4, 6, 8, 10, 12, …
- `3` is true → prime → cross out 6, 9, 12, …
- `4` is false → not prime → skip
- `5` is true → prime → cross out 10, 15, …
- … and so on; the array is done.

| n | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| after init | T | T | T | T | T | T | T | T | T | T | T |
| after 2 | T | T | **F** | T | **F** | T | **F** | T | **F** | T | **F** |
| after 3 | T | T | F | T | F | T | F | **F** | F | T | F |
| final | **P** | **P** | – | **P** | – | **P** | – | – | – | **P** | – |

### Code (as in the slides)
```cpp
vector<bool> sieve(int n) {
    vector<bool> is_prime(n, true);
    is_prime[0] = is_prime[1] = false;
    for (int i = 2; i <= n; i++) {
        if (is_prime[i]) {
            for (int j = i + i; j <= n; j += i) {
                is_prime[j] = false;
            }
        }
    }
    return is_prime;
}
```

> [!bug] Careful
> The slide allocates `is_prime(n, true)` but the loops go to `j <= n`, so index `n` is out of range. Allocate **`n + 1`** elements.

### Cleaner / faster version (my addition)
```cpp
vector<bool> sieve(int n) {
    vector<bool> is_prime(n + 1, true);
    is_prime[0] = false;
    if (n >= 1) is_prime[1] = false;
    for (long long i = 2; i * i <= n; i++) {          // only up to sqrt(n)
        if (is_prime[i]) {
            for (long long j = i * i; j <= n; j += i)  // start at i*i
                is_prime[j] = false;
        }
    }
    return is_prime;
}
```
Why the two tweaks are valid:
- **Start at `i*i`:** any smaller multiple $i\cdot k$ with $k<i$ has a smaller prime factor and was already crossed out.
- **Stop at $\sqrt n$:** every composite $\le n$ has a prime factor $\le\sqrt n$, so it's crossed out by then.

### Time complexity
$$O(N\log\log N)$$
Because the work is $N\left(\tfrac12+\tfrac13+\tfrac15+\cdots\right)=N\sum_{p\le N}\tfrac1p \approx N\log\log N$. In practice it's nearly linear.

**Memory:** $O(N)$ (use `vector<bool>` or a bitset to keep it small).

### Linear Sieve
Goal: make every composite get crossed out **exactly once**, so total work is **$O(N)$**.

Idea: for each `i`, cross out `i * p` only for primes `p ≤ lp[i]` (`lp` = least prime factor). Then `i*p` is marked by its smallest prime factor `p` only.

```cpp
const int N = 1e6 + 5;
vector<int> primes;
int lp[N];                       // least prime factor, 0 = not yet set

void linear_sieve(int n) {
    for (int i = 2; i <= n; i++) {
        if (lp[i] == 0) {        // never marked -> prime
            lp[i] = i;
            primes.push_back(i);
        }
        for (int p : primes) {
            if (p > lp[i] || 1LL * i * p > n) break;
            lp[i * p] = p;       // p is the smallest prime factor of i*p
        }
    }
}
```
- **Time:** $O(N)$ (each composite is set once).
- **Bonus:** `lp[]` lets you factorize any `x ≤ N` in $O(\log x)$:

```cpp
vector<int> fast_factorize(int x) {
    vector<int> f;
    while (x > 1) { f.push_back(lp[x]); x /= lp[x]; }
    return f;
}
```

---

## Problems

| # | Problem | Idea | Complexity |
|---|---|---|---|
| 1 | **Divisor Summation** – given $n\le 500000$ (about 200000 test cases), print the sum of all proper divisors (strictly less than `n`). e.g. 20 → 1+2+4+5+10 = 22 | Precompute for all `n` at once (sieve-style, see below) | $O(N\log N)$ pre + $O(1)$/query |
| 2 | **T-primes** (Codeforces 230B) – a number is T-prime if it has exactly **3** divisors. $n\le10^5$ numbers, each $\le10^{12}$ | A number has exactly 3 divisors iff it's $p^2$ for a prime `p`. Sieve to $10^6$, check `x` is a perfect square and `sqrt(x)` is prime | $O(N\log\log N)$ + $O(1)$/query |
| 3 | **Almost Prime** (Codeforces 26A) – count numbers in $[1,n]$, $n\le3000$, with **exactly two distinct** prime divisors (6, 18, 24 yes; 4, 8, 9, 42 no) | For each number count distinct primes via factorization | $O(n\sqrt n)$ is fine |
| 4 | **Is it Prime (hard version)** – $q\le10^6$ queries, each $n_i\le10^6$; print YES/NO | Sieve once up to $10^6$, answer each query in $O(1)$ | $O(N\log\log N + q)$ |

> [!note] The slides only show screenshots of the problem pages (the links aren't extractable from the PDF). The Codeforces IDs above are from my own knowledge, so double-check them; the other two I haven't tied to a specific judge.

### Solutions (sketches)

**1) Divisor Summation**
```cpp
const int N = 500000;
long long s[N + 1];
// sum of PROPER divisors: each i contributes to its multiples 2i, 3i, ...
for (int i = 1; i <= N; i++)
    for (int j = 2 * i; j <= N; j += i)
        s[j] += i;
// answer for n is s[n]   (s[1] = 0)
```
Remember fast I/O (`ios::sync_with_stdio(false); cin.tie(nullptr);`) because there are ~200000 queries.

**2) T-primes**
```cpp
// after sieve up to 1e6
long long x; cin >> x;
long long r = sqrtl(x);
while (r * r < x) r++;            // fix floating point error
while (r * r > x) r--;
cout << (r * r == x && is_prime[r] ? "YES" : "NO") << "\n";
```
Examples: 4 → YES (1,2,4), 5 → NO (1,5), 6 → NO (1,2,3,6).

**3) Almost Prime**
```cpp
int cnt = 0;
for (int x = 2; x <= n; x++) {
    int y = x, distinct = 0;
    for (int p = 2; p * p <= y; p++) {
        if (y % p == 0) {
            distinct++;
            while (y % p == 0) y /= p;
        }
    }
    if (y > 1) distinct++;
    if (distinct == 2) cnt++;
}
cout << cnt;
```
Checks: n = 10 → {6, 10} = 2; n = 21 → 8 (matches the sample in the statement).

**4) Is it Prime (hard)**
```cpp
auto is_prime = sieve(1000000);
int q; cin >> q;
while (q--) { int x; cin >> x; cout << (is_prime[x] ? "YES\n" : "NO\n"); }
```

---

## Extras (not in the slides)

### Quick facts to remember
- There are infinitely many primes; roughly $N/\ln N$ primes up to $N$ (about 78 498 below $10^6$).
- Every integer $>1$ has a **unique** prime factorization (Fundamental Theorem of Arithmetic).
- Every composite $n$ has a prime factor $\le\sqrt n$.
- Divisor count $d(n)$ is odd ⇔ $n$ is a perfect square.
- Max divisors for $n\le10^6$ is 240 (720720); for $n\le10^9$ it's 1344, so "loop over divisors" is cheap.

### Which method do I use?
```mermaid
flowchart TD
    Q{What do I need?} --> A[One number n, n up to ~1e12]
    Q --> B[Many numbers, all <= N, N up to ~1e7]
    A --> A1[sqrt n loop: divisors / prime check / factorization]
    B --> B1[Sieve once]
    B1 --> B2[is_prime array: O1 prime check]
    B1 --> B3[lp array from linear sieve: fast factorization]
    B1 --> B4[Sum / count of divisors for all n: harmonic-style loop]
```

### Counting divisors for **all** numbers up to N
```cpp
vector<int> cnt(N + 1, 0);
for (int i = 1; i <= N; i++)
    for (int j = i; j <= N; j += i)
        cnt[j]++;                   // O(N log N)
```

### Segmented sieve (when `N` is huge but the range is small)
To find primes in $[L,R]$ with $R$ up to $10^{12}$ and $R-L\le10^6$: sieve primes up to $\sqrt R$, then use them to cross out multiples inside $[L,R]$.