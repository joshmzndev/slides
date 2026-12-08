---
theme: main
title: Code Race (Round 1)
---

<!--
Answers are in the presenter notes on each slide.
Students submit answers their own way; there are no question comments for the response app.
-->

# Code Race: Round 1

Expressions, Strings, Math, and loops

Answer **as fast as you can**. Exact answers only!

---

<!-- _class: numbered -->
## Rules

1. Work alone, no computers or IDEs.
2. Write exactly what Java would print (`6.0` is not `6`).
3. Fastest **correct** answer wins the round.

---

## Q1: What is the value?

```java
17 / 5 * 2.0
```

<!-- Answer: 6.0 (17 / 5 is integer division = 3, then 3 * 2.0) -->

---

## Q1 Answer: `6.0`

`17 / 5` is integer division → `3`, then `3 * 2.0` → `6.0`

---

## Q2: What is the value?

```java
(double) 7 / 2
```

<!-- Answer: 3.5 (the cast happens before the division) -->

---

## Q2 Answer: `3.5`

The cast runs first: `7.0 / 2` → `3.5`

---

## Q3: What is the value?

```java
(double) (7 / 2)
```

<!-- Answer: 3.0 (7 / 2 = 3 first, then cast) -->

---

## Q3 Answer: `3.0`

The parentheses run first: `7 / 2` → `3`, then cast → `3.0`

---

## Q4: What prints?

```java
System.out.println(5 + 3 + "x" + 5 + 3);
```

<!-- Answer: 8x53 (left to right: 8, then String concatenation) -->

---

## Q4 Answer: `8x53`

Left to right: `5 + 3` → `8`, then once it's a String, `+` joins text

---

## Q5: What is the value?

```java
-7 % 3
```

<!-- Answer: -1 (the remainder keeps the sign of the left side) -->

---

## Q5 Answer: `-1`

The remainder keeps the sign of the left number

---

## Q6: What is the value?

```java
(int) 9.99 + 11 % 4
```

<!-- Answer: 12 ((int) 9.99 = 9 truncates, 11 % 4 = 3) -->

---

## Q6 Answer: `12`

`(int) 9.99` cuts off the decimal → `9`, and `11 % 4` → `3`

---

## Q7: What is the value?

```java
int y = 10;
y -= 3;
y *= 2;
y %= 5;
```

What is `y`?

<!-- Answer: 4 (10 → 7 → 14 → 4) -->

---

## Q7 Answer: `4`

`10` → `7` → `14` → `14 % 5` = `4`

---

## Q8: What is the value?

```java
"computer".substring(3, 6)
```

<!-- Answer: put (indices 3, 4, 5) -->

---

## Q8 Answer: `put`

Starts at index 3, stops **before** index 6

---

## Q9: What is the value?

```java
"banana".indexOf("an")
```

<!-- Answer: 1 (the first match) -->

---

## Q9 Answer: `1`

`indexOf` returns where the **first** match starts

---

## Q10: What prints?

```java
System.out.println("Hi".length() + "Hi");
```

<!-- Answer: 2Hi -->

---

## Q10 Answer: `2Hi`

`length()` is the int `2`, then `+` with a String joins them

---

## Q11: What is the value?

```java
"racecar".substring(2).indexOf("c")
```

<!-- Answer: 0 ("racecar".substring(2) is "cecar") -->

---

## Q11 Answer: `0`

`substring(2)` → `"cecar"`, which starts with `c`

---

## Q12: What is the value?

```java
Math.abs(-3) + Math.pow(2, 3)
```

<!-- Answer: 11.0 (Math.pow returns a double) -->

---

## Q12 Answer: `11.0`

`3 + 8.0`: `Math.pow` always returns a `double`

---

## Q13: What is the largest possible value?

```java
(int) (Math.random() * 6) + 1
```

<!-- Answer: 6 (Math.random() is never 1.0, so the range is 1 to 6) -->

---

## Q13 Answer: `6`

`Math.random()` is less than 1, so `* 6` gives at most `5.99…` → `5`, plus 1

---

## Q14: What prints?

```java
for (int i = 1; i <= 10; i += 3) {
    System.out.print(i + " ");
}
```

<!-- Answer: 1 4 7 10 -->

---

## Q14 Answer: `1 4 7 10`

Counts up by 3, and `<=` includes 10

---

## Q15: What is `count`?

```java
int count = 0;
for (int i = 0; i < 5; i++) {
    for (int j = 0; j < 3; j++) {
        count++;
    }
}
```

<!-- Answer: 15 (5 × 3) -->

---

## Q15 Answer: `15`

The inner loop runs 3 times for each of the 5 outer loops: 5 × 3

---

## Q16: What is `steps`?

```java
int n = 100;
int steps = 0;
while (n > 1) {
    n /= 3;
    steps++;
}
```

<!-- Answer: 4 (100 → 33 → 11 → 3 → 1) -->

---

## Q16 Answer: `4`

`100` → `33` → `11` → `3` → `1`: four divisions

---

## Q17: What prints?

```java
int x = 7;
for (int i = 0; i < 3; i++) {
    if (x % 2 == 1) x = x * 3 + 1;
    else x /= 2;
}
System.out.println(x);
```

<!-- Answer: 34 (7 → 22 → 11 → 34) -->

---

## Q17 Answer: `34`

`7` (odd) → `22` (even) → `11` (odd) → `34`

---

## Q18: What prints?

```java
for (int i = 1; i <= 3; i++) {
    for (int j = 1; j <= i; j++) {
        System.out.print(j);
    }
}
```

<!-- Answer: 112123 -->

---

## Q18 Answer: `112123`

Prints `1`, then `12`, then `123`, all on one line

---

## Q19: What prints?

```java
String s = "java";
String r = "";
for (int i = s.length() - 1; i >= 0; i--) {
    r += s.substring(i, i + 1);
}
System.out.println(r);
```

<!-- Answer: avaj -->

---

## Q19 Answer: `avaj`

The loop goes from the last index down to 0, reversing the word

---

## Q20: What prints?

```java
String word = "mississippi";
int c = 0;
for (int i = 0; i < word.length(); i++) {
    if (word.substring(i, i + 1).equals("s")) c++;
}
System.out.println(c);
```

<!-- Answer: 4 -->

---

## Q20 Answer: `4`

It counts each `"s"`: mi**ss**i**ss**ippi

---

# Round 1 complete!
