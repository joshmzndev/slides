---
theme: main
title: Code Race (Round 2)
---

<!--
Answers are in the presenter notes on each slide.
Students submit answers their own way; there are no question comments for the response app.
-->

# Code Race: Round 2

Objects, booleans, wrappers, and errors

Answer **as fast as you can**. Exact answers only!

---

## Use this class for Q1–Q3

```java
public class Counter {
    private int count;

    public Counter(int start) { count = start; }
    public void add(int n) { count += n; }
    public int getCount() { return count; }
}
```

---

## Q1: What prints?

```java
Counter a = new Counter(5);
Counter b = a;
b.add(3);
a.add(1);
System.out.println(a.getCount());
```

<!-- Answer: 9 (a and b refer to the same object) -->

---

## Q1 Answer: `9`

`b = a` copies the reference, so both names point to the **same** Counter: 5 + 3 + 1

---

## Q2: What prints?

```java
Counter p = new Counter(2);
Counter q = new Counter(2);
p.add(5);
q = p;
q.add(1);
System.out.println(p.getCount() + q.getCount());
```

<!-- Answer: 16 (after q = p both are the same object with count 8) -->

---

## Q2 Answer: `16`

After `q = p`, both point to one Counter with count 8: 8 + 8

---

## Q3: What prints?

```java
Counter a = new Counter(2);
Counter b = new Counter(2);
System.out.println(a == b);
```

<!-- Answer: false (two different objects, == compares references) -->

---

## Q3 Answer: `false`

`==` checks if they are the **same object**, not the same value

---

## Q4: What prints?

```java
public class Player {
    public static int total = 0;
    private String name;

    public Player(String n) { name = n; total++; }
}
```

```java
new Player("Ana"); new Player("Ben"); new Player("Cy");
System.out.println(Player.total);
```

<!-- Answer: 3 (static: one variable shared by every Player) -->

---

## Q4 Answer: `3`

`static` means one `total` shared by every Player

---

## Q5: What prints?

```java
public class Box {
    public int size;

    public Box(int size) { size = size; }
}
```

```java
System.out.println(new Box(5).size);
```

<!-- Answer: 0 (size = size assigns the parameter to itself; needs this.size = size) -->

---

## Q5 Answer: `0`

`size = size` sets the parameter to itself. It needs `this.size = size`

---

## Q6: What prints?

```java
String a = "hi";
String b = new String("hi");
System.out.println((a == b) + " " + a.equals(b));
```

<!-- Answer: false true -->

---

## Q6 Answer: `false true`

`new` makes a different object, so `==` is false, but the text matches

---

## Q7: What is the value?

```java
int x = 4;
x > 2 && x % 2 == 1 || x == 4
```

<!-- Answer: true ((true && false) || true) -->

---

## Q7 Answer: `true`

`&&` runs before `||`: `(true && false) || true`

---

## Q8: What prints?

```java
int x = 0;
if (x != 0 && 10 / x > 2) {
    System.out.println("A");
} else {
    System.out.println("B");
}
```

<!-- Answer: B (short-circuit: 10 / x never runs, so no crash) -->

---

## Q8 Answer: `B`

`x != 0` is false, so `&&` stops early and `10 / x` never runs

---

## Q9: What is the value?

```java
int v = 3;
!(v < 5) || v == 3
```

<!-- Answer: true (false || true) -->

---

## Q9 Answer: `true`

`!(true)` → `false`, then `false || true` → `true`

---

## Q10: What prints?

```java
System.out.println(Integer.parseInt("12") + "3");
```

<!-- Answer: 123 (12 + "3" is String concatenation) -->

---

## Q10 Answer: `123`

`parseInt` gives the int `12`, then `+` with a String joins them

---

## Q11: What prints?

```java
System.out.println(Integer.MAX_VALUE + 1);
```

<!-- Answer: -2147483648 (overflow wraps around to Integer.MIN_VALUE) -->

---

## Q11 Answer: `-2147483648`

Going past the largest `int` wraps around to the smallest

---

## Q12: What is `t`?

```java
int t = 1;
while (t < 50) {
    t *= 2;
}
```

<!-- Answer: 64 -->

---

## Q12 Answer: `64`

`1` → `2` → `4` → `8` → `16` → `32` → `64`, and `64` is not `< 50`

---

## Q13: Fill in the blank so it prints `2 4 6 8`

```java
for (int i = 2; ________; i += 2) {
    System.out.print(i + " ");
}
```

<!-- Answer: i <= 8 (also accept i < 9 or i < 10) -->

---

## Q13 Answer: `i <= 8`

Also correct: `i < 9` or `i < 10`

---

## Q14: What happens?

```java
int x = 3.5;
```

1. Compile error
2. Runtime error
3. It runs and prints/stores a value

<!-- Answer: A, compile error (possible lossy conversion from double to int) -->

---

## Q14 Answer: A: Compile error

A `double` can't go into an `int` without a cast

---

## Q15: What happens?

```java
int y = 10 / 0;
```

1. Compile error
2. Runtime error
3. It runs and prints/stores a value

<!-- Answer: B, runtime error (ArithmeticException: / by zero) -->

---

## Q15 Answer: B: Runtime error

Integer division by zero throws an `ArithmeticException`

---

## Q16: What happens?

```java
System.out.println(10.0 / 0);
```

1. Compile error
2. Runtime error
3. It runs and prints/stores a value

<!-- Answer: C, it prints Infinity (double division by zero doesn't crash) -->

---

## Q16 Answer: C: It prints `Infinity`

`double` division by zero doesn't crash

---

## Q17: What happens?

```java
String s = "hi";
System.out.println(s.substring(1, 5));
```

1. Compile error
2. Runtime error
3. It runs and prints/stores a value

<!-- Answer: B, runtime error (StringIndexOutOfBoundsException) -->

---

## Q17 Answer: B: Runtime error

`"hi"` only has indexes 0–1, so index 5 is out of bounds

---

## Q18: What happens?

```java
String s = null;
System.out.println(s.length());
```

1. Compile error
2. Runtime error
3. It runs and prints/stores a value

<!-- Answer: B, runtime error (NullPointerException) -->

---

## Q18 Answer: B: Runtime error

You can't call a method on `null`: `NullPointerException`

---

## Q19: What happens?

```java
Integer n = null;
int m = n;
```

1. Compile error
2. Runtime error
3. It runs and prints/stores a value

<!-- Answer: B, runtime error (NullPointerException when unboxing) -->

---

## Q19 Answer: B: Runtime error

Unboxing `null` into an `int` throws a `NullPointerException`

---

## Q20: What is `sum`?

```java
int sum = 0;
for (int i = 1; i <= 4; i++) {
    sum += i * i;
}
```

<!-- Answer: 30 (1 + 4 + 9 + 16) -->

---

## Q20 Answer: `30`

`1 + 4 + 9 + 16`

---

# Round 2 complete!
