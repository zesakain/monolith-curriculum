# Chapter B.03: Polynomials, Factoring & Rational Expressions

**Primary References:** Harold R. Jacobs, *Elementary Algebra*, Ch. 9–11.  
**Prerequisites:** [Chapter B.01](01-variables-expressions-and-linear-equations.md), [Chapter A.03](../foundations/03-fractions-decimals-ratios-percentages.md).

---

## A. Motivation

Linear expressions describe constant rates, but area, acceleration, curvature, and splines require higher powers of $x$: **polynomials** ($ax^2 + bx + c$, $ax^3 + \dots$). Just as factoring integers into primes reveals their divisors and simplifies fractions, **factoring polynomials** reveals their roots and simplifies **rational expressions**.

---

## B. Prerequisites

- Exponent laws ([Chapter A.05](../foundations/05-exponents-roots-and-radicals.md)) and distributivity ([Chapter A.02](../foundations/02-arithmetic-operations-and-properties.md)).

---

## C. Conceptual Introduction

A polynomial in $x$ is built using only addition, subtraction, and multiplication of $x$ and constants—never division by $x$ or fractional exponents of $x$. Dividing one polynomial by another produces a **rational expression**, which obeys the exact same rules as numerical fractions, except we must guard against denominators becoming $0$.

---

## D. Formal Mathematical Definitions

1. **Polynomial in $x$:** An expression of the form:

    $$P(x) = a_n x^n + a_{n-1} x^{n-1} + \dots + a_1 x + a_0 \qquad (a_i \in \mathbb{R})$$

    If $a_n \neq 0$, $n \in \mathbb{W}$ is the **degree** of $P(x)$ and $a_n$ is the **leading coefficient**.
2. **Rational Expression:** A quotient $\frac{P(x)}{Q(x)}$ where $P(x), Q(x)$ are polynomials and $Q(x)$ is not the zero polynomial. Its **domain** excludes all $x$ such that $Q(x) = 0$.

---

## E. Mathematical Development and Derivations

### 1. Core Factoring Identities (Derived by Distributivity)
- **Difference of Squares:**

    $$(a + b)(a - b) = a^2 - ab + ba - b^2 = a^2 - b^2$$

- **Square of a Sum / Difference:**

    $$(a \pm b)^2 = a^2 \pm 2ab + b^2$$

- **Difference and Sum of Cubes:**

    $$(a - b)(a^2 + ab + b^2) = a^3 + a^2b + ab^2 - a^2b - ab^2 - b^3 = a^3 - b^3$$

    $$(a + b)(a^2 - ab + b^2) = a^3 - a^2b + ab^2 + a^2b - ab^2 + b^3 = a^3 + b^3$$

---

## F. Theorems and Proofs

### Theorem 1 (Zero-Product Property in $\mathbb{R}$)
For all $a, b \in \mathbb{R}$, $ab = 0 \iff a = 0 \text{ or } b = 0$.

**Proof:**
($\Leftarrow$) If $a = 0$ or $b = 0$, then $ab = 0$ by Theorem 1 of Chapter A.02.
($\Rightarrow$) Suppose $ab = 0$. If $a = 0$, we are done. If $a \neq 0$, then $a^{-1}$ exists; multiplying both sides by $a^{-1}$ gives $a^{-1}(ab) = a^{-1} \cdot 0 \implies b = 0$. $\blacksquare$

---

## G. Worked Examples

### Example 1 (Elementary): Polynomial Multiplication
Expand $(2x - 3)(x^2 + 4x - 1)$.

**Solution:**
$2x(x^2 + 4x - 1) - 3(x^2 + 4x - 1) = (2x^3 + 8x^2 - 2x) - (3x^2 + 12x - 3) = 2x^3 + 5x^2 - 14x + 3$.

### Example 2 (Intermediate): Factoring Trinomials & Grouping
Factor: (a) $6x^2 + 11x - 10$, (b) $x^3 - 2x^2 - 9x + 18$.

**Solution:**
- (a) Find two numbers multiplying to $6(-10) = -60$ and adding to $11$: $15$ and $-4$.
  $6x^2 + 15x - 4x - 10 = 3x(2x + 5) - 2(2x + 5) = (3x - 2)(2x + 5)$.
- (b) Group: $x^2(x - 2) - 9(x - 2) = (x^2 - 9)(x - 2) = (x - 3)(x + 3)(x - 2)$.

### Example 3 (Challenging): Simplifying & Adding Rational Expressions
Simplify $\dfrac{x}{x^2 - 9} - \dfrac{2}{x^2 + 4x + 3}$ and state domain restrictions.

**Solution:**
Factor denominators: $x^2 - 9 = (x - 3)(x + 3)$ and $x^2 + 4x + 3 = (x + 1)(x + 3)$.
Domain restrictions: $x \neq 3, -3, -1$. Common denominator: $(x - 3)(x + 3)(x + 1)$:

$$\frac{x(x + 1) - 2(x - 3)}{(x - 3)(x + 3)(x + 1)} = \frac{x^2 + x - 2x + 6}{(x - 3)(x + 3)(x + 1)} = \frac{x^2 - x + 6}{(x - 3)(x + 3)(x + 1)}$$

---

## H. Applications and Connections
- **Bézier Curves & Splines:** Polynomials in $t \in [0, 1]$ form the basis of parametric curves in computer graphics.

---

## I. Common Mistakes
1. **Canceling Terms Instead of Factors:** Writing $\frac{x^2 + 4}{x^2} = 4$ instead of $1 + \frac{4}{x^2}$.
2. **Forgetting Domain Restrictions After Canceling:** $\frac{x^2 - 1}{x - 1} = x + 1$ holds **only** for $x \neq 1$.

---

## J. Exercises

1. Expand and simplify: $(3x - 2)^2 - (x + 4)(x - 4)$.
2. Factor completely: (a) $4x^2 - 49$, (b) $2x^2 - 7x - 15$, (c) $8x^3 - 27$.
3. Simplify and state domain restrictions: $\dfrac{x^2 - 5x + 6}{x^2 - 9} \div \dfrac{x - 2}{x + 3}$.
4. Combine into a single fraction: $\dfrac{3}{x - 2} + \dfrac{1}{x + 2} - \dfrac{4x}{x^2 - 4}$.
5. Prove that for any integer $n$, $n^3 - n$ is always divisible by $6$. *(Hint: Factor $n^3 - n$ completely.)*

---

## K. Solutions

1. $(9x^2 - 12x + 4) - (x^2 - 16) = 8x^2 - 12x + 20$.
2. (a) $(2x - 7)(2x + 7)$; (b) $(2x + 3)(x - 5)$; (c) $(2x - 3)(4x^2 + 6x + 9)$.
3. $\frac{(x - 2)(x - 3)}{(x - 3)(x + 3)} \cdot \frac{x + 3}{x - 2} = 1$, valid for $x \neq 3, -3, 2$.
4. $\frac{3(x + 2) + (x - 2) - 4x}{(x - 2)(x + 2)} = \frac{3x + 6 + x - 2 - 4x}{x^2 - 4} = \frac{4}{x^2 - 4}$ ($x \neq \pm 2$).
5. **Proof:** $n^3 - n = n(n^2 - 1) = (n - 1)n(n + 1)$, the product of three consecutive integers. Among any three consecutive integers, at least one is even ($2 \mid (n^3 - n)$) and exactly one is divisible by $3$ ($3 \mid (n^3 - n)$). Since $\gcd(2, 3) = 1$, $6 \mid (n^3 - n)$. $\blacksquare$

---

## L. Mastery Assessment
- [ ] Derive the difference of squares and difference of cubes identities.
- [ ] Factor quadratics with leading coefficient $a \neq 1$ and simplify rational expressions with domain restrictions.
- [ ] Score at least 4/5 on the exercises above.
