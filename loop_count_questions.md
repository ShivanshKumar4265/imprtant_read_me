# 100 Loop Execution Count Questions
### From Basic to Advanced | Independent & Dependent Loops
---

> **How to Use:** All 100 questions are listed first. Detailed answers with full explanation are at the bottom.
> **Goal:** Count how many times `printf` (or the innermost statement) executes.

---

## SECTION A — Single Loop (Basic) [Q1–Q20]

**Q1.**
```c
for (i = 1; i <= 10; i++)
    printf("X");
```

**Q2.**
```c
for (i = 0; i < 10; i++)
    printf("X");
```

**Q3.**
```c
for (i = 1; i <= n; i++)
    printf("X");
```

**Q4.**
```c
for (i = 1; i <= n; i = i + 2)
    printf("X");
```

**Q5.**
```c
for (i = 1; i <= n; i = i * 2)
    printf("X");
```

**Q6.**
```c
for (i = n; i >= 1; i--)
    printf("X");
```

**Q7.**
```c
for (i = n; i >= 1; i = i / 2)
    printf("X");
```

**Q8.**
```c
for (i = 1; i <= n; i = i * 3)
    printf("X");
```

**Q9.**
```c
for (i = 2; i <= n; i = i * 2)
    printf("X");
```

**Q10.**
```c
for (i = 1; i * i <= n; i++)
    printf("X");
```

**Q11.**
```c
for (i = 1; i <= n; i = i + k)
    printf("X");   // k is a constant
```

**Q12.**
```c
for (i = 0; i < n; i = i + 3)
    printf("X");
```

**Q13.**
```c
for (i = n; i > 0; i = i - 2)
    printf("X");
```

**Q14.**
```c
for (i = 1; i <= n * n; i++)
    printf("X");
```

**Q15.**
```c
for (i = 1; i <= n; i = i * i)
    printf("X");   // n >= 2
```

**Q16.**
```c
int i = 1;
while (i <= n)
{
    printf("X");
    i = i * 2;
}
```

**Q17.**
```c
int i = n;
while (i > 1)
{
    printf("X");
    i = i / 2;
}
```

**Q18.**
```c
for (i = 1; i <= n; i++)
{
    printf("X");
    printf("Y");
}
```

**Q19.**
```c
for (i = 1; i <= 100; i = i + 10)
    printf("X");
```

**Q20.**
```c
for (i = 1; i <= n; i++)
    if (i % 2 == 0)
        printf("X");
```

---

## SECTION B — Independent Nested Loops [Q21–Q45]

**Q21.**
```c
for (i = 1; i <= n; i++)
    for (j = 1; j <= n; j++)
        printf("X");
```

**Q22.**
```c
for (i = 1; i <= n; i++)
    for (j = 1; j <= m; j++)
        printf("X");
```

**Q23.**
```c
for (i = 1; i <= n; i++)
    for (j = 1; j <= 10; j++)
        printf("X");
```

**Q24.**
```c
for (i = 1; i <= n; i++)
    for (j = 1; j <= n; j++)
        for (k = 1; k <= n; k++)
            printf("X");
```

**Q25.**
```c
for (i = 1; i <= n; i = i * 2)
    for (j = 1; j <= n; j++)
        printf("X");
```

**Q26.**
```c
for (i = 1; i <= n; i++)
    for (j = 1; j <= n; j = j * 2)
        printf("X");
```

**Q27.**
```c
for (i = 1; i <= n; i = i * 2)
    for (j = 1; j <= n; j = j * 2)
        printf("X");
```

**Q28.**
```c
for (i = 1; i <= n; i++)
    for (j = 1; j <= n; j++)
        for (k = 1; k <= n; k = k * 2)
            printf("X");
```

**Q29.**
```c
for (i = 1; i <= n; i = i * 2)
    for (j = 1; j <= n; j++)
        for (k = 1; k <= n; k++)
            printf("X");
```

**Q30.**
```c
for (i = 1; i <= n; i++)
    for (j = i; j <= n; j++)  // j starts at i (THIS IS DEPENDENT — preview!)
        printf("X");
```
> *(Note: This is actually a dependent loop — sneak peek before Section C)*

**Q31.**
```c
for (i = 0; i < n; i++)
    for (j = 0; j < n; j++)
        for (k = 0; k < n; k++)
            for (l = 0; l < n; l++)
                printf("X");
```

**Q32.**
```c
for (i = 1; i <= n; i = i * 2)
    for (j = 1; j <= i; j++)    // dependent
        printf("X");
```

**Q33.**
```c
for (i = 1; i <= n; i++)
    for (j = 1; j * j <= n; j++)
        printf("X");
```

**Q34.**
```c
for (i = 1; i <= n; i = i + 2)
    for (j = 1; j <= n; j = j + 2)
        printf("X");
```

**Q35.**
```c
for (i = 1; i <= n; i++)
    for (j = 1; j <= n; j++)
        if (i == j)
            printf("X");
```

**Q36.**
```c
for (i = 1; i <= n; i++)
    for (j = 1; j <= n; j++)
        if (i != j)
            printf("X");
```

**Q37.**
```c
for (i = 1; i <= n; i++)
{
    for (j = 1; j <= n; j++)
        printf("X");
    for (k = 1; k <= n; k++)
        printf("Y");
}
```

**Q38.**
```c
for (i = 1; i <= n; i++)
    for (j = 1; j <= n; j = j * 2)
        for (k = 1; k <= n; k = k * 2)
            printf("X");
```

**Q39.**
```c
for (i = 1; i <= n; i = i * 2)
    for (j = 1; j <= n; j = j * 2)
        for (k = 1; k <= n; k++)
            printf("X");
```

**Q40.**
```c
for (i = 1; i <= n; i++)
    for (j = n; j >= 1; j--)
        printf("X");
```

**Q41.**
```c
for (i = 1; i <= n; i = i * 2)
    for (j = n; j >= 1; j = j / 2)
        printf("X");
```

**Q42.**
```c
for (i = 1; i <= n; i++)
    for (j = 1; j <= n; j++)
        for (k = j; k <= n; k++)   // dependent: k starts at j
            printf("X");
```

**Q43.**
```c
for (i = 1; i <= 3; i++)
    for (j = 1; j <= 3; j++)
        for (k = 1; k <= 3; k++)
            printf("X");
```

**Q44.**
```c
for (i = 1; i <= n; i++)
    for (j = 1; j <= n; j = j + i)  // dependent: increment is i
        printf("X");
```

**Q45.**
```c
for (i = 2; i <= n; i = i * i)
    printf("X");
```

---

## SECTION C — Dependent Nested Loops [Q46–Q75]

**Q46.**
```c
for (i = 1; i <= n; i++)
    for (j = 1; j <= i; j++)
        printf("X");
```

**Q47.**
```c
for (i = 1; i <= n; i++)
    for (j = i; j <= n; j++)
        printf("X");
```

**Q48.**
```c
for (i = 1; i <= n; i++)
    for (j = 1; j <= i; j++)
        for (k = 1; k <= j; k++)
            printf("X");
```

**Q49.**
```c
for (i = 1; i <= n; i++)
    for (j = 1; j <= i * i; j++)
        printf("X");
```

**Q50.**
```c
for (i = 1; i <= n; i++)
    for (j = i; j <= n; j++)
        for (k = i; k <= j; k++)
            printf("X");
```

**Q51.**
```c
for (i = 1; i <= n; i++)
    for (j = 1; j < i; j++)
        printf("X");
```

**Q52.**
```c
for (i = 0; i < n; i++)
    for (j = 0; j < i; j++)
        printf("X");
```

**Q53.**
```c
for (i = 1; i <= n; i++)
    for (j = i; j > 0; j--)
        printf("X");
```

**Q54.**
```c
for (i = 1; i <= n; i++)
    for (j = 1; j <= n - i + 1; j++)
        printf("X");
```

**Q55.**
```c
for (i = 1; i <= n; i++)
    for (j = 1; j <= n / i; j++)
        printf("X");
```

**Q56.**
```c
for (i = 1; i <= n; i = i * 2)
    for (j = 1; j <= i; j++)
        printf("X");
```

**Q57.**
```c
for (i = n; i >= 1; i = i / 2)
    for (j = 1; j <= i; j++)
        printf("X");
```

**Q58.**
```c
for (i = 1; i <= n; i++)
    for (j = 1; j * j <= i; j++)
        printf("X");
```

**Q59.**
```c
for (i = 1; i <= n; i++)
    for (j = 2; j <= i; j = j * 2)
        printf("X");
```

**Q60.**
```c
for (i = 1; i <= n; i++)
    for (j = i; j <= n; j = j + i)
        printf("X");
```

**Q61.**
```c
for (i = 1; i <= n; i++)
    for (j = 1; j <= i; j++)
        if (j % 2 == 0)
            printf("X");
```

**Q62.**
```c
for (i = 1; i <= n; i++)
{
    for (j = 1; j <= i; j++)
        printf("X");
    printf("\n");
}
```

**Q63.**
```c
for (i = 1; i <= n; i++)
    for (j = 1; j <= 2 * i - 1; j++)
        printf("X");
```

**Q64.**
```c
for (i = 1; i <= n; i++)
    for (j = n; j >= i; j--)
        printf("X");
```

**Q65.**
```c
for (i = 1; i <= n; i++)
    for (j = 1; j <= i; j++)
        for (k = 1; k <= n; k++)
            printf("X");
```

**Q66.**
```c
for (i = 1; i <= n; i++)
    for (j = i; j <= n; j++)
        for (k = j; k <= n; k++)
            printf("X");
```

**Q67.**
```c
for (i = 1; i <= n; i = i * 2)
    for (j = 1; j <= n / i; j++)
        printf("X");
```

**Q68.**
```c
for (i = 1; i <= n; i++)
    for (j = 1; j <= i; j = j * 2)
        printf("X");
```

**Q69.**
```c
for (i = 1; i <= n; i++)
    for (j = i; j <= n; j++)
        for (k = 1; k <= n; k = k * 2)
            printf("X");
```

**Q70.**
```c
for (i = 1; i <= n; i++)
    for (j = 1; j <= n; j++)
        for (k = 1; k <= i + j; k++)
            printf("X");
```

**Q71.**
```c
for (i = 1; i <= n; i++)
    for (j = i * i; j <= n; j++)
        printf("X");
```

**Q72.**
```c
for (i = 1; i * i <= n; i++)
    for (j = 1; j <= n / i; j++)
        printf("X");
```

**Q73.**
```c
for (i = 1; i <= n; i++)
    for (j = 1; j <= n; j++)
        for (k = 1; k <= j; k++)
            printf("X");
```

**Q74.**
```c
for (i = 1; i <= n; i++)
    for (j = 1; j <= i; j++)
        for (k = j; k <= i; k++)
            printf("X");
```

**Q75.**
```c
for (i = 1; i <= n; i = i * 3)
    for (j = 1; j <= i; j++)
        printf("X");
```

---

## SECTION D — Tricky, Mixed & Advanced [Q76–Q100]

**Q76.**
```c
for (i = 1; i <= n; i++)
    for (j = 1; j <= n; j++)
        for (k = 1; k <= n; k++)
            if (i + j + k == n)
                printf("X");
```

**Q77.**
```c
i = 1;
while (i <= n)
{
    j = 1;
    while (j <= i)
    {
        printf("X");
        j = j * 2;
    }
    i++;
}
```

**Q78.**
```c
for (i = 1; i <= n; i++)
{
    j = i;
    while (j > 0)
    {
        printf("X");
        j = j / 2;
    }
}
```

**Q79.**
```c
for (i = 1; i <= n; i++)
    for (j = 1; j <= n; j++)
        for (k = i; k <= j; k++)    // runs only when i <= j
            printf("X");
```

**Q80.**
```c
// Classic from image: outer triples, inner is i..n
for (i = 1; i <= n; i = i * 3)
    for (j = i; j <= n; j++)
        printf("X");
```

**Q81.**
```c
for (i = 1; i <= n; i++)
    for (j = 1; j <= n; j++)
        if (i * j <= n)
            printf("X");
```

**Q82.**
```c
for (i = 1; i <= n; i++)
    for (j = i; j >= 1; j--)
        for (k = j; k >= 1; k--)
            printf("X");
```

**Q83.**
```c
for (i = 1; i <= n; i++)
    for (j = 1; j <= n; j = j + i)
        for (k = 1; k <= n; k = k + j)
            printf("X");
```

**Q84.**
```c
for (i = 2; i <= n; i++)
    for (j = 2; j * j <= i; j++)
        if (i % j == 0)
            printf("X");
```

**Q85.**
```c
for (i = 1; i <= n; i++)
    for (j = 1; j <= n; j++)
        for (k = 1; k <= n; k++)
            for (l = 1; l <= n; l++)
                if (i + j == k + l)
                    printf("X");
```

**Q86.**
```c
for (i = 1; i <= n; i++)
{
    int x = i;
    while (x > 0)
    {
        printf("X");
        x--;
    }
}
```

**Q87.**
```c
for (i = 1; i <= n; i++)
{
    int x = i;
    while (x > 1)
    {
        printf("X");
        if (x % 2 == 0) x = x / 2;
        else x = x - 1;
    }
}
```

**Q88.**
```c
for (i = 1; i <= n; i = i * 2)
    for (j = i; j <= n; j = j * 2)
        printf("X");
```

**Q89.**
```c
for (i = 1; i <= n; i++)
    for (j = 1; j <= n; j++)
        if (i % j == 0)
            printf("X");
```

**Q90.**
```c
for (i = 1; i <= n; i++)
    for (j = i + 1; j <= n; j++)
        printf("X");
```

**Q91.**
```c
for (i = 1; i <= n; i++)
    for (j = i + 1; j <= n; j++)
        for (k = j + 1; k <= n; k++)
            printf("X");
```

**Q92.**
```c
for (i = 1; i <= n; i++)
    for (j = 1; j <= i; j++)
        for (k = 1; k <= j; k++)
            for (l = 1; l <= k; l++)
                printf("X");
```

**Q93.**
```c
for (i = 1; i <= n; i = i * 2)
    for (j = 1; j <= n; j = j + i)
        printf("X");
```

**Q94.**
```c
for (i = n; i >= 1; i--)
    for (j = 1; j <= i; j++)
        for (k = 1; k <= j; k++)
            printf("X");
```

**Q95.**
```c
for (i = 1; i <= n; i++)
    for (j = 1; j <= n; j++)
        for (k = 1; k <= n; k++)
            if (i < j && j < k)
                printf("X");
```

**Q96.**
```c
for (i = 1; i <= n; i++)
{
    for (j = 1; j <= n / i; j++)
        printf("X");
}
```

**Q97.**
```c
for (i = 1; i <= n; i++)
    for (j = i; j <= n; j += i)
        for (k = j; k <= n; k += j)
            printf("X");
```

**Q98.**
```c
for (i = 1; i <= n; i++)
    for (j = 1; j <= n; j++)
        for (k = 1; k <= n; k++)
            if (i * i + j * j == k * k)
                printf("X");
```

**Q99.**
```c
// Classic: outer * 3, inner goes from 1 to n
for (i = 1; i <= n; i = i * 3)
{
    for (j = 1; j <= n; j++)
        printf("X");
}
```

**Q100.**
```c
// Combining everything
for (i = 1; i <= n; i = i * 2)
    for (j = 1; j <= i; j++)
        for (k = 1; k <= j; k = k * 2)
            printf("X");
```

---
---

# ═══════════════════════════════════
# ANSWERS WITH DETAILED EXPLANATIONS
# ═══════════════════════════════════

---

## KEY FORMULAS TO REMEMBER

| Loop Pattern | Count | Big-O |
|---|---|---|
| `i = 1 to n, i++` | n | O(n) |
| `i = 1 to n, i+=2` | ⌈n/2⌉ | O(n) |
| `i = 1 to n, i*=2` | ⌊log₂n⌋ + 1 | O(log n) |
| `i = 1 to n, i*=3` | ⌊log₃n⌋ + 1 | O(log n) |
| `i = 1 to n, i = i*i` | O(log log n) | O(log log n) |
| Nested n×n | n² | O(n²) |
| Triangle (j=1 to i) | n(n+1)/2 | O(n²) |
| Harmonic (j=1 to n/i) | n·H(n) ≈ n ln n | O(n log n) |

---

## SECTION A ANSWERS — Single Loop

---

### A1. Answer: **10**
```
i = 1, 2, 3, ..., 10 → 10 iterations
```
Simple counting: from 1 to 10, stepping by 1 → **10 times**.

---

### A2. Answer: **10**
```
i = 0, 1, 2, ..., 9 → 10 iterations
```
`i < 10` means i goes 0 through 9 → **10 times**.
Formula: `(9 - 0) / 1 + 1 = 10`

---

### A3. Answer: **n**
```
i = 1, 2, 3, ..., n → n iterations
```
General formula for `i = a to b, step 1`: **(b - a) / step + 1 = (n - 1)/1 + 1 = n**

---

### A4. Answer: **⌈n/2⌉**
```
i = 1, 3, 5, 7, ... ≤ n
```
Step size = 2. Formula: `(n - 1)/2 + 1 = ⌈n/2⌉`
- n=10 → i = 1,3,5,7,9 → 5 times
- n=11 → i = 1,3,5,7,9,11 → 6 times

---

### A5. Answer: **⌊log₂n⌋ + 1**
```
i = 1, 2, 4, 8, 16, ... ≤ n
```
i doubles each time: i = 2^0, 2^1, 2^2, ...
Condition: 2^k ≤ n → k ≤ log₂n → k = 0 to ⌊log₂n⌋ → **⌊log₂n⌋ + 1 times**

---

### A6. Answer: **n**
```
i = n, n-1, n-2, ..., 1
```
Counts down from n to 1, step -1 → **n times**.

---

### A7. Answer: **⌊log₂n⌋ + 1**
```
i = n, n/2, n/4, ... until i < 1
```
i halves each time → runs about log₂n + 1 times.
Example: n=8 → i = 8,4,2,1 → 4 times = ⌊log₂8⌋ + 1 = 4 ✓

---

### A8. Answer: **⌊log₃n⌋ + 1**
```
i = 1, 3, 9, 27, ... ≤ n (i multiplied by 3 each time)
```
i = 3^k, condition 3^k ≤ n → k ≤ log₃n → runs **⌊log₃n⌋ + 1 times**

---

### A9. Answer: **⌊log₂(n/2)⌋ + 1 = ⌊log₂n⌋**
```
i = 2, 4, 8, 16, ... ≤ n
```
i = 2·2^k = 2^(k+1), condition: 2^(k+1) ≤ n → k+1 ≤ log₂n → k ≤ log₂n - 1 → **⌊log₂n⌋ times**

---

### A10. Answer: **⌊√n⌋**
```
Condition: i*i ≤ n → i ≤ √n
i = 1, 2, 3, ..., ⌊√n⌋
```
Runs from 1 to ⌊√n⌋ → **⌊√n⌋ times**

---

### A11. Answer: **⌈n/k⌉**
```
i = 1, 1+k, 1+2k, ... ≤ n
```
Steps of size k from 1 to n → approximately **n/k** times (exact: `⌈n/k⌉`)

---

### A12. Answer: **⌈n/3⌉**
```
i = 0, 3, 6, 9, ... < n
```
Step size = 3, from 0 → **⌈n/3⌉ times**

---

### A13. Answer: **⌈n/2⌉**
```
i = n, n-2, n-4, ... > 0
```
Steps of -2 from n until i ≤ 0 → ⌈n/2⌉ times

---

### A14. Answer: **n²**
```
i = 1 to n*n, step 1
```
Straight loop to n² → **n² times**

---

### A15. Answer: **O(log log n)**
```
i = 1, 1^2=1 (stuck!)
```
**Careful!** If i = 1, then i = i*i = 1 forever → **infinite loop!**
For n ≥ 2, starting i = 2: i = 2, 4, 16, 256, ...
i goes: 2^1, 2^2, 2^4, 2^8 → exponents double → **O(log log n)** times

---

### A16. Answer: **⌊log₂n⌋ + 1**
Same as Q5 — while version. i doubles every iteration → **⌊log₂n⌋ + 1 times**

---

### A17. Answer: **⌊log₂n⌋**
i halves each time, condition i > 1 (not ≥ 1):
- n=8: i=8,4,2 → stops when i=1 → 3 = ⌊log₂8⌋ ✓
→ **⌊log₂n⌋ times**

---

### A18. Answer: **2n**
Two printfs inside one loop of n iterations → **2n times total** (n for "X" + n for "Y")

---

### A19. Answer: **10**
```
i = 1, 11, 21, 31, 41, 51, 61, 71, 81, 91 → all ≤ 100, next would be 101 > 100
```
Exactly **10 times**

---

### A20. Answer: **⌊n/2⌋**
Loop runs n times, but printf only when i is even (i%2==0).
Even values: 2, 4, 6, ..., 2⌊n/2⌋ → **⌊n/2⌋ times**

---

## SECTION B ANSWERS — Independent Nested Loops

---

### B21. Answer: **n²**
Outer: n times. Inner: n times (independent of i).
Total = n × n = **n²**

---

### B22. Answer: **n × m**
Outer: n times. Inner: m times. Total = **n·m**

---

### B23. Answer: **10n**
Outer: n times. Inner: fixed 10 times. Total = **10n**

---

### B24. Answer: **n³**
Three independent loops each running n times = n × n × n = **n³**

---

### B25. Answer: **n log₂n**
Outer (i doubles): log₂n + 1 ≈ log n times.
Inner (j=1 to n): n times.
Total ≈ **n log₂n**

---

### B26. Answer: **n log₂n**
Outer: n times.
Inner (j doubles): log₂n + 1 ≈ log n times.
Total ≈ **n log₂n**

---

### B27. Answer: **(log₂n)²**
Outer: log n times. Inner: log n times. Total = **(log n)²**

---

### B28. Answer: **n² log n**
Outer i: n times. Inner j: n times. Inner k (doubles): log n times.
Total = n × n × log n = **n² log n**

---

### B29. Answer: **n² log n**
Outer i (doubles): log n times. Inner j: n. Inner k: n.
Total = log n × n × n = **n² log n**

---

### B30. Answer: **n(n+1)/2** ← (Dependent loop preview)
j starts at i, not 1. For each i, inner runs (n - i + 1) times.
Total = Σ(i=1 to n) (n - i + 1) = n + (n-1) + ... + 1 = **n(n+1)/2**

---

### B31. Answer: **n⁴**
Four independent loops, each n times → **n⁴**

---

### B32. Answer: **≈ 2n** (dependent)
i = 1, 2, 4, 8, ..., 2^k (log n outer iterations).
Inner j runs i times for each i.
Total = 1 + 2 + 4 + ... + n = 2n - 1 ≈ **2n = O(n)**

*(Geometric series: a(rⁿ - 1)/(r-1) with a=1, r=2)*

---

### B33. Answer: **n√n**
Outer: n times. Inner j runs while j² ≤ n → √n times (independent!).
Total = n × √n = **n^(3/2)**

---

### B34. Answer: **⌈n/2⌉²**
Outer: ⌈n/2⌉ times (step 2). Inner: ⌈n/2⌉ times (step 2).
Total = **(⌈n/2⌉)² ≈ n²/4**

---

### B35. Answer: **n**
Loops run n² times, but printf only when i == j.
Exactly n such (i, j) pairs where i = j: (1,1), (2,2), ..., (n,n) → **n times**

---

### B36. Answer: **n² - n = n(n-1)**
n² total iterations minus n where i == j → **n(n-1) times**

---

### B37. Answer: **2n²**
For each i (n times): first inner runs n times (n² total) + second inner runs n times (n² total).
Grand total = **2n²**

---

### B38. Answer: **n(log n)²**
Outer i: n. Inner j (doubles): log n. Inner k (doubles): log n.
Total = n × log n × log n = **n(log n)²**

---

### B39. Answer: **n(log n)²**
Outer i (doubles): log n. Inner j (doubles): log n. Inner k: n.
Total = log n × log n × n = **n(log n)²**

---

### B40. Answer: **n²**
Inner goes from n down to 1 (n times), independent of outer.
n × n = **n²**

---

### B41. Answer: **(log n)²**
Outer (i doubles): log n. Inner (j halves from n): log n.
Total = **(log n)²**

---

### B42. Answer: **n(n+1)(n+2)/6 ≈ n³/6** (dependent)
Σᵢ₌₁ⁿ Σⱼ₌₁ⁿ (n - j + 1) = Σᵢ₌₁ⁿ n(n+1)/2 = n · n(n+1)/2 ... complex.
More precisely: **O(n³)**

---

### B43. Answer: **27**
3 × 3 × 3 = **27** (fixed constants, not n)

---

### B44. Answer: **O(n log n)**
For each i, inner j goes from 1 to n, step i → n/i steps.
Total = Σᵢ₌₁ⁿ ⌈n/i⌉ ≈ n·H(n) ≈ **n ln n**

*(Harmonic series: H(n) = 1 + 1/2 + 1/3 + ... + 1/n ≈ ln n)*

---

### B45. Answer: **O(log log n)**
```
i = 2, 4, 16, 256, ...
```
i = 2, i = 2² = 4, i = 4² = 16, i = 16² = 256...
Exponents: 1, 2, 4, 8, ... → doubles → condition: 2^(2^k) ≤ n → **O(log log n) times**

---

## SECTION C ANSWERS — Dependent Nested Loops

---

### C46. Answer: **n(n+1)/2**
Inner j runs from 1 to i:
- i=1: j runs 1 time
- i=2: j runs 2 times
- i=3: j runs 3 times
- ...
- i=n: j runs n times

Total = 1 + 2 + 3 + ... + n = **n(n+1)/2**

This is the classic **triangular number** formula.

---

### C47. Answer: **n(n+1)/2**
Inner j runs from i to n → (n - i + 1) times:
- i=1: (n-1+1) = n times
- i=2: (n-2+1) = n-1 times
- ...
- i=n: 1 time

Total = n + (n-1) + ... + 1 = **n(n+1)/2**

Same as Q46 — just mirrored!

---

### C48. Answer: **n(n+1)(n+2)/6**
Triple nested with k=1 to j, j=1 to i, i=1 to n.
This is a 3D triangular sum = **C(n+2, 3) = n(n+1)(n+2)/6**

Verification: n=3 → 3×4×5/6 = 10.
Manually: (i=1,j=1,k=1), (i=2,j=1,k=1), (i=2,j=2,k=1), (i=2,j=2,k=2)... = 10 ✓

---

### C49. Answer: **Σᵢ₌₁ⁿ i² = n(n+1)(2n+1)/6**
Inner runs i² times for each i.
Total = 1² + 2² + 3² + ... + n² = **n(n+1)(2n+1)/6 = O(n³)**

---

### C50. Answer: **O(n³)**
Complex triple dependent sum. Each pair (i,j) with i≤j contributes (j-i+1) inner iterations.
Σᵢ≤ⱼ Σₖ₌ᵢʲ 1 = Σᵢ≤ⱼ (j-i+1) → this is **O(n³)**

---

### C51. Answer: **n(n-1)/2**
j runs from 1 to i-1 (not i):
- i=1: 0 times
- i=2: 1 time
- i=3: 2 times
- ...
- i=n: n-1 times

Total = 0 + 1 + 2 + ... + (n-1) = **n(n-1)/2**

---

### C52. Answer: **n(n-1)/2**
Same pattern as C51 but 0-indexed.
- i=0: 0 times
- i=1: 1 time (j=0)
- i=2: 2 times
- ...
- i=n-1: n-1 times

Total = 0 + 1 + ... + (n-1) = **n(n-1)/2**

---

### C53. Answer: **n(n+1)/2**
For each i, j goes from i down to 1 (i times).
Same count as Q46: **n(n+1)/2**

---

### C54. Answer: **n(n+1)/2**
Inner runs (n - i + 1) times:
Total = n + (n-1) + ... + 1 = **n(n+1)/2**

Same as C47 — identical structure.

---

### C55. Answer: **O(n log n)**
Inner runs ⌊n/i⌋ times.
Total = Σᵢ₌₁ⁿ ⌊n/i⌋ ≈ n·(1 + 1/2 + 1/3 + ... + 1/n) = n·H(n) ≈ **n ln n**

This is the **Harmonic Series** — appears in Sieve of Eratosthenes complexity!

---

### C56. Answer: **O(n)**
Outer runs log n times, i = 1, 2, 4, 8, ..., 2^k ≤ n.
Inner runs i times.
Total = 1 + 2 + 4 + ... + n = 2n - 1 ≈ **2n = O(n)**

Geometric series sum: 2^0 + 2^1 + ... + 2^(log n) = 2^(log n + 1) - 1 = 2n - 1

---

### C57. Answer: **O(n)**
Outer: i = n, n/2, n/4, ..., 1 (log n iterations).
Inner: j = 1 to i.
Total = n + n/2 + n/4 + ... + 1 = n·(1 + 1/2 + 1/4 + ...) = n · (2) = **2n = O(n)**

*(Geometric series converges to 2n)*

---

### C58. Answer: **O(n√n)**
Inner j runs while j² ≤ i → j ≤ √i times.
Total = Σᵢ₌₁ⁿ ⌊√i⌋ ≈ ∫₁ⁿ √x dx = [2x^(3/2)/3]₁ⁿ ≈ 2n^(3/2)/3 = **O(n^(3/2))**

---

### C59. Answer: **O(n log n)**
For each i, j goes from 2 to i, doubling → log₂i iterations.
Total = Σᵢ₌₁ⁿ ⌊log₂i⌋ ≈ ∫₁ⁿ log x dx = n log n - n ≈ **O(n log n)**

---

### C60. Answer: **O(n log n)**
For each i, j steps from i to n in increments of i → ⌊n/i⌋ steps.
Total = Σᵢ₌₁ⁿ ⌊n/i⌋ ≈ **n ln n** (Harmonic series again!)

This is the divisor sum — counts number of (i, j) pairs where i divides j.

---

### C61. Answer: **⌊n(n+1)/4⌋**
Inner runs i times. printf only when j is even.
Even j's in 1..i: ⌊i/2⌋.
Total = Σᵢ₌₁ⁿ ⌊i/2⌋ = 0 + 1 + 1 + 2 + 2 + ... ≈ **n²/4 = O(n²)**

---

### C62. Answer: `printf("X")` runs **n(n+1)/2**, `printf("\n")` runs **n**
Same as C46 for "X". `\n` executes once per outer iteration = n times.

---

### C63. Answer: **n²**
Inner runs (2i - 1) times:
Total = Σᵢ₌₁ⁿ (2i-1) = 1 + 3 + 5 + ... + (2n-1) = **n²**

This is the famous sum of first n odd numbers!

---

### C64. Answer: **n(n+1)/2**
Inner j from n down to i → (n - i + 1) times:
Same as C47: **n(n+1)/2**

---

### C65. Answer: **n² × n(n+1)/2 = n³(n+1)/2 ... wait, let's recalculate**
Outer i: 1 to n. Middle j: 1 to i. Inner k: 1 to n.
For each fixed (i, j) pair, k runs n times.
Number of (i, j) pairs = Σᵢ₌₁ⁿ i = n(n+1)/2.
Total = n(n+1)/2 × n = **n²(n+1)/2 = O(n³)**

---

### C66. Answer: **C(n+2, 3) = n(n+1)(n+2)/6**
k from j to n, j from i to n, i from 1 to n.
This is Σ_{i≤j≤k≤n} 1 = number of ways to choose {i,j,k} with repetition from [1..n] in order = **C(n+2,3)**

---

### C67. Answer: **O(n)**
Outer i doubles: i = 1, 2, 4, 8, ..., 2^k.
Inner j runs n/i times.
Total = n/1 + n/2 + n/4 + ... = n · (1 + 1/2 + 1/4 + ...) = **2n = O(n)**

---

### C68. Answer: **O(n log n)**
For each i, j starts at 1 and doubles up to i → log₂i times.
Total = Σᵢ₌₁ⁿ log₂i = log₂(n!) ≈ **n log n** (by Stirling's approximation)

---

### C69. Answer: **O(n² log n)**
Inner i: n. Middle j: i to n (depends on i) → about n(n+1)/2 (i,j) pairs.
Inner k (doubles): log n.
Total = n(n+1)/2 × log n ≈ **O(n² log n)**

---

### C70. Answer: **O(n⁴)**
For each (i,j) pair (n² pairs), inner k runs i+j times.
Total = Σᵢ₌₁ⁿ Σⱼ₌₁ⁿ (i+j) = n·Σi + n·Σj = 2n · n(n+1)/2 = **n²(n+1) = O(n³)**

Wait, the outer two loops have n² (i,j) pairs and for each, k runs (i+j) ≤ 2n steps → **O(n³)**

---

### C71. Answer: **O(n√n)**
For each i, j runs from i² to n → (n - i²) times (only when i² ≤ n, i.e., i ≤ √n).
Total = Σᵢ₌₁^√n (n - i²) = n√n - n(n+1)(2n+1)/6|up to √n ≈ n√n - n^(3/2)/3 ≈ **O(n^(3/2))**

---

### C72. Answer: **O(n log n)**
Outer i: 1 to √n (i·i ≤ n).
Inner j: 1 to n/i.
Total = Σᵢ₌₁^√n n/i = n · Σᵢ₌₁^√n 1/i ≈ n · (1/2)ln(n) ≈ **O(n log n)**

---

### C73. Answer: **O(n³)**
Outer i: n. Middle j: n. Inner k: 1 to j.
Total = Σᵢ₌₁ⁿ Σⱼ₌₁ⁿ j = n · n(n+1)/2 = **n²(n+1)/2 = O(n³)**

---

### C74. Answer: **n(n+1)(n+2)/6**
Outer i: 1 to n. Middle j: 1 to i. Inner k: j to i → (i - j + 1) times.
Σᵢ₌₁ⁿ Σⱼ₌₁ⁱ (i - j + 1) = Σᵢ₌₁ⁿ [i + (i-1) + ... + 1] = Σᵢ₌₁ⁿ i(i+1)/2 = **n(n+1)(n+2)/6**

---

### C75. Answer: **O(n)**
Outer i triples: i = 1, 3, 9, ..., 3^k ≤ n → log₃n iterations.
Inner j: 1 to i.
Total = 1 + 3 + 9 + ... + n = (n·3 - 1)/(3-1) ≈ **3n/2 = O(n)**

Geometric series with r=3: sum = n(3-1)/(3-1) ... = approximately **(3/2)n**

---

## SECTION D ANSWERS — Tricky, Mixed & Advanced

---

### D76. Answer: **O(n²)**
Three loops each 1..n: n³ total iterations. printf fires when i+j+k=n.
For each (i,j) with i+j ≤ n, exactly one k = n-i-j works.
Number of valid (i,j): Σᵢ₌₁ⁿ⁻² (n-2-i+1) ≈ **n²/2 = O(n²)**

---

### D77. Answer: **O(n log n)**
Outer i: 1 to n (n iterations).
Inner j: starts at 1, doubles, stops at i → log₂i times.
Total = Σᵢ₌₁ⁿ log₂i = log₂(n!) ≈ **n log n**

---

### D78. Answer: **O(n log n)**
For each i, x starts at i and halves each step → log₂i iterations.
Total = Σᵢ₌₁ⁿ ⌊log₂i⌋ = log₂(n!) ≈ **n log n**

---

### D79. Answer: **O(n³)**
For each (i,j) pair, k runs from i to j → (j - i + 1) times (only when i ≤ j).
Total = Σᵢ≤ⱼ (j-i+1) = **n(n+1)(n+2)/6 = O(n³)**

(Same as C48 pattern)

---

### D80. Answer: **≈ n log₃n** (The original image question!)
Outer i triples: i = 1, 3, 9, ..., 3^k ≤ n (log₃n + 1 outer iterations).
Inner j: starts at i, goes to n → (n - i + 1) steps.

Total = Σₖ₌₀^log₃n (n - 3^k + 1)
≈ (log₃n + 1)·n - (1 + 3 + 9 + ... + n)
≈ n·log₃n - (3n/2)
≈ **n log₃n = O(n log n)**

---

### D81. Answer: **O(n log n)**
For each j, inner printf fires when i ≤ n/j (since i·j ≤ n means i ≤ n/j).
Total = Σⱼ₌₁ⁿ ⌊n/j⌋ = **n·H(n) ≈ n ln n**

---

### D82. Answer: **n(n+1)(n+2)/6 · something...**
Outer i: 1 to n. Middle j: i down to 1 (i times). Inner k: j down to 1 (j times).
Total = Σᵢ₌₁ⁿ Σⱼ₌₁ⁱ j = Σᵢ₌₁ⁿ i(i+1)/2 = **n(n+1)(n+2)/6 = O(n³)**

---

### D83. Answer: **O(n log² n)** (very tricky)
Outer i: n/j steps for fixed j; inner k: n/k steps.
This is a complex sum but approximates to **O(n log² n)**

---

### D84. Answer: **O(n log log n)** (Prime sieve complexity)
For each i from 2 to n, inner j runs from 2 while j²≤i → √i steps.
But the condition `i%j==0` check makes this the Sieve of Eratosthenes structure.
printf fires when a factor is found: O(n log log n) total.

---

### D85. Answer: **O(n³)**
Four loops: n⁴ total. Condition i+j = k+l.
For each pair (k,l), count (i,j) pairs with i+j = k+l = constant S.
Number of solutions per S is O(n). Summing over O(n²) pairs → **O(n³)**

---

### D86. Answer: **n(n+1)/2**
For each i, x goes from i down to 1 (i steps).
Total = 1 + 2 + 3 + ... + n = **n(n+1)/2**

---

### D87. Answer: **O(n log n)** (amortized)
For each i, the inner while loop runs approximately log₂i steps (halving or subtracting 1).
Total ≈ Σᵢ₌₁ⁿ log i = log(n!) ≈ **n log n**

---

### D88. Answer: **O((log n)²)**
Outer i (doubles): log n times, values i = 1, 2, 4, ..., n.
For each i, inner j starts at i and doubles until > n → log₂(n/i) steps.
Total = Σₖ₌₀^log n (log n - k) = log n · (log n + 1)/2 ≈ **(log n)² / 2 = O((log n)²)**

---

### D89. Answer: **O(n log n)**
printf fires when i % j == 0, i.e., j divides i.
Number of divisors of i = d(i).
Total = Σᵢ₌₁ⁿ d(i) ≈ **n ln n** (average number of divisors is ln n)

---

### D90. Answer: **n(n-1)/2**
j starts at i+1 (strictly greater).
- i=1: j = 2..n → n-1 times
- i=2: j = 3..n → n-2 times
- ...
- i=n-1: j = n..n → 1 time
- i=n: j starts at n+1 > n → 0 times

Total = (n-1) + (n-2) + ... + 1 + 0 = **n(n-1)/2**

This counts unordered pairs — same as C(n, 2)!

---

### D91. Answer: **n(n-1)(n-2)/6 = C(n,3)**
Three strictly increasing indices i < j < k.
This counts the number of ways to choose 3 items from n → **C(n,3) = n(n-1)(n-2)/6**

Verification: n=3 → (1,2,3) → 1 time = 3×2×1/6 = 1 ✓
n=4 → (1,2,3),(1,2,4),(1,3,4),(2,3,4) → 4 = 4×3×2/6 ✓

---

### D92. Answer: **C(n+3,4) = n(n+1)(n+2)(n+3)/24**
Four-level triangular sum — each nesting adds one level to the triangular number.
This is the 4th-order simplex number → **O(n⁴)**

---

### D93. Answer: **O(n)**
Outer i doubles: i = 1, 2, 4, ..., n.
For each i, inner j steps from 1 to n in increments of i → n/i steps.
Total = n/1 + n/2 + n/4 + ... = n·(1+1/2+1/4+...) = **2n = O(n)**

---

### D94. Answer: **n(n+1)(n+2)/6**
This is C82 reversed (outer goes n down to 1).
Regardless of direction, same count:
Σᵢ₌₁ⁿ Σⱼ₌₁ⁱ j = Σᵢ₌₁ⁿ i(i+1)/2 = **n(n+1)(n+2)/6**

---

### D95. Answer: **C(n,3) = n(n-1)(n-2)/6**
Condition i < j < k: exactly the number of strictly increasing triples.
Same as D91 → **n(n-1)(n-2)/6**

---

### D96. Answer: **O(n log n)**
Total = Σᵢ₌₁ⁿ ⌊n/i⌋ ≈ n ln n → **O(n log n)**

This is the Harmonic series again — one of the most important results in algorithm analysis!

---

### D97. Answer: **O(n log² n)** or tighter **O(n (log n)²)**
This is related to divisor sums over divisors of divisors.
For each i dividing up to n, j is a multiple of i ≤ n, and k is a multiple of j ≤ n.
Total relates to Σ_{i|n} Σ_{j:i|j,j≤n} (n/j) ≈ **O(n(log n)²)**

---

### D98. Answer: **O(n√n) Pythagorean triples**
Conditions: i²+j²=k² with k≤n. Number of Pythagorean triples up to n ≈ O(n).
But the brute-force check runs n³ times with printf firing only ~O(n) times (rare!).
**Loop runs O(n³), printf fires O(n) times.**

---

### D99. Answer: **n · (⌊log₃n⌋ + 1)**
Outer i triples: log₃n + 1 times.
Inner j: n times (independent!).
Total = n × (log₃n + 1) = **n log₃n ≈ O(n log n)**

---

### D100. Answer: **O(n log n)** (hardest!)
Outer i doubles: log n values (i = 1, 2, 4, ..., n).
Middle j: 1 to i (i times for each outer step).
Inner k doubles from 1 to j: log₂j steps.

Total = Σₖ₌₀^(log n) Σⱼ₌₁^(2^k) log₂j
= Σₖ₌₀^(log n) log₂((2^k)!)
≈ Σₖ₌₀^(log n) 2^k · k         (by Stirling)
= 1·0 + 2·1 + 4·2 + 8·3 + ... + n·log n
= Σₖ₌₀^(log n) k·2^k
≈ **n log n = O(n log n)**

*(Using the identity: Σk·2^k ≈ (k-1)·2^(k+1))*

---

## FINAL SUMMARY TABLE

| Q | Answer | Pattern |
|---|--------|---------|
| 1 | 10 | Fixed loop |
| 2 | 10 | 0-indexed |
| 3 | n | Linear |
| 4 | ⌈n/2⌉ | Step 2 |
| 5 | ⌊log₂n⌋+1 | Doubling |
| 6 | n | Countdown |
| 7 | ⌊log₂n⌋+1 | Halving |
| 8 | ⌊log₃n⌋+1 | ×3 |
| 9 | ⌊log₂n⌋ | ×2 from 2 |
| 10 | ⌊√n⌋ | Square root |
| 11 | ⌈n/k⌉ | Step k |
| 12 | ⌈n/3⌉ | Step 3 |
| 13 | ⌈n/2⌉ | -2 steps |
| 14 | n² | To n² |
| 15 | O(log log n) | i=i*i |
| 16 | ⌊log₂n⌋+1 | While doubling |
| 17 | ⌊log₂n⌋ | While halving |
| 18 | 2n | Two printfs |
| 19 | 10 | Fixed range |
| 20 | ⌊n/2⌋ | Even filter |
| 21 | n² | n×n |
| 22 | nm | n×m |
| 23 | 10n | n×10 |
| 24 | n³ | n×n×n |
| 25 | n log n | log×n |
| 26 | n log n | n×log |
| 27 | (log n)² | log×log |
| 28 | n² log n | n×n×log |
| 29 | n² log n | log×n×n |
| 30 | n(n+1)/2 | Dependent |
| 31 | n⁴ | n⁴ |
| 32 | O(n) | Geometric |
| 33 | n√n | n×√n |
| 34 | n²/4 | Halved both |
| 35 | n | Diagonal |
| 36 | n(n-1) | Off-diagonal |
| 37 | 2n² | Two inner loops |
| 38 | n(log n)² | n×log²n |
| 39 | n(log n)² | log²×n |
| 40 | n² | Reverse inner |
| 41 | (log n)² | Both log |
| 42 | O(n³) | Dependent k |
| 43 | 27 | 3×3×3 |
| 44 | n log n | Harmonic |
| 45 | O(log log n) | i=i² |
| 46 | n(n+1)/2 | Triangle |
| 47 | n(n+1)/2 | Mirror triangle |
| 48 | n(n+1)(n+2)/6 | Tetrahedron |
| 49 | n(n+1)(2n+1)/6 | Sum of squares |
| 50 | O(n³) | Triple dependent |
| 51 | n(n-1)/2 | Strict triangle |
| 52 | n(n-1)/2 | 0-indexed strict |
| 53 | n(n+1)/2 | Reverse j |
| 54 | n(n+1)/2 | n-i+1 |
| 55 | O(n log n) | Harmonic |
| 56 | O(n) | Geometric |
| 57 | O(n) | Halving-geometric |
| 58 | O(n√n) | sqrt dependent |
| 59 | O(n log n) | log dependent |
| 60 | O(n log n) | Divisor sum |
| 61 | n²/4 | Even filter |
| 62 | n(n+1)/2 | Triangle |
| 63 | n² | Odd numbers |
| 64 | n(n+1)/2 | Reverse dependent |
| 65 | O(n³) | Triangle × n |
| 66 | n(n+1)(n+2)/6 | Triple triangle |
| 67 | O(n) | Doubling harmonic |
| 68 | O(n log n) | log(n!) |
| 69 | O(n² log n) | Quad terms |
| 70 | O(n³) | i+j inner |
| 71 | O(n√n) | Square offset |
| 72 | O(n log n) | sqrt×harmonic |
| 73 | O(n³) | n² × triangle |
| 74 | n(n+1)(n+2)/6 | Triple nested |
| 75 | O(n) | Triple geometric |
| 76 | O(n²) | Constraint count |
| 77 | O(n log n) | log(n!) |
| 78 | O(n log n) | While log |
| 79 | n(n+1)(n+2)/6 | k from i to j |
| 80 | O(n log n) | Original Q |
| 81 | O(n log n) | Product ≤ n |
| 82 | n(n+1)(n+2)/6 | Triple reverse |
| 83 | O(n log² n) | Complex sum |
| 84 | O(n log log n) | Sieve pattern |
| 85 | O(n³) | Quadruple with constraint |
| 86 | n(n+1)/2 | While countdown |
| 87 | O(n log n) | Mixed steps |
| 88 | O((log n)²) | Doubling both |
| 89 | O(n log n) | Divisor count |
| 90 | n(n-1)/2 | Strict pairs |
| 91 | n(n-1)(n-2)/6 | C(n,3) |
| 92 | O(n⁴) | 4-level triangle |
| 93 | O(n) | Doubling harmonic |
| 94 | n(n+1)(n+2)/6 | Reverse triple |
| 95 | n(n-1)(n-2)/6 | i<j<k |
| 96 | O(n log n) | Harmonic |
| 97 | O(n(log n)²) | Multi-level divisor |
| 98 | O(n³) loops, O(n) printf | Pythagorean |
| 99 | O(n log n) | Triple × n |
| 100 | O(n log n) | Complex triple |

---
*Made for GATE 2027 & Interview Prep | Time Complexity Mastery*
