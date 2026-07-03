# C Data Types — 100 GATE-Level Practice Questions

> **Master Formulas (memorize these — everything else is derived from them)**
>
> **Signed n-bit overflow:**
> `result = ((V - MIN) mod (MAX - MIN + 1)) + MIN`
> where `MIN = -2^(n-1)`, `MAX = 2^(n-1) - 1`
>
> **Unsigned n-bit overflow:**
> `result = V mod 2^n`
>
> **Integer promotion rule:** any operand smaller than `int` (char, short) is automatically converted to `int` before arithmetic.
>
> **Signed/unsigned mixing rule:** if one operand is `unsigned` and the other is `signed` of the *same or smaller rank*, the signed operand is converted to `unsigned`.
>
> **Type ranges (assume 64-bit GCC unless stated otherwise):**
>
> | Type | Bits | Signed Range | Unsigned Range |
> |---|---|---|---|
> | char | 8 | -128 to 127 | 0 to 255 |
> | short | 16 | -32768 to 32767 | 0 to 65535 |
> | int | 32 | -2,147,483,648 to 2,147,483,647 | 0 to 4,294,967,295 |
> | long long | 64 | -2^63 to 2^63-1 | 0 to 2^64-1 |
> | float | 32 | ~±3.4×10^38, ~7 sig digits | — |
> | double | 64 | ~±1.7×10^308, ~15-16 sig digits | — |

---

## Section 1: `signed char` (-128 to 127)

**Q1 (Basic).** What does `sizeof(char)` return in C?
**Answer:** `1`. By the C standard, `sizeof(char)` is ALWAYS 1 byte — it's the base unit of measurement.

---

**Q2 (Basic).**
```c
char c = 127;
c = c + 1;
printf("%d", c);
```
**Answer:** `-128`
**Why:** `c+1` is computed in `int` (127+1=128), then truncated back into `char`. Using the formula: `((128+128) mod 256) - 128 = (256 mod 256) - 128 = 0 - 128 = -128`.

---

**Q3 (Basic).**
```c
char c = -128;
c = c - 1;
printf("%d", c);
```
**Answer:** `127`
**Why:** -128-1 = -129 (int). `((-129+128) mod 256) - 128 = (-1 mod 256) - 128 = 255 - 128 = 127`.

---

**Q4 (Tricky).**
```c
char c = 200;
printf("%d", c);
```
**Answer:** `-56`
**Why:** `((200+128) mod 256) - 128 = (328 mod 256) - 128 = 72 - 128 = -56`. Binary check: 200 = `11001000`, MSB=1 → negative, two's complement decode gives -56.

---

**Q5 (Basic).**
```c
char c = 'A' + 1;
printf("%c %d", c, c);
```
**Answer:** `B 66`
**Why:** 'A' = 65, +1 = 66 = 'B'. Plain ASCII arithmetic, no overflow involved.

---

**Q6 (Tricky).**
```c
char c = 255;
printf("%d", c);
```
**Answer:** `-1`
**Why:** `((255+128) mod 256) - 128 = (383 mod 256) - 128 = 127 - 128 = -1`. Note: all-1s bit pattern (`11111111`) always represents -1 in two's complement, for ANY signed integer type.

---

**Q7 (Very Tricky — classic infinite loop).**
```c
for (char i = 0; i < 128; i++) {
    printf("%d ", i);
}
```
**Answer:** **Infinite loop.**
**Why:** `i` goes 0,1,2,...,127. At `i=127`, `i++` computes 127+1=128 in `int`, then truncates back to `char` → wraps to **-128**. Now `-128 < 128` is TRUE, so the loop never terminates — it cycles -128 to 127 forever.

---

**Q8 (Basic).**
```c
char c = 'a' - 32;
printf("%c", c);
```
**Answer:** `A`
**Why:** 'a' = 97, 97-32 = 65 = 'A'. (This is the classic lowercase-to-uppercase trick.)

---

## Section 2: `unsigned char` (0 to 255)

**Q9 (Basic).**
```c
printf("%d", sizeof(unsigned char));
```
**Answer:** `1`

---

**Q10 (Basic).**
```c
unsigned char c = 255;
c = c + 1;
printf("%d", c);
```
**Answer:** `0`
**Why:** 255+1=256 (int), `256 mod 256 = 0`.

---

**Q11 (Basic).**
```c
unsigned char c = -1;
printf("%d", c);
```
**Answer:** `255`
**Why:** `-1 mod 256 = 255`. Unsigned types never store negatives — they wrap to the top of the range.

---

**Q12 (Tricky).**
```c
unsigned char c = 0;
c = c - 1;
printf("%u", c);
```
**Answer:** `255`
**Why:** Same as above; `0-1 = -1`, stored as `255` in the unsigned char. `%u` prints it correctly as 255.

---

**Q13 (Basic).**
```c
unsigned char c = 130;
c = c * 2;
printf("%d", c);
```
**Answer:** `4`
**Why:** `130*2 = 260` (computed in int), `260 mod 256 = 4`.

---

**Q14 (Tricky — loop boundary).**
```c
int count = 0;
for (unsigned char i = 0; i < 255; i++) count++;
printf("%d", count);
```
**Answer:** `255`
**Why:** `i` runs 0,1,...,254 (255 values), then becomes 255, and `255 < 255` is false — loop stops. **Not infinite**, unlike `i <= 255` would be (since 255+1 wraps to 0, and `0 <= 255` is always true).

---

**Q15 (Basic).**
```c
unsigned char c = 'A';
c = c + 128;
printf("%d", c);
```
**Answer:** `193`
**Why:** 65+128=193, fits within 0-255, no wraparound needed.

---

**Q16 (Tricky — signed vs unsigned char comparison).**
```c
char a = -1;
unsigned char b = 255;
if (a == b) printf("equal");
else printf("not equal");
```
**Answer:** `not equal`
**Why:** Both promote to `int`. `a` (char, -1) → int -1. `b` (unsigned char, 255) → int 255 (fits entirely within int range, so promotes as a positive value). `-1 == 255` is false.

---

## Section 3: `short` (-32768 to 32767)

**Q17 (Basic).**
```c
printf("%d", sizeof(short));
```
**Answer:** `2`

---

**Q18 (Basic).**
```c
short s = 32767;
s = s + 1;
printf("%d", s);
```
**Answer:** `-32768`
**Why:** `((32768+32768) mod 65536) - 32768 = 0 - 32768 = -32768` (SHRT_MAX + 1 = SHRT_MIN).

---

**Q19 (Basic).**
```c
short s = -32768;
s = s - 1;
printf("%d", s);
```
**Answer:** `32767`
**Why:** `((-32769+32768) mod 65536) - 32768 = (65535) - 32768 = 32767`.

---

**Q20 (Tricky).**
```c
short s = 40000;
printf("%d", s);
```
**Answer:** `-25536`
**Why:** `((40000+32768) mod 65536) - 32768 = (72768 mod 65536) - 32768 = 7232 - 32768 = -25536`.

---

**Q21 (Tricky — cast and reinterpretation).**
```c
short s = -1;
unsigned short us = (unsigned short)s;
printf("%u", us);
```
**Answer:** `65535`
**Why:** `-1 mod 65536 = 65535`. The all-1s bit pattern of -1 (`1111111111111111`) reinterpreted as unsigned = 65535.

---

**Q22 (Tricky — promotion to int saves the day).**
```c
short a = 30000, b = 30000;
int c = a + b;
printf("%d", c);
```
**Answer:** `60000`
**Why:** Both `a` and `b` are integer-promoted to `int` BEFORE addition. `30000+30000=60000` is computed and stored in `int` — well within int's range, no overflow.

---

**Q23 (Trap — same numbers, but stored back into short).**
```c
short a = 30000, b = 30000;
short c = a + b;
printf("%d", c);
```
**Answer:** `-5536`
**Why:** `a+b=60000` (int arithmetic, fine), but assigning back to `short c` wraps: `((60000+32768) mod 65536) - 32768 = (92768 mod 65536) - 32768 = 27232 - 32768 = -5536`. **This is the single most important contrast pair in this entire sheet — Q22 vs Q23.**

---

**Q24 (Basic).**
```c
short s = 65536;
printf("%d", s);
```
**Answer:** `0`
**Why:** `((65536+32768) mod 65536) - 32768 = (98304 mod 65536) - 32768 = 32768 - 32768 = 0`.

---

## Section 4: `unsigned short` (0 to 65535)

**Q25 (Basic).**
```c
unsigned short us = 65535;
us = us + 1;
printf("%u", us);
```
**Answer:** `0`
**Why:** `65536 mod 65536 = 0`.

---

**Q26 (Basic).**
```c
unsigned short us = 0;
us = us - 1;
printf("%u", us);
```
**Answer:** `65535`

---

**Q27 (Basic).**
```c
unsigned short us = 70000;
printf("%u", us);
```
**Answer:** `4464`
**Why:** `70000 mod 65536 = 4464`.

---

**Q28 (Tricky).**
```c
unsigned short a = 60000, b = 10000;
unsigned short c = a + b;
printf("%u", c);
```
**Answer:** `4464`
**Why:** `a+b = 70000` (int arithmetic), assigned back to `unsigned short` → `70000 mod 65536 = 4464`.

---

**Q29 (Tricky — printf with negative literal).**
```c
unsigned short us = -5;
printf("%d %u", us, us);
```
**Answer:** `65531 65531`
**Why:** `-5 mod 65536 = 65531`. Since `unsigned short` (max 65535) fits entirely within `int`, it promotes to a *positive* int (65531) for the variadic call — so both `%d` and `%u` print 65531.

---

**Q30 (Tricky — contrast with the int/unsigned int trap).**
```c
short s = -1;
unsigned short us = 1;
if (s < us) printf("yes");
else printf("no");
```
**Answer:** `yes`
**Why:** Both `short` and `unsigned short` ALWAYS promote to plain `int` (since int can hold their entire range). So this becomes `(-1) < (1)` → true. **This is NOT the same trap as `int` vs `unsigned int` (see Section 6, Q47) — promotion saves you here!**

---

**Q31 (Basic).**
```c
unsigned short us = 'A' * 1000;
printf("%u", us);
```
**Answer:** `65000`
**Why:** 65*1000=65000, which is < 65536, no wraparound needed.

---

**Q32 (Basic).**
```c
printf("%d", sizeof(unsigned short) == sizeof(short));
```
**Answer:** `1`
**Why:** Both are 2 bytes — `signed`/`unsigned` doesn't change storage size.

---

## Section 5: `int` (-2,147,483,648 to 2,147,483,647)

**Q33 (Basic).**
```c
printf("%d", sizeof(int));
```
**Answer:** `4` (on virtually all modern systems including 64-bit GCC)

---

**Q34 (Basic — INT_MAX overflow).**
```c
int x = 2147483647;
x = x + 1;
printf("%d", x);
```
**Answer:** `-2147483648`
**Why:** INT_MAX + 1 wraps to INT_MIN, by the same formula as char/short, just at 32 bits. (Note: this is technically *undefined behavior* per the C standard for signed overflow, but GCC reliably produces this wraparound result, and GATE expects this answer.)

---

**Q35 (Basic).**
```c
int x = -2147483648;
x = x - 1;
printf("%d", x);
```
**Answer:** `2147483647`

---

**Q36 (Tricky — truncation from a wider type).**
```c
long long big = 2147483648LL; // 2^31
int x = (int)big;
printf("%d", x);
```
**Answer:** `-2147483648`
**Why:** 2^31 in binary is `1` followed by 31 zeros (32 bits total). As a 32-bit signed int, MSB=1 means this is INT_MIN.

---

**Q37 (Very Tricky — multiplication overflow, positive result).**
```c
int x = 100000;
printf("%d", x * x);
```
**Answer:** `1410065408`
**Why:** `100000*100000 = 10,000,000,000`. `10,000,000,000 mod 2^32 = 10,000,000,000 - 2×4,294,967,296 = 1,410,065,408`. Since `1,410,065,408 < INT_MAX`, it stays positive.

---

**Q38 (Tricky — signed/unsigned comparison trap).**
```c
int x = -5;
unsigned int y = 5;
if (x < y) printf("yes");
else printf("no");
```
**Answer:** `no`
**Why:** When comparing `int` with `unsigned int`, the `int` is converted to `unsigned int`. `-5` becomes `4294967291`. `4294967291 < 5` is FALSE. **This is one of the top 3 most-asked GATE C traps.**

---

**Q39 (Basic — integer division truncation).**
```c
printf("%d %d", 5/2, -5/2);
```
**Answer:** `2 -2`
**Why:** Since C99, integer division truncates toward zero (not floor). `5/2 = 2`, `-5/2 = -2` (not -3).

---

**Q40 (Basic — modulo sign rule).**
```c
printf("%d %d", 5%2, -5%2);
```
**Answer:** `1 -1`
**Why:** In C, the sign of `%` follows the sign of the dividend (numerator). `-5 % 2 = -1`.

---

**Q41 (Very Tricky — multiplication overflow, negative result).**
```c
int x = 50000;
printf("%d", x * x);
```
**Answer:** `-1794967296`
**Why:** `50000*50000 = 2,500,000,000`. This is `< 2^32` but `> INT_MAX (2,147,483,647)`, so as a signed int it's interpreted as negative: `2,500,000,000 - 4,294,967,296 = -1,794,967,296`.

---

**Q42 (Basic).**
```c
printf("%d", sizeof(int) * 8);
```
**Answer:** `32`
**Why:** This is *literally* the number of bits in an int — useful to remember when computing ranges (2^31, 2^32, etc.)

---

## Section 6: `unsigned int` (0 to 4,294,967,295)

**Q43 (Basic).**
```c
printf("%d", sizeof(unsigned int));
```
**Answer:** `4`

---

**Q44 (Basic).**
```c
unsigned int x = 0;
x = x - 1;
printf("%u", x);
```
**Answer:** `4294967295`

---

**Q45 (Basic).**
```c
unsigned int x = 4294967295;
x = x + 1;
printf("%u", x);
```
**Answer:** `0`

---

**Q46 (THE classic infinite loop).**
```c
unsigned int i;
for (i = 10; i >= 0; i--) {
    printf("%u ", i);
}
```
**Answer:** **Infinite loop.**
**Why:** `unsigned int` can never be negative. When `i=0`, `i--` wraps to `4294967295`, and `4294967295 >= 0` is ALWAYS true. The loop runs forever, printing 10,9,8,...,1,0,4294967295,4294967294,... endlessly. **One of the most commonly tested "spot the bug" questions in GATE.**

---

**Q47 (Tricky — unsigned subtraction wraps).**
```c
unsigned int a = 10, b = 20;
printf("%u", a - b);
```
**Answer:** `4294967286`
**Why:** `10 - 20 = -10` mathematically, but in unsigned arithmetic: `-10 mod 2^32 = 4294967286`.

---

**Q48 (Extremely Tricky — sizeof returns unsigned!).**
```c
int a = -1;
if (sizeof(a) > -1) printf("yes");
else printf("no");
```
**Answer:** `no`
**Why:** `sizeof(a)` has type `size_t`, which is **unsigned**, with value 4. In the comparison `4 > -1`, the `-1` is converted to `size_t` (a huge number, `4294967295` on 32-bit size_t or `18446744073709551615` on 64-bit). `4 > (huge number)` is FALSE. **This trap is GATE-favorite #2 — `sizeof` ALWAYS returns an unsigned type.**

---

**Q49 (Tricky — mixed unsigned arithmetic with wraparound).**
```c
unsigned int x = 3000000000;
int y = -1000000000;
printf("%u", x + y);
```
**Answer:** `2000000000`
**Why:** `y` converts to unsigned: `-1000000000 mod 2^32 = 3294967296`. `x+y = 3000000000+3294967296 = 6294967296`. `6294967296 mod 2^32 = 2000000000`.

---

**Q50 (Very Tricky — same bits, different format specifier).**
```c
unsigned int x = 5;
printf("%d", x - 10);
```
**Answer:** `-5`
**Why:** `x-10` is computed entirely in `unsigned int`: `5-10 = -5 mod 2^32 = 4294967291`. BUT `%d` reinterprets this same bit pattern as a *signed* int — and `4294967291` as signed = `-5`. The **bits never changed**, only how `printf` *interprets* them.

---

**Q51 (Basic).**
```c
printf("%u", -1);
```
**Answer:** `4294967295`
**Why:** `-1` (int, all-1s bits) read by `%u` as unsigned = 4294967295.

---

**Q52 (Very Tricky — unsigned comparison always non-negative).**
```c
unsigned int a = 1, b = 2;
printf("%d", (a - b) > 0);
```
**Answer:** `1`
**Why:** `a-b` is computed as `unsigned int`: `1-2 = -1 mod 2^32 = 4294967295` (a huge POSITIVE number in unsigned arithmetic). `4294967295 > 0` is TRUE → 1. People expect `-1 > 0` to be false, but the subtraction never produces a negative number here — it's unsigned the whole way through.

---

## Section 7: `long long` (-2^63 to 2^63-1)

**Q53 (Basic).**
```c
printf("%lu", sizeof(long long));
```
**Answer:** `8`

---

**Q54 (Basic).**
```c
long long x = 9223372036854775807LL; // LLONG_MAX
x = x + 1;
printf("%lld", x);
```
**Answer:** `-9223372036854775808` (LLONG_MIN)
**Why:** Same wraparound rule, just at 64 bits.

---

**Q55 (Basic).**
```c
long long x = -9223372036854775807LL - 1; // LLONG_MIN
x = x - 1;
printf("%lld", x);
```
**Answer:** `9223372036854775807` (LLONG_MAX)

---

**Q56 (THE most important "promotion timing" trap).**
```c
int a = 100000; // 10^5
long long b = a * a;
printf("%lld", b);
```
**Answer:** `1410065408`
**Why:** **`a*a` is computed in `int` BEFORE being assigned to `long long b`** — because both operands of `*` are `int`, the multiplication happens in `int` arithmetic. `100000*100000 = 10^10`, which overflows `int` (same as Q37): `10^10 mod 2^32 = 1,410,065,408`. THEN this already-wrong 32-bit value is sign-extended into the 64-bit `long long`. The "long long" declaration of `b` does NOT protect the multiplication itself.

---

**Q57 (The fix — contrast with Q56).**
```c
long long a = 100000;
long long b = a * a;
printf("%lld", b);
```
**Answer:** `10000000000`
**Why:** Now `a` is `long long`, so `a*a` is computed in 64-bit arithmetic — `10^10` fits easily within `2^63-1 ≈ 9.2×10^18`. No overflow at all. **The lesson: declare your operands as the wide type, not just the destination variable.**

---

**Q58 (Tricky — printf format mismatch, UB but commonly tested).**
```c
long long x = 5000000000LL;
printf("%d", x);
```
**Answer:** Platform-dependent / Undefined Behavior — but on typical 64-bit Linux/GCC, `%d` reads only the low 32 bits of the 8-byte value: `5000000000 mod 2^32 = 705032704`.
**Why:** `%d` expects a 4-byte `int`, but `x` is an 8-byte `long long`. This is a **format string mismatch** — never do this in real code, but GATE may ask you to identify it as UB or compute the low-32-bit value.

---

**Q59 (Tricky — casting BEFORE the operation prevents overflow).**
```c
printf("%lld", (long long)INT_MAX + 1);
```
**Answer:** `2147483648`
**Why:** Because one operand (`(long long)INT_MAX`) is now `long long`, the `+1` is computed in 64-bit arithmetic via usual arithmetic conversions. No overflow occurs — contrast sharply with `INT_MAX + 1` (Q34) which wraps to INT_MIN.

---

**Q60 (Tricky — shift into the sign bit).**
```c
printf("%lld", (long long)1 << 63);
```
**Answer:** `-9223372036854775808`
**Why:** `(long long)1` is `0...01` (64 bits). Shifting left by 63 puts a `1` in bit 63 (the sign bit), giving `1000...0` = LLONG_MIN in two's complement.

---

## Section 8: `unsigned long long` (0 to 2^64-1)

**Q61 (Basic).**
```c
printf("%lu", sizeof(unsigned long long));
```
**Answer:** `8`

---

**Q62 (Basic).**
```c
unsigned long long x = 0;
x = x - 1;
printf("%llu", x);
```
**Answer:** `18446744073709551615` (2^64 - 1)

---

**Q63 (Basic).**
```c
unsigned long long x = 18446744073709551615ULL;
x = x + 1;
printf("%llu", x);
```
**Answer:** `0`

---

**Q64 (Tricky — all-1s bits reinterpreted).**
```c
unsigned long long x = 18446744073709551615ULL; // ULLONG_MAX
printf("%lld", x);
```
**Answer:** `-1`
**Why:** The bit pattern of `2^64-1` is all 1s — read as signed `long long`, all-1s is always `-1`, regardless of width.

---

**Q65 (Very Tricky — large multiplication wraparound).**
```c
unsigned long long a = 10000000000ULL; // 10^10
unsigned long long b = a * a;          // 10^20
printf("%llu", b);
```
**Answer:** `7766279631452241920`
**Why:** `10^20` exceeds `ULLONG_MAX ≈ 1.8447×10^19`. `10^20 mod 2^64`: since `5 × 2^64 = 92233720368547758080`, we get `10^20 - 92233720368547758080 = 7766279631452241920`.

---

**Q66 (Tricky — narrowing cast after unsigned wraparound).**
```c
unsigned long long a = 5;
printf("%d", (int)(a - 10));
```
**Answer:** `-5`
**Why:** `a-10` in `unsigned long long` = `2^64 - 5`. Casting to `int` takes the low 32 bits. Since `2^64 mod 2^32 = 0`, `(2^64-5) mod 2^32 = -5 mod 2^32 = 2^32-5`, which as a signed 32-bit int = `-5`. The "-5-ness" survives the round trip through two different unsigned wraparounds.

---

## Section 9: `float` (IEEE 754 single precision, 4 bytes)

**Q67 (Basic).**
```c
printf("%lu", sizeof(float));
```
**Answer:** `4`

---

**Q68 (Basic — concept).**
How many bits are used for sign / exponent / mantissa in a `float`?
**Answer:** `1 / 8 / 23` (total 32 bits). For `double`: `1 / 11 / 52` (total 64 bits).

---

**Q69 (Very Tricky — never compare floats with `==`).**
```c
float f = 0.1;
if (f == 0.1) printf("equal");
else printf("not equal");
```
**Answer:** `not equal`
**Why:** `0.1` cannot be represented exactly in binary floating point. `f` (stored as `float`, ~7 digit precision) and the literal `0.1` (treated as `double` in the comparison, ~15 digit precision) have *different* rounding errors, so their bit patterns differ after promotion. **Rule: never use `==` with floating point.**

---

**Q70 (Tricky — precision loss / rounding).**
```c
float f = 123456789;
printf("%.0f", f);
```
**Answer:** `123456792`
**Why:** `123456789` needs 27 bits to represent exactly, but `float`'s mantissa gives only 24 bits of precision (23 stored + 1 implicit). Values get rounded to the nearest multiple of `2^(27-24) = 8`. `123456789 / 8 = 15432098.625` → rounds to `15432099 × 8 = 123456792`.

---

**Q71 (Tricky — literal type trap).**
```c
printf("%lu", sizeof(3.14));
```
**Answer:** `8`
**Why:** Decimal floating-point literals **default to `double`**, not `float`, unless suffixed with `f`/`F` (e.g., `3.14f`). So `sizeof(3.14) == sizeof(double) == 8`.

---

**Q72 (Tricky — precision artifacts visible at high decimal places).**
```c
float f = 1.0f / 3.0f;
printf("%.10f", f);
```
**Answer:** approximately `0.3333333433`
**Why:** `1/3 = 0.333333...` repeating, but `float`'s ~7 significant digits mean only the first ~7 digits are reliable; beyond that, you see the actual stored binary approximation's "noise."

---

**Q73 (Very Tricky — int-to-float conversion can ROUND UP past the original value).**
```c
int x = 2147483647; // INT_MAX
float f = x;
printf("%.0f", f);
```
**Answer:** `2147483648`
**Why:** `INT_MAX` needs 31 bits to represent exactly, but `float`'s 24-bit mantissa can't hold it. It rounds to the nearest representable float value, which happens to be `2^31 = 2147483648` — a value that's actually **larger than INT_MAX itself**! Converting int→float can silently change the value.

---

**Q74 (Basic — mixed type comparison).**
```c
printf("%d", 1.0f == 1);
```
**Answer:** `1`
**Why:** The `int` `1` is converted to floating point for the comparison; `1.0f == 1.0` is exactly true (small integers ARE exactly representable in float).

---

## Section 10: `double` (IEEE 754 double precision, 8 bytes)

**Q75 (Basic).**
```c
printf("%lu", sizeof(double));
```
**Answer:** `8`

---

**Q76 (THE classic floating-point trap).**
```c
double d = 0.1 + 0.2;
if (d == 0.3) printf("equal");
else printf("not equal");
```
**Answer:** `not equal`
**Why:** `0.1`, `0.2`, and `0.3` are all NOT exactly representable in binary floating point. `0.1+0.2` actually evaluates to `0.30000000000000004` — different bit pattern than the literal `0.3`.

---

**Q77 (Tricky — seeing the actual stored value).**
```c
printf("%.17f", 0.1);
```
**Answer:** approximately `0.10000000000000001`
**Why:** Printing with enough decimal digits exposes the true binary approximation stored for `0.1` — it's not exactly 0.1, it's the nearest representable double.

---

**Q78 (Very Tricky — integer precision limit of double).**
```c
long long x = 9007199254740993LL; // 2^53 + 1
double d = x;
printf("%lld", (long long)d);
```
**Answer:** `9007199254740992` (i.e., `2^53`, NOT `2^53+1`)
**Why:** `double` can represent all integers exactly up to `2^53`, but `2^53+1` is odd and falls in a gap where only even numbers near `2^53` are representable. It rounds to the nearest representable value — `2^53` (rounding to even) — silently losing the `+1`.

---

**Q79 (Basic).**
```c
printf("%d", sizeof(1.0f) == sizeof(float));
```
**Answer:** `1`
**Why:** The `f` suffix makes `1.0f` a `float` literal (4 bytes), matching `sizeof(float)`.

---

**Q80 (Tricky — overflow to infinity).**
```c
float f = 1e40; // exceeds FLT_MAX (~3.4e38)
printf("%f", f);
```
**Answer:** `inf`
**Why:** `1e40 > FLT_MAX`. Unlike integer types, floats don't "wrap around" on overflow — they become a special `inf` (infinity) representation defined by IEEE 754.

---

## Section 11: Type Promotion & Signed/Unsigned Mixing

**Q81 (Tricky — promotion changes sizeof of an expression!).**
```c
char a = 10, b = 20;
printf("%lu", sizeof(a + b));
```
**Answer:** `4`
**Why:** Even though `a` and `b` are `char` (1 byte each), `a+b` undergoes **integer promotion** to `int` before addition happens. The *expression* `a+b` has type `int`, so `sizeof(a+b) == sizeof(int) == 4`, NOT 1.

---

**Q82 (Very Tricky — mixed unsigned/signed addition).**
```c
unsigned int a = 10;
int b = -20;
printf("%d", a + b);
```
**Answer:** `-10`
**Why:** `b` converts to `unsigned int`: `-20 mod 2^32 = 4294967276`. `a+b = 10 + 4294967276 = 4294967286`. As `%d` (signed reinterpretation): `4294967286 - 2^32 = -10`.

---

**Q83 (Basic — reinforcement of char overflow).**
```c
char c = 128;
printf("%d", c);
```
**Answer:** `-128`
**Why:** `((128+128) mod 256) - 128 = 0 - 128 = -128`. (128's bit pattern `10000000` is the smallest signed char value.)

---

**Q84 (Conceptual — distinguishing loop bound from char overflow).**
```c
int reached = 0;
for (signed char i = 0; i < 10; i++) {
    if (i == 127) reached = 1;
}
printf("%d", reached);
```
**Answer:** `0`
**Why:** `i` only ranges 0 to 9 (loop condition `i<10` stops it long before any overflow could occur). This question tests whether you can tell when overflow is *actually relevant* vs. when it's a red herring.

---

**Q85 (Basic — short has plenty of room here).**
```c
short x = 0;
x--;
printf("%d", x);
```
**Answer:** `-1`
**Why:** `0-1=-1`, well within `-32768..32767`. No wraparound — not every decrement causes overflow!

---

**Q86 (Basic — char promotes inside expressions with int).**
```c
int a = 5;
char b = 'A';
printf("%d", a + b);
```
**Answer:** `70`
**Why:** `b` ('A'=65) promotes to int; `5+65=70`.

---

**Q87 (Tricky — unsigned char/short DON'T trigger the unsigned-conversion trap with int).**
```c
unsigned char a = 200;
int b = -1;
if (a > b) printf("a>b");
else printf("a<=b");
```
**Answer:** `a>b`
**Why:** Both `a` (unsigned char) and `b` (int) promote to plain `int` for this comparison — because `unsigned char`'s entire range (0-255) fits within `int`. So this becomes `200 > -1` → TRUE. **This is the opposite outcome of Q38 — the trap only applies when the unsigned type is `unsigned int` (or wider), not `unsigned char`/`unsigned short`.**

---

**Q88 (Tricky — hex constant typing).**
```c
printf("%d", -1 == 0xFFFFFFFF);
```
**Answer:** `1`
**Why:** `0xFFFFFFFF` (= 2^32-1) doesn't fit in `int`, so by C's constant-typing rules it becomes `unsigned int`. `-1` converts to `unsigned int` = `4294967295` = `0xFFFFFFFF`. Equal → true.

---

**Q89 (Tricky — same idea, 64-bit hex constant).**
```c
printf("%d", -1 == 0xFFFFFFFFFFFFFFFF);
```
**Answer:** `1`
**Why:** `0xFFFFFFFFFFFFFFFF` (= 2^64-1) doesn't fit in `int`/`unsigned int`/`long`, so it becomes `unsigned long long`. `-1` converts to `unsigned long long` = `2^64-1`. Equal → true.

---

**Q90 (Very Tricky — ternary operator forces a common type on BOTH branches).**
```c
int a = -1;
unsigned int b = 1;
printf("%d", (a > b) ? a : b);
```
**Answer:** `-1`
**Why:** First, `a > b`: `a` converts to unsigned (`4294967295`), and `4294967295 > 1` is TRUE, so the ternary selects `a`. BUT — the ternary's *result type* is the common type of both branches, which is `unsigned int` (since one branch is `unsigned int`). So `a`'s value (-1) is converted to `unsigned int` (`4294967295`) as the ternary's result. `%d` then reinterprets that bit pattern back to `-1`. (Bits never actually change — only the type label does — so the final printed value happens to come back to -1.)

---

## Section 12: `printf` Format Specifier Mismatches

**Q91 (Basic).**
```c
int x = 65;
printf("%c", x);
```
**Answer:** `A`
**Why:** `%c` takes the int argument and prints the character with that ASCII code.

---

**Q92 (Basic — promotion in variadic functions).**
```c
char c = 65;
printf("%d %c", c, c);
```
**Answer:** `65 A`
**Why:** In variadic functions like `printf`, `char` arguments are promoted to `int` ("default argument promotion"). `%d` prints 65, `%c` prints the corresponding character 'A'.

---

**Q93 (Tricky — float passed to printf, mismatched format).**
```c
float f = 5.0;
printf("%d", f);
```
**Answer:** Undefined Behavior (garbage output)
**Why:** Default argument promotion converts `float` to `double` (8 bytes) when passed to a variadic function, but `%d` reads only 4 bytes as an `int`. The bit-level interpretation is completely wrong — never mix `%d` with floating point. Correct usage: `printf("%.0f", f)` or `printf("%d", (int)f)`.

---

**Q94 (Tricky — wrong-sized specifier for int).**
```c
int x = 10;
printf("%ld", x);
```
**Answer:** Undefined Behavior / platform-dependent garbage
**Why:** `%ld` expects an 8-byte `long`, but `x` is a 4-byte `int`. On 64-bit systems this can read extra garbage bytes from adjacent stack/register data.

---

**Q95 (Basic — same bits, different specifier).**
```c
unsigned int x = -1;
printf("%d %u", x, x);
```
**Answer:** `-1 4294967295`
**Why:** `x` stores the bit pattern of `-1` (all 1s = `4294967295` as unsigned). `%d` reinterprets it as signed (-1); `%u` reads it as unsigned (4294967295). Same bits, two different printed values.

---

**Q96 (Conceptual — the CORRECT specifier for sizeof).**
```c
printf("%zu", sizeof(int));
```
**Answer:** `4`
**Why:** `sizeof` returns `size_t` (unsigned), and `%zu` is the *correct, portable* format specifier for it. Using `%d` (as many beginners do) is technically a mismatch — though it often "works by accident" on small values.

---

## Section 13: Bitwise Operators & Shifts

**Q97 (Tricky — arithmetic vs logical right shift).**
```c
int x = -8;
printf("%d", x >> 1);
```
**Answer:** `-4`
**Why:** Right-shifting a *signed negative* number is implementation-defined, but virtually all compilers (including GCC) perform an **arithmetic shift** — sign-extending with 1s. `-8 >> 1 = -4` (equivalent to `floor(-8/2)`).

---

**Q98 (Contrast with Q97 — unsigned right shift is always logical).**
```c
unsigned int x = 0xFFFFFFFF;
printf("%u", x >> 1);
```
**Answer:** `2147483647`
**Why:** Unsigned right shift always fills with 0s (logical shift). `0xFFFFFFFF >> 1 = 0x7FFFFFFF = 2147483647`.

---

**Q99 (Tricky — explicit cast reinterprets bits).**
```c
char c = -1;
printf("%d", (unsigned char)c);
```
**Answer:** `255`
**Why:** `-1`'s bit pattern is `11111111`. Casting to `unsigned char` reinterprets these same bits as `255`.

---

**Q100 (Tricky — shifting into the sign bit).**
```c
int x = 1;
printf("%d", x << 31);
```
**Answer:** `-2147483648`
**Why:** `1 << 31` produces the bit pattern `10000000000000000000000000000000` (32 bits) — which is `INT_MIN` in two's complement. (Technically UB per the C standard since this overflows a signed int, but GCC produces this result in practice, and GATE expects it.)

---

## Quick-Reference: The 5 Trap Patterns to Always Check For

1. **Char/short arithmetic that overflows AFTER promotion to int** (Q23, Q56) — the operation itself is fine in `int`, but assigning the result BACK into the smaller type wraps it.
2. **Signed vs `unsigned int`/`unsigned long` comparisons** (Q38) — the signed value silently becomes a huge unsigned number.
3. **`sizeof` is unsigned** (Q48) — any comparison involving `sizeof(...)` and a negative number is suspect.
4. **`unsigned` loop counters going below 0** (Q46) — `i >= 0` is ALWAYS true for unsigned types; can cause infinite loops.
5. **Float/double `==` comparisons** (Q69, Q76) — binary floating point cannot represent most decimal fractions exactly.

---

*Pro tip for exam day: when you see ANY assignment/cast between types, ask yourself three questions — (1) What is the exact bit pattern being produced? (2) What type is doing the INTERPRETING of those bits? (3) Did any arithmetic happen in a WIDER type before the final narrowing? Almost every GATE C output question collapses to these three questions.*
