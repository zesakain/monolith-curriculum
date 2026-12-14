# Chapter A.01: Mathematical Language, Number Systems & the Number Line

**Primary References:** Serge Lang, *Basic Mathematics*, Ch. 1 & Interlude; Courant & Robbins, *What Is Mathematics?*, Ch. Iâ€“II.  
**Estimated Study Time:** 3â€“4 hours (including all proofs and exercises).

---

## A. Motivation

Suppose you want to solve three concrete problems:
1. Count how many objects are in a box.
2. Record a temperature 5 degrees below freezing, or a debt of 20 dollars.
3. Divide 3 identical loaves of bread equally among 4 people, or measure the diagonal of a square whose side has length $1$.

If your only tool is counting ($1, 2, 3, \dots$), Problem 1 is easy, Problem 2 has **no answer** (you cannot count "less than nothing"), and Problem 3 has **no answer** (you cannot split 3 loaves into whole-number pieces for 4 people).

Each number system in mathematics was invented because an earlier system was **closed under some operations but broken under others**. At the same time, to talk about numbers precisely without ambiguity, we need a compact, unambiguous **mathematical language**â€”symbols for membership, collections, and order.

---

## B. Prerequisites

- **None.** This is the entry point of the curriculum.
- Assumed only: everyday familiarity with counting physical objects and comparing quantities ("more than", "less than").

---

## C. Conceptual Introduction

Before writing formal symbols, think of numbers as answering progressively richer questions:

1. **Counting ($\mathbb{N}$):** *"How many?"* â€” $1, 2, 3, 4, \dots$
2. **Adding Nothing ($\mathbb{W}$):** *"What if the box is empty?"* â€” Include $0$: $0, 1, 2, 3, \dots$
3. **Direction & Debt ($\mathbb{Z}$):** *"What if we owe 5 units or move 5 steps backward?"* â€” Include negative whole numbers: $\dots, -3, -2, -1, 0, 1, 2, 3, \dots$
4. **Sharing & Ratios ($\mathbb{Q}$):** *"What if we cut 3 units into 4 equal parts?"* â€” Include fractions (ratios of integers): $\frac{3}{4}, -\frac{7}{2}, \frac{5}{1}$.
5. **Continuous Measurement ($\mathbb{R}$):** *"What is the exact length of the diagonal of a $1 \times 1$ square?"* â€” By the Pythagorean relation, its square is $2$. As we will prove later, **no fraction** equals $\sqrt{2}$. To fill every point on a continuous line without gaps, we need the **real numbers**.

To organize these collections, mathematicians use **sets** (well-defined collections of objects) and visualize numbers geometrically on a **number line**.

---

## D. Formal Mathematical Definitions

### 1. Sets and Membership
- **Set:** A well-defined collection of distinct objects, called **elements** (or members). We write sets using curly braces $\{\,\}$.
- **Membership ($\in$, $\notin$):**
  - $x \in S$ means "$x$ is an element of set $S$."
  - $x \notin S$ means "$x$ is not an element of set $S$."
- **Subset ($\subseteq$):** $A \subseteq B$ means every element of $A$ is also an element of $B$. Formally: if $x \in A$, then $x \in B$.

### 2. The Five Fundamental Number Systems
1. **Natural Numbers ($\mathbb{N}$):**

   $$\mathbb{N} = \{1, 2, 3, 4, \dots\}$$

   *(Note: Some computer science texts include $0$ in $\mathbb{N}$. In this curriculum, we keep $0$ separate in $\mathbb{W}$ to avoid ambiguity.)*
2. **Whole Numbers ($\mathbb{W}$):**

   $$\mathbb{W} = \{0, 1, 2, 3, \dots\}$$

3. **Integers ($\mathbb{Z}$):** *(from German *Zahlen*, "numbers")*

   $$\mathbb{Z} = \{\dots, -3, -2, -1, 0, 1, 2, 3, \dots\}$$

4. **Rational Numbers ($\mathbb{Q}$):** *(from "quotient")*

   $$\mathbb{Q} = \left\{ \frac{p}{q} \;\middle|\; p \in \mathbb{Z},\; q \in \mathbb{Z},\; q \neq 0 \right\}$$

   Read aloud: *"the set of all fractions $\frac{p}{q}$ such that $p$ and $q$ are integers, and $q$ is not equal to zero."*
   *(The vertical bar $\mid$ means "such that".)*
5. **Real Numbers ($\mathbb{R}$):**
   The set of all numbers that correspond to points on a continuous, unbroken number line. Any real number that is **not** rational ($\mathbb{R}$ but not $\mathbb{Q}$) is called an **irrational number** (examples: $\sqrt{2}, \pi$).

### 3. The Number Line, Order, and Absolute Value
- **Number Line:** A straight horizontal line with a chosen **origin** ($0$) and a chosen **unit length** ($1$ placed to the right of $0$). Positive numbers lie to the right of $0$; negative numbers lie to the left of $0$.
- **Order Relations ($<, >, \le, \ge$):**
  - $a < b$ ("$a$ is less than $b$") means $a$ lies strictly to the **left** of $b$ on the number line (equivalently, $b - a$ is positive).
  - $a > b$ ("$a$ is greater than $b$") means $a$ lies strictly to the **right** of $b$ (equivalently, $a - b$ is positive).
  - $a \le b$ means $a < b$ **or** $a = b$.
  - $a \ge b$ means $a > b$ **or** $a = b$.
- **Absolute Value ($\lvert x \rvert$):** The distance between $x$ and $0$ on the number line:

  $$\lvert x \rvert = \begin{cases} x & \text{if } x \ge 0, \\ -x & \text{if } x < 0. \end{cases}$$

  Notice that if $x = -4$, then $-x = -(-4) = 4$, which is positive. Distance is never negative: $\lvert x \rvert \ge 0$ for all $x \in \mathbb{R}$.

---

## E. Mathematical Development

### 1. Why the Number Systems Form a Nested Chain
Every natural number is a whole number ($3 \in \mathbb{N}$ and $3 \in \mathbb{W}$). Every whole number is an integer. Every integer $n$ can be written as a fraction with denominator $1$:

$$n = \frac{n}{1}$$

Since $n \in \mathbb{Z}$ and $1 \in \mathbb{Z}$ with $1 \neq 0$, we have $n \in \mathbb{Q}$. Every rational number corresponds to a point on the number line, so it is in $\mathbb{R}$. Therefore, we have the strict nested chain:

$$\mathbb{N} \subseteq \mathbb{W} \subseteq \mathbb{Z} \subseteq \mathbb{Q} \subseteq \mathbb{R}$$

In fact, each containment is **strict** (there exist elements in each larger set that are not in the smaller set):
- $0 \in \mathbb{W}$, but $0 \notin \mathbb{N}$.
- $-2 \in \mathbb{Z}$, but $-2 \notin \mathbb{W}$.
- $\frac{1}{2} \in \mathbb{Q}$, but $\frac{1}{2} \notin \mathbb{Z}$.
- $\sqrt{2} \in \mathbb{R}$, but $\sqrt{2} \notin \mathbb{Q}$.

### 2. Equality of Fractions
When are two rational expressions $\frac{a}{b}$ and $\frac{c}{d}$ (with $b \neq 0, d \neq 0$) equal?
Intuitively, $\frac{1}{2}$ and $\frac{2}{4}$ represent the exact same point on the number line. Multiplying numerator and denominator by the same nonzero integer $k$ does not change the ratio:

$$\frac{a}{b} = \frac{a \cdot k}{b \cdot k} \quad (k \neq 0)$$

More generally, $\frac{a}{b} = \frac{c}{d}$ if and only if $a \cdot d = b \cdot c$ (obtained by writing both over the common denominator $b \cdot d$: $\frac{ad}{bd} = \frac{bc}{bd}$).

### 3. Trichotomy of Order
For any two real numbers $a, b \in \mathbb{R}$, **exactly one** of the following three statements is true:
1. $a < b$
2. $a = b$
3. $a > b$

This is called the **Trichotomy Law**. Geometrically, two points on a line either coincide, or one lies strictly to the left of the other.

---

## F. Theorems and Proofs

### Theorem 1 (Density of $\mathbb{Q}$): Between any two distinct rational numbers, there is another rational number.
- **Assumptions:** $a, b \in \mathbb{Q}$ with $a < b$.
- **Meaning:** Unlike the integers (where there is no integer between $2$ and $3$), the rational numbers have no "next" number. They are packed infinitely tightly everywhere on the number line.
- **Proof:**
  Let $a, b \in \mathbb{Q}$ with $a < b$. Write $a = \frac{p}{q}$ and $b = \frac{r}{s}$ where $p, q, r, s \in \mathbb{Z}$ and $q > 0, s > 0$.
  Consider their **midpoint** (average):

  $$m = \frac{a + b}{2} = \frac{\frac{p}{q} + \frac{r}{s}}{2} = \frac{ps + rq}{2qs}$$

  1. **Is $m$ rational?** Since $p, q, r, s \in \mathbb{Z}$, both the numerator $ps + rq$ and denominator $2qs$ are integers. Because $q > 0$ and $s > 0$, we have $2qs > 0$, so $2qs \neq 0$. Thus $m \in \mathbb{Q}$.
  2. **Is $a < m < b$?** Since $a < b$, adding $a$ to both sides gives $2a < a + b$, so $a < \frac{a+b}{2} = m$. Similarly, adding $b$ to both sides of $a < b$ gives $a + b < 2b$, so $m = \frac{a+b}{2} < b$.
  Therefore, $m \in \mathbb{Q}$ and $a < m < b$. $\blacksquare$

### Theorem 2 (Distance Formula on the Number Line)
For any two real numbers $a, b \in \mathbb{R}$, the distance between $a$ and $b$ on the number line is $\lvert a - b \rvert$.
- **Proof (by cases):**
  - *Case 1 ($a \ge b$):* $a$ is at or to the right of $b$, so the distance is $a - b \ge 0$. Since $a - b \ge 0$, by definition of absolute value, $\lvert a - b \rvert = a - b$.
  - *Case 2 ($a < b$):* $b$ is strictly to the right of $a$, so the distance is $b - a > 0$. Since $a - b < 0$, by definition of absolute value, $\lvert a - b \rvert = -(a - b) = b - a$.
  In both cases, $\lvert a - b \rvert$ equals the distance between $a$ and $b$. $\blacksquare$

---

## G. Worked Examples

### Example 1 (Elementary): Classifying Numbers
Classify each number into the **smallest** set among $\mathbb{N}, \mathbb{W}, \mathbb{Z}, \mathbb{Q}, \mathbb{R}$ to which it belongs:
(a) $7$, (b) $0$, (c) $-11$, (d) $-\frac{4}{5}$, (e) $\frac{12}{3}$.

**Solution:**
- (a) $7 \in \mathbb{N}$ (it is a positive counting number).
- (b) $0 \in \mathbb{W}$ (not in $\mathbb{N}$, but in $\mathbb{W}$).
- (c) $-11 \in \mathbb{Z}$ (negative whole number).
- (d) $-\frac{4}{5} \in \mathbb{Q}$ (ratio of $-4 \in \mathbb{Z}$ and $5 \in \mathbb{Z}$, not an integer).
- (e) $\frac{12}{3} = 4 \in \mathbb{N}$! Always simplify before classifying: $\frac{12}{3}$ is just another notation for $4$.

### Example 2 (Intermediate): Ordering Negative Fractions
Arrange in increasing order (from least to greatest): $-\frac{3}{4},\; -\frac{5}{6},\; 0,\; -\frac{1}{2}$.

**Solution:**
Convert all fractions to a common positive denominator ($12$):

$$-\frac{3}{4} = -\frac{9}{12}, \qquad -\frac{5}{6} = -\frac{10}{12}, \qquad -\frac{1}{2} = -\frac{6}{12}$$

On the number line, $-10$ lies to the left of $-9$, which lies to the left of $-6$, which lies to the left of $0$.
Therefore:

$$-\frac{5}{6} < -\frac{3}{4} < -\frac{1}{2} < 0$$

### Example 3 (Conceptual): True or False?
Determine whether the statement is true or false, and justify:
*"Every rational number is an integer, or else it is irrational."*

**Solution:**
**False.** By definition, an irrational number is a real number that is **not** rational. A rational number like $\frac{1}{2}$ is neither an integer ($\frac{1}{2} \notin \mathbb{Z}$) nor irrational ($\frac{1}{2} \in \mathbb{Q}$).

### Example 4 (Challenging): Finding Three Rationals Between Two Close Fractions
Find three distinct rational numbers strictly between $\frac{2}{5}$ and $\frac{3}{7}$.

**Solution:**
First, write both with a common denominator:

$$\frac{2}{5} = \frac{14}{35}, \qquad \frac{3}{7} = \frac{15}{35}$$

There is no integer between $14$ and $15$, so scale numerator and denominator by $4$:

$$\frac{14}{35} = \frac{56}{140}, \qquad \frac{15}{35} = \frac{60}{140}$$

Now we can immediately pick three rational numbers in between:

$$\frac{57}{140},\quad \frac{58}{140} = \frac{29}{70},\quad \frac{59}{140}$$

All three satisfy $\frac{2}{5} < \frac{57}{140} < \frac{29}{70} < \frac{59}{140} < \frac{3}{7}$.

### Example 5 (Application): Temperature & Elevation Differences
A submarine is at an elevation of $-145\text{ m}$ (145 meters below sea level) and ascends to $-38\text{ m}$. How many meters did it ascend?

**Solution:**
Using the number-line distance formula:

$$\lvert -38 - (-145) \rvert = \lvert -38 + 145 \rvert = \lvert 107 \rvert = 107\text{ m}.$$

---

## H. Applications

- **Measurement & Engineering:** Distinguishing discrete counts ($\mathbb{N}, \mathbb{Z}$, such as array indices or pixel coordinates) from continuous measurements ($\mathbb{R}$, such as physical lengths or angles).
- **Computer Science Preview:** Computers cannot store arbitrary real numbers $\mathbb{R}$ with infinite precision; they approximate $\mathbb{R}$ using finite subsets of $\mathbb{Q}$ (floating-point numbers, studied in Division M). Understanding why $\mathbb{Q}$ is dense yet still has gaps ($\sqrt{2} \notin \mathbb{Q}$) explains why numerical approximation is fundamental.

---

## I. Common Mistakes

1. **Confusing "Negative" with "Smaller Absolute Value":** Thinking $-2 < -5$ because $2 < 5$. On the number line, $-5$ is further to the left, so $-5 < -2$.
2. **Writing $\lvert -x \rvert = x$:** This is **false** if $x$ itself is negative! For example, if $x = -3$, then $\lvert -(-3) \rvert = \lvert 3 \rvert = 3$, whereas $x = -3$. The correct identity is $\lvert -x \rvert = \lvert x \rvert$.
3. **Treating $\frac{0}{5}$ as Undefined:** $\frac{0}{5} = 0$ is a valid rational number ($p = 0 \in \mathbb{Z}, q = 5 \neq 0$). It is division **by** zero ($\frac{5}{0}$) that is undefined.
4. **Assuming "Not an Integer" Means "Irrational":** Numbers like $0.75 = \frac{3}{4}$ are non-integers that are still rational.

---

## J. Exercises

### 1. Basic Comprehension
1. Write the set of all whole numbers strictly less than $5$ using curly-brace notation.
2. Insert $\in$ or $\notin$ to make each statement true:
   (a) $-8 \_\_\_ \mathbb{N}$, (b) $-8 \_\_\_ \mathbb{Z}$, (c) $\frac{0}{3} \_\_\_ \mathbb{Q}$, (d) $\frac{18}{6} \_\_\_ \mathbb{N}$.

### 2. Computational Practice
3. Evaluate: (a) $\lvert -19 \rvert$, (b) $\lvert 4 - 11 \rvert$, (c) $-\lvert -7 \rvert$.
4. Arrange in decreasing order (greatest to least): $-\frac{2}{3},\; -\frac{5}{8},\; \frac{1}{4},\; -\frac{7}{12},\; 0$.
5. Find the distance on the number line between $-12.5$ and $7.25$.

### 3. Conceptual Reasoning
6. Is $\mathbb{Z} \subseteq \mathbb{Q}$ true? What about $\mathbb{Q} \subseteq \mathbb{Z}$? Explain using the definition of $\subseteq$.
7. Give an example of a number that is in $\mathbb{R}$ but not in $\mathbb{Q}$, and a number in $\mathbb{Q}$ that is not in $\mathbb{Z}$.

### 4. Proof Exercises
8. Prove that for any real number $x$, $\lvert -x \rvert = \lvert x \rvert$. *(Hint: Use three cases: $x > 0$, $x = 0$, $x < 0$.)*
9. Prove that if $a, b \in \mathbb{R}$ and $a < b$, then $-a > -b$. *(Hint: Use the definition that $x < y$ means $y - x$ is positive.)*

### 5. Challenging Problems
10. Using the midpoint method (Theorem 1), explain why between *any* two distinct rational numbers $a < b$, there are **infinitely many** rational numbers.
11. If $a$ and $b$ are rational numbers with $a < b$, is $\frac{2a + b}{3}$ guaranteed to be a rational number strictly between $a$ and $b$? Prove your answer.

### 6. Application Problem
12. A sensor records a voltage that fluctuates between $-3.4\text{ V}$ and $+2.8\text{ V}$. Express the total peak-to-peak voltage range using absolute value notation and compute it.

---

## K. Solutions

1. $\{0, 1, 2, 3, 4\}$.
2. (a) $-8 \notin \mathbb{N}$ (naturals are positive), (b) $-8 \in \mathbb{Z}$, (c) $\frac{0}{3} = 0 \in \mathbb{Q}$, (d) $\frac{18}{6} = 3 \in \mathbb{N}$.
3. (a) $19$; (b) $\lvert -7 \rvert = 7$; (c) $-(7) = -7$ (the minus sign outside the absolute value bars applies *after* taking the absolute value).
4. Common denominator $24$: $-\frac{2}{3} = -\frac{16}{24}$, $-\frac{5}{8} = -\frac{15}{24}$, $-\frac{7}{12} = -\frac{14}{24}$, $\frac{1}{4} = \frac{6}{24}$. Decreasing order: $\frac{1}{4} > 0 > -\frac{7}{12} > -\frac{5}{8} > -\frac{2}{3}$.
5. $\lvert -12.5 - 7.25 \rvert = \lvert -19.75 \rvert = 19.75$.
6. $\mathbb{Z} \subseteq \mathbb{Q}$ is **true** because every $n \in \mathbb{Z}$ equals $\frac{n}{1} \in \mathbb{Q}$. $\mathbb{Q} \subseteq \mathbb{Z}$ is **false** because $\frac{1}{2} \in \mathbb{Q}$ but $\frac{1}{2} \notin \mathbb{Z}$.
7. $\sqrt{2} \in \mathbb{R} \setminus \mathbb{Q}$ (not in $\mathbb{Q}$); $\frac{3}{4} \in \mathbb{Q}$ but $\frac{3}{4} \notin \mathbb{Z}$.
8. **Proof:**
   - If $x > 0$, then $-x < 0$, so $\lvert -x \rvert = -(-x) = x = \lvert x \rvert$.
   - If $x = 0$, then $-x = 0$, so $\lvert -0 \rvert = 0 = \lvert 0 \rvert$.
   - If $x < 0$, then $-x > 0$, so $\lvert -x \rvert = -x = \lvert x \rvert$.
   In all cases, $\lvert -x \rvert = \lvert x \rvert$. $\blacksquare$
9. **Proof:** By definition, $a < b$ means $b - a$ is positive. Now compute $(-a) - (-b) = -a + b = b - a$, which is positive. Therefore, by definition of order, $-b < -a$, which is equivalent to $-a > -b$. $\blacksquare$
10. By Theorem 1, there is a rational $m_1$ with $a < m_1 < b$. Applying Theorem 1 again to $a$ and $m_1$ gives $m_2 \in \mathbb{Q}$ with $a < m_2 < m_1 < b$. Repeating this process indefinitely produces an unending sequence of distinct rational numbers $m_1, m_2, m_3, \dots$ all strictly between $a$ and $b$.
11. **Yes.** First, since $a, b \in \mathbb{Q}$, sums, integer multiples, and division by $3 \neq 0$ stay in $\mathbb{Q}$, so $\frac{2a+b}{3} \in \mathbb{Q}$. Second, since $a < b$, adding $2a$ gives $3a < 2a + b$, so $a < \frac{2a+b}{3}$. Similarly, since $a < b$, we have $2a < 2b$, so $2a + b < 3b$, giving $\frac{2a+b}{3} < b$. Thus $a < \frac{2a+b}{3} < b$. $\blacksquare$
12. $\lvert 2.8 - (-3.4) \rvert = \lvert 6.2 \rvert = 6.2\text{ V}$.

---

## L. Mastery Assessment

You are ready for **Chapter A.02** when you can, without notes:
- [ ] Write the exact definitions of $\mathbb{N}, \mathbb{W}, \mathbb{Z}, \mathbb{Q}, \mathbb{R}$ and explain *why* each extension is needed.
- [ ] Correctly evaluate absolute values and order negative fractions using common denominators.
- [ ] Reproduce the proof of **Theorem 1** (density of $\mathbb{Q}$) and **Theorem 2** (distance on the number line).
- [ ] Score at least 10/12 on the exercises above (including both proof exercises).
