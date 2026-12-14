# Chapter B.05: Elementary Functions, Exponentials, Logarithms & Sequences

**Primary References:** Serge Lang, *Basic Mathematics*, Ch. 13 (*Functions*); Harold R. Jacobs, *Elementary Algebra*, Ch. 2 & Ch. 17.  
**Prerequisites:** [Chapter B.04](04-quadratics-and-radicals.md), [Chapter A.05](../foundations/05-exponents-roots-and-radicals.md).

---

## A. Motivation

How do we solve $2^x = 10$ for $x$? Ordinary algebraic operations ($+, -, \times, \div, \sqrt{\cdot}$) cannot pull an unknown out of an exponent. To invert exponential growth—and to model everything from compound interest and radioactive decay to algorithm complexity ($O(\log n)$)—we need the **function** concept, **inverse functions**, and **logarithms**.

---

## B. Prerequisites

- Exponent laws ([Chapter A.05](../foundations/05-exponents-roots-and-radicals.md)).
- Solving linear and quadratic equations ([Chapters B.01–B.04](04-quadratics-and-radicals.md)).

---

## C. Conceptual Introduction

A **relation** pairs inputs with outputs. A **function** is a special relation that is *deterministic*: every valid input $x$ produces **exactly one** output $f(x)$. If a function never sends two different inputs to the same output, we can reverse its arrows to get its **inverse function** $f^{-1}$.

The logarithm $\log_b(y)$ is simply the inverse of the exponential $b^x$: it asks *"To what power must I raise base $b$ to get $y$?"*

---

## D. Formal Mathematical Definitions

1. **Function ($f \colon A \to B$):** A rule assigning to each element $x \in A$ (**domain**) a unique element $f(x) \in B$ (**codomain**). The **range** is $\{f(x) \mid x \in A\} \subseteq B$.
2. **Function Composition:** For $f \colon B \to C$ and $g \colon A \to B$, $(f \circ g)(x) \stackrel{\text{def}}{=} f(g(x))$.
3. **Inverse Function ($f^{-1}$):** If $f \colon A \to B$ is one-to-one ($f(x_1) = f(x_2) \implies x_1 = x_2$) and onto its range, then $f^{-1}$ satisfies $f^{-1}(f(x)) = x$ and $f(f^{-1}(y)) = y$.
4. **Logarithm ($\log_b y$):** For base $b > 0, b \neq 1$, and $y > 0$:

    $$x = \log_b(y) \iff b^x = y$$

5. **Sequences:** A function $a \colon \mathbb{N} \to \mathbb{R}$, written $a_1, a_2, a_3, \dots$:
   - **Arithmetic sequence:** $a_{n+1} = a_n + d$ ($a_n = a_1 + (n - 1)d$).
   - **Geometric sequence:** $a_{n+1} = r \cdot a_n$ ($a_n = a_1 r^{n-1}$).

---

## E. Mathematical Development and Derivations

### 1. Deriving the Three Logarithm Laws from Exponent Laws
Let $b > 0, b \neq 1$, and $M, N > 0$. Set $u = \log_b M$ and $v = \log_b N$, so $M = b^u$ and $N = b^v$.
1. **Product Rule:** $MN = b^u b^v = b^{u + v}$. By definition of $\log_b$:

    $$\log_b(MN) = u + v = \log_b M + \log_b N$$

2. **Quotient Rule:** $\frac{M}{N} = \frac{b^u}{b^v} = b^{u - v}$, so:

    $$\log_b\left(\frac{M}{N}\right) = u - v = \log_b M - \log_b N$$

3. **Power Rule:** $M^k = (b^u)^k = b^{ku}$, so:

    $$\log_b(M^k) = ku = k \log_b M$$

### 2. Change-of-Base Formula
Let $y = \log_b x$, so $b^y = x$. Take $\log_c$ of both sides (for any valid base $c > 0, c \neq 1$):

$$\log_c(b^y) = \log_c x \implies y \log_c b = \log_c x \implies \log_b x = \frac{\log_c x}{\log_c b}$$

---

## F. Theorems and Proofs

### Theorem 1 (Sum of a Finite Arithmetic Sequence)
For an arithmetic sequence $a_1, a_2, \dots, a_n$ with common difference $d$:

$$S_n = \sum_{k=1}^n a_k = \frac{n(a_1 + a_n)}{2}$$

**Proof (Gauss's Pairing Method):**
Write $S_n$ forward and backward:

$$S_n = a_1 + (a_1 + d) + \dots + a_n$$

$$S_n = a_n + (a_n - d) + \dots + a_1$$

Adding vertically, each of the $n$ columns sums to $a_1 + a_n$. Therefore $2S_n = n(a_1 + a_n)$, so $S_n = \frac{n(a_1 + a_n)}{2}$. $\blacksquare$

### Theorem 2 (Sum of a Finite Geometric Sequence)
For a geometric sequence $a_1, a_1 r, \dots, a_1 r^{n-1}$ with $r \neq 1$:

$$S_n = \sum_{k=0}^{n-1} a_1 r^k = a_1 \frac{1 - r^n}{1 - r}$$

**Proof:**
Multiply $S_n = a_1 + a_1 r + \dots + a_1 r^{n-1}$ by $r$:

$$r S_n = a_1 r + a_1 r^2 + \dots + a_1 r^n$$

Subtracting $rS_n$ from $S_n$ cancels all middle terms (telescoping):

$$(1 - r)S_n = a_1 - a_1 r^n = a_1(1 - r^n) \implies S_n = a_1 \frac{1 - r^n}{1 - r} \quad (r \neq 1). \quad \blacksquare$$

---

## G. Worked Examples

### Example 1 (Elementary): Domain and Composition
Let $f(x) = \sqrt{x - 2}$ and $g(x) = x^2 + 1$. Find the domain of $f$, and compute $(f \circ g)(x)$ and $(g \circ f)(3)$.

**Solution:**
- Domain of $f$: requires $x - 2 \ge 0 \implies x \ge 2$, i.e., $[2, \infty)$.
- $(f \circ g)(x) = f(x^2 + 1) = \sqrt{(x^2 + 1) - 2} = \sqrt{x^2 - 1}$.
- $(g \circ f)(3) = g(\sqrt{3 - 2}) = g(1) = 1^2 + 1 = 2$.

### Example 2 (Intermediate): Finding an Inverse Function
Find the inverse of $f(x) = \frac{2x + 1}{x - 3}$ ($x \neq 3$).

**Solution:**
Set $y = \frac{2x + 1}{x - 3}$ and solve for $x$:
$y(x - 3) = 2x + 1 \implies yx - 3y = 2x + 1 \implies x(y - 2) = 3y + 1 \implies x = \frac{3y + 1}{y - 2}$.
Thus $f^{-1}(x) = \frac{3x + 1}{x - 2}$ ($x \neq 2$).

### Example 3 (Challenging): Solving a Logarithmic Equation
Solve $\log_2(x) + \log_2(x - 2) = 3$.

**Solution:**
Domain requires $x > 0$ and $x - 2 > 0$, so $x > 2$. Combine using the Product Rule:
$\log_2(x(x - 2)) = 3 \implies x(x - 2) = 2^3 = 8 \implies x^2 - 2x - 8 = 0 \implies (x - 4)(x + 2) = 0$.
Since $x > 2$, $x = -2$ is outside the domain; only $x = 4$ is valid.

---

## H. Applications and Connections
- **Mipmapping & Binary Trees:** A texture of size $2^k \times 2^k$ has $\log_2(2^k) + 1 = k + 1$ mipmap levels; a balanced binary tree of $N$ nodes has height $\approx \log_2 N$.

---

## I. Common Mistakes
1. **Assuming $\log_b(M + N) = \log_b M + \log_b N$:** False! $\log_b(M \cdot N) = \log_b M + \log_b N$.
2. **Forgetting Domain Restrictions in $\log_b$ Equations:** Always check that every argument inside $\log_b(\cdot)$ is strictly positive.

---

## J. Exercises

1. Find the domain of $f(x) = \frac{1}{\sqrt{9 - x^2}}$.
2. Evaluate: (a) $\log_3(81)$, (b) $\log_2\left(\frac{1}{16}\right)$, (c) $5^{\log_5 7}$.
3. Solve for $x$: $3^{2x - 1} = 27$.
4. Solve for $x$: $\log_3(x + 4) - \log_3(x - 2) = 2$.
5. Compute the sum $3 + 7 + 11 + \dots + 79$.
6. Compute the sum $1 + \frac{1}{2} + \frac{1}{4} + \dots + \frac{1}{2^{10}}$.

---

## K. Solutions

1. Requires $9 - x^2 > 0 \implies x^2 < 9 \implies -3 < x < 3$.
2. (a) $4$ ($3^4 = 81$); (b) $-4$ ($2^{-4} = \frac{1}{16}$); (c) $7$ (by definition of inverse).
3. $3^{2x - 1} = 3^3 \implies 2x - 1 = 3 \implies x = 2$.
4. Domain: $x > 2$. $\log_3\left(\frac{x+4}{x-2}\right) = 2 \implies \frac{x+4}{x-2} = 9 \implies x + 4 = 9x - 18 \implies 8x = 22 \implies x = \frac{11}{4} > 2$.
5. Arithmetic with $a_1 = 3, d = 4, a_n = 79$. $79 = 3 + 4(n - 1) \implies n = 20$. $S_{20} = \frac{20(3 + 79)}{2} = 820$.
6. Geometric with $a_1 = 1, r = \frac{1}{2}, n = 11$ terms: $S_{11} = \frac{1 - (1/2)^{11}}{1 - 1/2} = 2\left(1 - \frac{1}{2048}\right) = \frac{2047}{1024}$.

---

## L. Mastery Assessment
- [ ] Derive all three logarithm laws and the change-of-base formula from exponent laws.
- [ ] Prove the finite arithmetic and geometric sum formulas.
- [ ] Score at least 5/6 on the exercises above.
