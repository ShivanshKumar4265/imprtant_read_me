# Character Frequency: All Approaches Explained

## Quick Summary

| Approach | Time | Space | When to Use | Interview? |
|----------|------|-------|------------|-----------|
| **Array (ASCII)** | O(n) | O(1) | Default choice, fastest | ⭐⭐⭐ |
| **Array (a-z)** | O(n) | O(1) | Only lowercase letters | ⭐⭐⭐ |
| **2D Array** | O(n) | O(m) | Manual char tracking | ⭐⭐ |
| **Brute Force** | O(n²) | O(1) | Understand the logic | ⭐ |
| **indexOf** | O(n²) | O(1) | String method demo | ⭐ |
| **Collections.frequency()** | O(n) | O(m) | Utility API showcase | ⭐⭐ |
| **Stream API** | O(n) | O(m) | Modern Java (8+) | ⭐⭐ |
| **LinkedHashMap** | O(n) | O(m) | Need insertion order | ⭐⭐ |
| **TreeMap** | O(n log n) | O(m) | Need sorted output | ⭐⭐ |
| **Custom Class** | O(n) | O(m) | OOP practice | ⭐⭐ |

**m = unique characters in string**

---

## Detailed Explanations

### 🏆 APPROACH 1: ARRAY (BEST FOR INTERVIEWS)

```java
int[] freq = new int[256];
for (char c : input.toCharArray()) {
    freq[c]++;
}
```

**Why use it?**
- ✅ **Fastest**: O(n) time, O(1) space (256 is constant)
- ✅ **Most efficient**: Direct array indexing
- ✅ **Interview favorite**: Shows understanding of character ASCII values
- ✅ **No extra dependencies**: Pure Java

**When?**
- Limited character set (ASCII, Unicode BMP)
- Space efficiency matters
- Interviewer asks "optimize for space"

**Trade-off**: Need to know ASCII values; requires iterating 0-256 to print

---

### 🔍 APPROACH 1B: OPTIMIZED ARRAY (for a-z only)

```java
int[] freq = new int[26];
for (char c : input.toCharArray()) {
    freq[c - 'a']++;  // c - 'a' = 0-25 index
}
```

**Why use it?**
- Same speed as Approach 1, but uses only 26 slots instead of 256
- **Key trick**: `c - 'a'` converts char to index

**When?**
- Problem specifies only lowercase English letters
- Maximum space efficiency needed

---

### 📊 APPROACH 2: 2D ARRAY (Manual Tracking)

```java
char[][] charFreq = new char[n][2];
// Manual loop to find/add chars
```

**Why use it?**
- Shows you understand dynamic tracking
- No HashMaps, manual implementation
- Good for learning iteration logic

**When?**
- Interview asks "implement without using data structures"
- Want to show problem-solving from scratch

**Downside**: O(n²) lookup when checking if char exists; slower

---

### ❌ APPROACH 3: BRUTE FORCE (Educational Only)

```java
for (int i = 0; i < input.length(); i++) {
    count = 0;
    for (int j = 0; j < input.length(); j++) {
        if (input.charAt(i) == input.charAt(j)) count++;
    }
}
```

**Why use it?**
- Conceptually clearest
- Shows you understand the problem
- **Not for real use**

**Time**: O(n²) - nested loops
**Space**: O(1) - no extra space

**When?**
- Only for understanding the logic
- Quick proof of concept
- Teaching/learning

---

### 🔗 APPROACH 4: indexOf/lastIndexOf

```java
while (temp.contains(String.valueOf(c))) {
    count++;
    temp = temp.substring(indexOf(c) + 1);
}
```

**Why use it?**
- Shows knowledge of String utility methods
- Demonstrates string manipulation

**Downside**: O(n²) and creates many substrings (inefficient)

---

### 📦 APPROACH 5: Collections.frequency()

```java
List<Character> charList = input.chars().boxed().collect(Collectors.toList());
int freq = Collections.frequency(charList, 'a');
```

**Why use it?**
- Showcases Java Collections API
- One-liner for frequency lookup

**Downside**: Must convert string to list first (extra space/time)

**When?**
- Already working with Lists
- Want to show library knowledge

---

### 🎯 APPROACH 6: STREAM API (Modern Java)

```java
input.chars()
    .filter(c -> c != ' ')
    .boxed()
    .collect(Collectors.groupingBy(c -> (char) c, Collectors.counting()))
    .forEach((c, count) -> System.out.println(c + " -> " + count));
```

**Why use it?**
- Functional programming style
- Clean, readable code
- Shows Java 8+ knowledge

**Downside**: Slower than array approach, uses more memory

**When?**
- Modern code base (Java 8+)
- Want to show functional programming
- Code readability > performance

---

### 🔄 APPROACH 7: LinkedHashMap

```java
Map<Character, Integer> map = new LinkedHashMap<>();
for (char c : input.toCharArray()) {
    map.put(c, map.getOrDefault(c, 0) + 1);
}
```

**Why use it?**
- Maintains **insertion order** (unlike regular HashMap)
- Same speed as HashMap
- Cleaner than custom 2D array

**When?**
- Need to print in order of first appearance
- Want Map functionality + insertion order

**vs HashMap**: LinkedHashMap uses doubly-linked list internally, slight overhead

---

### 📈 APPROACH 8: TreeMap (Sorted)

```java
Map<Character, Integer> map = new TreeMap<>();
```

**Why use it?**
- Output is automatically **sorted by key** (character)
- Good for lexicographic order

**Trade-off**: O(n log n) due to tree operations

**When?**
- Need sorted output
- Leetcode problem asks for sorted result

---

### 🏗️ APPROACH 9: CUSTOM COUNTER CLASS

```java
class Counter {
    char character;
    int count;
    void increment() { count++; }
}
```

**Why use it?**
- Shows OOP thinking
- Encapsulation practice
- Good for object-oriented interviews

**When?**
- OOP interview question
- Real-world code (clarity over brevity)

---

## Interview Recommendation

### For **Coding Interview**:
1. **Start with**: **Array approach** (fastest, no dependencies)
2. **If asked to optimize**: Already optimal
3. **If need sorted**: Use **TreeMap**
4. **If need insertion order**: Use **LinkedHashMap**
5. **If modern Java 8+**: Use **Stream API** for style points

### For **Discussion**:
Know these to show depth:
- ✅ Array (time/space tradeoff)
- ✅ Stream API (modern alternatives)
- ✅ TreeMap (when order matters)
- ✅ Brute force (worst case, why it's bad)

---

## Sample Output Comparison

**Input**: `"aabbcc"`

### Array Approach:
```
a -> 2
b -> 2
c -> 2
```

### TreeMap Approach (same but sorted):
```
a -> 2
b -> 2
c -> 2
```

### LinkedHashMap Approach (insertion order):
```
a -> 2
b -> 2
c -> 2
```

### Stream Approach (groupingBy):
```
a -> 2
b -> 2
c -> 2
```

---

## Decision Tree

```
Does problem specify character type?
├─ YES, only a-z? → Use Array (size 26)
├─ YES, Unicode needed? → Use Array (size 256)
└─ NO, generic? → Use Array (size 256)

Need special ordering?
├─ Sorted? → TreeMap
├─ Insertion order? → LinkedHashMap
└─ Any order? → Array or HashMap

Java version?
├─ Java 8+ and want modern code? → Stream API
└─ Any version? → Array (most compatible)

Space critical?
├─ YES → Array
└─ NO → Any approach (readability first)
```

---

## Key Takeaway

**For interviews**, always mention you know both approaches:
- **Optimal**: Array with O(n) time, O(1) space
- **Readable**: Stream API with O(n) time, O(m) space
- **Sorted**: TreeMap with O(n log n) time, O(m) space

Pick based on constraints and interviewer's hints!
