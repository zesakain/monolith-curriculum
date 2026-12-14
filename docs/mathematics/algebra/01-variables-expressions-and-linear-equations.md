# Chapter B.01: Variables, Expressions, Linear Equations & Inequalities

**Primary References:** Harold R. Jacobs, *Elementary Algebra*, Ch. 5 & Ch. 16; Serge Lang, *Basic Mathematics*, Ch. 2 & Ch. 3.  
**Prerequisites:** [Division A: Elementary Mathematics](../foundations/index.md).

---

## A. Motivation

Suppose a rectangle's length is $3\text{ cm}$ more than twice its width, and its perimeter is $36\text{ cm}$. Guessing numbers by trial and error is slow and fails completely for non-integer solutions. By naming the unknown width $w$ and translating the English conditions into a **linear equation**, we can solve for $w$ mechanically and *guarantee* we found the unique answer.

---

## B. Prerequisites

- Structural axioms of $\mathbb{R}$ (commutativity, associativity, distributivity, inverses) ([Chapter A.02](../foundations/02-arithmetic-operations-and-properties.md)).
- Order relations ($<, >, \le, \ge$) and absolute value $\lvert x \rvert$ ([Chapter A.01](../foundations/01-mathematical-language-and-numbers.md)).

---

## C. Conceptual Introduction

A **variable** (such as $x$) is a symbol representing an unspecified number from a given set (usually $\mathbb{R}$). An **expression** ($2x + 5$) evaluates to a number once $x$ is chosen. An **equation** ($2x + 5 = 13$) is a statement claiming two expressions are equal; its **solution set** is the set of all values of $x$ making the statement true.

---

## D. Formal Mathematical Definitions

1. **Algebraic Expression & Term:** A combination of variables, constants, and arithmetic operations. Terms separated by $+$ or $-$ are **like terms** if they have identical variable factors with identical exponents.
2. **Linear Equation in One Variable:** An equation reducible to the form:

    $$ax + b = 0 \qquad (a, b \in \mathbb{R},\; a \neq 0)$$

3. **Linear Inequality:** A relation of the form $ax + b < 0$ (or $\le, >, \ge$) with $a \neq 0$.
4. **Absolute Value Equation:** An equation of the form $\lvert ax + b \rvert = c$ ($c \in \mathbb{R}$).

---

## E. Mathematical Development and Derivations

### 1. Solving $ax + b = 0$ ($a \neq 0$)
Using only the additive and multiplicative inverse axioms:
1. Add $-b$ to both sides: $ax + b + (-b) = 0 + (-b) \implies ax = -b$.
2. Since $a \neq 0$, $a^{-1}$ exists; multiply both sides by $a^{-1}$:

    $$a^{-1}(ax) = a^{-1}(-b) \implies x = -\frac{b}{a}$$

### 2. Why Multiplying an Inequality by a Negative Number Reverses It
Suppose $x < y$ and $c < 0$. By definition of order, $y - x > 0$ and $-c > 0$. Since the product of two positive numbers is positive:

$$(-c)(y - x) > 0 \implies -cy + cx > 0 \implies cx > cy$$

Multiplying (or dividing) an inequality by a **negative** number reverses the inequality sign!

### 3. Solving $\lvert E \rvert = c$
By definition of absolute value:
- If $c < 0$, the solution set is **empty** ($\emptyset$), because $\lvert E \rvert \ge 0$ always.
- If $c = 0$, $\lvert E \rvert = 0 \iff E = 0$.
- If $c > 0$, $\lvert E \rvert = c \iff E = c \text{ or } E = -c$.

---

## F. Theorems and Proofs

### Theorem 1 (Uniqueness of Linear Solution)
For $a, b \in \mathbb{R}$ with $a \neq 0$, the equation $ax + b = 0$ has **exactly one** solution, $x = -\frac{b}{a}$.

**Proof:**
*Existence:* Substituting $x = -\frac{b}{a}$ gives $a\left(-\frac{b}{a}\right) + b = -b + b = 0$.
*Uniqueness:* Suppose $x_1$ and $x_2$ are both solutions, so $ax_1 + b = 0$ and $ax_2 + b = 0$. Subtracting gives $a(x_1 - x_2) = 0$. Since $a \neq 0$, multiplying by $a^{-1}$ gives $x_1 - x_2 = 0$, so $x_1 = x_2$. $\blacksquare$

---

## G. Worked Examples

### Example 1 (Elementary): Linear Equation with Fractions
Solve $\frac{2x - 1}{3} - \frac{x + 2}{4} = 1$.

**Solution:**
Multiply both sides by $\operatorname{lcm}(3, 4) = 12$:

$$4(2x - 1) - 3(x + 2) = 12 \implies 8x - 4 - 3x - 6 = 12 \implies 5x - 10 = 12 \implies 5x = 22 \implies x = \frac{22}{5}$$

### Example 2 (Intermediate): Linear Inequality
Solve $5 - 3(x - 2) \le 2x + 1$.

**Solution:**
$5 - 3x + 6 \le 2x + 1 \implies 11 - 3x \le 2x + 1 \implies 10 \le 5x \implies x \ge 2$.

### Example 3 (Conceptual): Degenerate Linear Equations
Solve: (a) $2(x + 3) = 2x + 6$, (b) $2(x + 3) = 2x + 5$.

**Solution:**
- (a) $2x + 6 = 2x + 6 \implies 0 = 0$, which is **always true**: every $x \in \mathbb{R}$ is a solution (**identity**).
- (b) $2x + 6 = 2x + 5 \implies 6 = 5$, which is **always false**: no solution (**contradiction**, $\emptyset$).

### Example 4 (Challenging): Absolute Value Equation & Inequality
Solve $\lvert 2x - 5 \rvert = 7$ and $\lvert 2x - 5 \rvert < 7$.

**Solution:**
- Equation: $2x - 5 = 7 \implies x = 6$, or $2x - 5 = -7 \implies x = -1$. Solution set: $\{-1, 6\}$.
- Inequality: $-7 < 2x - 5 < 7 \implies -2 < 2x < 12 \implies -1 < x < 6$.

---

## H. Applications and Connections
- **Linear Interpolation (Lerp):** Given $a, b \in \mathbb{R}$ and $t \in [0, 1]$, $\operatorname{lerp}(a, b, t) = a + t(b - a)$ is a linear expression in $t$.

---

## I. Common Mistakes
1. **Forgetting to Flip the Inequality:** Writing $-2x < 6 \implies x < -3$ instead of $x > -3$.
2. **Dropping the Second Case in $\lvert E \rvert = c$:** Solving $\lvert x - 3 \rvert = 5$ as only $x = 8$, missing $x = -2$.

---

## J. Exercises

1. Solve: $4(x - 2) - (2x + 3) = 7$.
2. Solve: $\frac{x + 1}{2} + \frac{x - 3}{5} = 4$.
3. Solve and graph on a number line: $-3x + 4 \ge 19$.
4. Solve: $\lvert 3x + 2 \rvert = 10$ and $\lvert 3x + 2 \rvert = -4$.
5. A rectangle's length is $3\text{ cm}$ more than twice its width, and its perimeter is $36\text{ cm}$. Find its dimensions.
6. For what value(s) of $k$ does $k(x - 1) = 3x + 2$ have **no** solution?

---

## K. Solutions

1. $4x - 8 - 2x - 3 = 7 \implies 2x - 11 = 7 \implies 2x = 18 \implies x = 9$.
2. Multiply by $10$: $5(x + 1) + 2(x - 3) = 40 \implies 7x - 1 = 40 \implies x = \frac{41}{7}$.
3. $-3x \ge 15 \implies x \le -5$.
4. First: $3x + 2 = 10 \implies x = \frac{8}{3}$, or $3x + 2 = -10 \implies x = -4$. Second: $\emptyset$ (absolute value cannot be negative).
5. Let width $= w$, length $= 2w + 3$. Perimeter: $2(w + 2w + 3) = 36 \implies 3w + 3 = 18 \implies w = 5\text{ cm}$, length $= 13\text{ cm}$.
6. $kx - k = 3x + 2 \implies (k - 3)x = k + 2$. No solution occurs when $k - 3 = 0$ and $k + 2 \neq 0$, i.e., $k = 3$ (giving $0 = 5$).

---

## L. Mastery Assessment
- [ ] Derive $x = -b/a$ and prove why multiplying an inequality by $c < 0$ reverses it.
- [ ] Score at least 5/6 on the exercises above.
