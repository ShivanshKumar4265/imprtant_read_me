# C Operators — Precedence & Associativity

## 1. The Complete Table

**How to read this table:** Level 1 is evaluated first (binds *tightest*). Level 15
is evaluated last (binds *loosest*). When two operators of the **same** level
appear in one expression, **associativity** decides the grouping direction.

| Level | Operator(s) | Name / Meaning | Associativity |
|:---:|---|---|:---:|
| 1 (highest) | `()`  `[]`  `->`  `.`  `++` `--` *(postfix)* | function call, array subscript, struct pointer access, struct member access, postfix inc/dec | Left → Right |
| 2 | `++` `--` *(prefix)*,  `+` `-` *(unary)*,  `!`,  `~`,  `(type)`,  `*` *(deref)*,  `&` *(address-of)*,  `sizeof` | prefix inc/dec, unary plus/minus, logical NOT, bitwise NOT, type cast, pointer dereference, address-of, size-of | **Right → Left** |
| 3 | `*` `/` `%` | multiplication, division, modulus | Left → Right |
| 4 | `+` `-` *(binary)* | addition, subtraction | Left → Right |
| 5 | `<<` `>>` | bitwise left shift, right shift | Left → Right |
| 6 | `<` `<=` `>` `>=` | relational (less/greater than) | Left → Right |
| 7 | `==` `!=` | equality, inequality | Left → Right |
| 8 | `&` | bitwise AND | Left → Right |
| 9 | `^` | bitwise XOR | Left → Right |
| 10 | `\|` | bitwise OR | Left → Right |
| 11 | `&&` | logical AND | Left → Right |
| 12 | `\|\|` | logical OR | Left → Right |
| 13 | `?:` | ternary conditional | **Right → Left** |
| 14 | `=` `+=` `-=` `*=` `/=` `%=` `&=` `^=` `\|=` `<<=` `>>=` | assignment / compound assignment | **Right → Left** |
| 15 (lowest) | `,` | comma operator | Left → Right |

## 2. Points that decide most GATE questions

- **Unary operators (Level 2) bind extremely tight.** `*p + 1` means `(*p) + 1`,
  **not** `*(p + 1)`. Same for `-x*y`, `!x==0`, `(int)a + b`.
- **Shift binds tighter than relational, equality, and every bitwise operator.**
  `1 << 2 == 4` is `(1<<2) == 4`, and `a ^ b << 1` is `a ^ (b<<1)` — most students
  assume the opposite.
- **Among bitwise ops: `&` > `^` > `\|`.** `a | b & c ^ d` groups as `a | ((b&c)^d)`.
- **All bitwise operators are *weaker* than `==`/`!=`/relational.** This is the
  single most common real-world C bug: `if (x & 1 == 0)` actually computes
  `x & (1==0)`, i.e. `x & 0`, not what the programmer intended.
- **`&&` is stronger than `\|\|`.** `a \|\| b && c` groups as `a \|\| (b && c)`.
- **`?:` and `=` are right-associative**, which is exactly what lets you write
  `a = b = c = 5;` and nested ternaries like `a ? b : c ? d : e`.
- **Relational operators do *not* chain mathematically.** `1 < a < 3` is
  `(1 < a) < 3`, not "is a between 1 and 3".
- **Comma `,` is the lowest-precedence operator of all** — lower than `=`.
  `x = (1, 2, 3)` needs the parentheses, or `x = 1, 2, 3` would parse as
  `(x = 1), 2, 3`.
- **`sizeof` does not evaluate its operand** (except for variable-length
  arrays) — any side effect inside `sizeof(...)` is skipped entirely.
- Character literals like `'A'` are of type **`int`** in C (not `char`), and
  any arithmetic on `char`/`short` operands is done after **integer
  promotion** to `int`.

---

# 30 Tricky NAT Questions — Operator Precedence & Associativity

**Type:** Numerical Answer Type (NAT). For each program, determine the exact
value printed.

**Assumptions (apply to every question unless stated otherwise):**
- Compiled with GCC (C11) on a 64-bit Linux system.
- `sizeof(char)=1`, `sizeof(int)=4`, `sizeof(float)=4`, `sizeof(double)=8`,
  `sizeof(long)=8`.
- Signed integers use two's complement representation; `float`/`double` use
  IEEE-754.
- Every program compiles (ignore any compiler *warnings* — focus only on the
  computed result).
- Floating-point answers are printed with exactly 2 decimal places.

---

**Q1.**
```c
#include <stdio.h>
int main() {
    printf("%d", 1 + 2 << 3);
    return 0;
}
```

**Q2.**
```c
#include <stdio.h>
int main() {
    printf("%d", 5 & 1 == 1);
    return 0;
}
```

**Q3.**
```c
#include <stdio.h>
int main() {
    printf("%d", 1 << 2 == 4);
    return 0;
}
```

**Q4.**
```c
#include <stdio.h>
int main() {
    int a = 5, b = 10, c = 15;
    printf("%d", a > b ? a : b > c ? b : c);
    return 0;
}
```

**Q5.**
```c
#include <stdio.h>
int main() {
    int x = (10, 20, 30);
    printf("%d", x);
    return 0;
}
```

**Q6.**
```c
#include <stdio.h>
int main() {
    int x = 5;
    int y = sizeof(x = 100);
    printf("%d", x);
    return 0;
}
```

**Q7.**
```c
#include <stdio.h>
int main() {
    printf("%lu", sizeof('A' + 1));
    return 0;
}
```

**Q8.**
```c
#include <stdio.h>
int main() {
    printf("%lu", sizeof(2 + 3.0f));
    return 0;
}
```

**Q9.**
```c
#include <stdio.h>
int main() {
    char a = 10, b = 20;
    printf("%lu", sizeof(a + b));
    return 0;
}
```

**Q10.**
```c
#include <stdio.h>
int main() {
    int a, b, c;
    a = b = c = 5;
    c += 3;
    printf("%d", a + b + c);
    return 0;
}
```

**Q11.**
```c
#include <stdio.h>
int main() {
    printf("%d", 12 | 10 & 6 ^ 3);
    return 0;
}
```

**Q12.**
```c
#include <stdio.h>
int main() {
    int x = 5, y = 0;
    int result = (x > 3) || (y = 10);
    printf("%d", y);
    return 0;
}
```

**Q13.**
```c
#include <stdio.h>
int main() {
    unsigned char c = 5;
    printf("%d", ~c);
    return 0;
}
```

**Q14.**
```c
#include <stdio.h>
int main() {
    signed char sc = 127;
    sc = sc + 1;
    printf("%d", sc);
    return 0;
}
```

**Q15.**
```c
#include <stdio.h>
int main() {
    int a = 5;
    printf("%d", 1 < a < 3);
    return 0;
}
```

**Q16.**
```c
#include <stdio.h>
int main() {
    printf("%d", -7 / 2);
    return 0;
}
```

**Q17.**
```c
#include <stdio.h>
int main() {
    printf("%d", -7 % 2);
    return 0;
}
```

**Q18.**
```c
#include <stdio.h>
int main() {
    printf("%d", (int)3.9 + 2 * 3);
    return 0;
}
```

**Q19.**
```c
#include <stdio.h>
int main() {
    double d = 0.1 + 0.2;
    printf("%d", d == 0.3);
    return 0;
}
```

**Q20.**
```c
#include <stdio.h>
int main() {
    printf("%d", 1 << 2 << 3);
    return 0;
}
```

**Q21.**
```c
#include <stdio.h>
int main() {
    int arr[] = {10, 20, 30, 40, 50};
    int *p = arr;
    printf("%d", *p + 2);
    return 0;
}
```

**Q22.**
```c
#include <stdio.h>
int main() {
    int arr[] = {10, 20, 30, 40, 50};
    int *p = arr;
    printf("%d", *(p + 2) - *p + 1);
    return 0;
}
```

**Q23.**
```c
#include <stdio.h>
int main() {
    int x = 10;
    printf("%u", ~x);
    return 0;
}
```

**Q24.**
```c
#include <stdio.h>
int main() {
    printf("%d", !5 == 0);
    return 0;
}
```

**Q25.**
```c
#include <stdio.h>
int main() {
    int a = 5, b = 10;
    int *p = &a;
    printf("%d", *p * b);
    return 0;
}
```

**Q26.**
```c
#include <stdio.h>
int main() {
    float f = 5;
    f *= 2 + 3;
    printf("%.2f", f);
    return 0;
}
```

**Q27.**
```c
#include <stdio.h>
int main() {
    int x, y = 5;
    x = (y > 3) ? (y = y + 1, y * 2) : (y = y - 1, y * 2);
    printf("%d", x + y);
    return 0;
}
```

**Q28.**
```c
#include <stdio.h>
int main() {
    unsigned int a = 5, b = 3;
    printf("%u", a ^ b << 1);
    return 0;
}
```

**Q29.**
```c
#include <stdio.h>
int main() {
    int arr[5] = {1, 2, 3, 4, 5};
    int i = 2;
    printf("%d", arr[i++]);
    return 0;
}
```

**Q30.**
```c
#include <stdio.h>
int main() {
    int x = 4;
    float y = 4.0;
    printf("%d", (x == y) && !(x > 5) || (x < 0));
    return 0;
}
```

---

## Answer Key (no explanations)

| Q | Answer | | Q | Answer | | Q | Answer |
|---|---|---|---|---|---|---|---|
| 1 | 24 | | 11 | 13 | | 21 | 12 |
| 2 | 1 | | 12 | 0 | | 22 | 21 |
| 3 | 1 | | 13 | -6 | | 23 | 4294967285 |
| 4 | 15 | | 14 | -128 | | 24 | 1 |
| 5 | 30 | | 15 | 1 | | 25 | 50 |
| 6 | 5 | | 16 | -3 | | 26 | 25.00 |
| 7 | 4 | | 17 | -1 | | 27 | 18 |
| 8 | 4 | | 18 | 9 | | 28 | 3 |
| 9 | 4 | | 19 | 0 | | 29 | 3 |
| 10 | 18 | | 20 | 32 | | 30 | 1 |
