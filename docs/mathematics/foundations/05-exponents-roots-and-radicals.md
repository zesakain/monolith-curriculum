# Chapter A.05: Exponents, Roots, Radicals & Order of Operations

**Primary References:** Serge Lang, *Basic Mathematics*, Ch. 3 (*Powers and Roots*); Harold R. Jacobs, *Elementary Algebra*, Ch. 8 & Ch. 12.  
**Prerequisites:** [Chapter A.02](02-arithmetic-operations-and-properties.md), [Chapter A.03](03-fractions-decimals-ratios-percentages.md).

---

## A. Motivation

Repeated addition gives multiplication: $a + a + a = 3a$. What happens when we repeat **multiplication** ($a \cdot a \cdot a \cdot a$)? We need compact notation—**exponents**—and we need to know what $a^0$, $a^{-n}$, and $a^{1/n}$ mean so that the laws of exponents remain consistent everywhere.

At the same time, reversing $x^2 = 2$ leads to **roots and radicals** ($\sqrt{2}$), and mixing addition, multiplication, and exponentiation in a single expression requires a strict, unambiguous **order of operations**.

---

## B. Prerequisites

- Multiplication, multiplicative inverses, and fraction arithmetic ([Chapters A.02–A.03](03-fractions-decimals-ratios-percentages.md)).
- Real numbers $\mathbb{R}$ and order ($a > 0$) ([Chapter A.01](01-mathematical-language-and-numbers.md)).

---

## C. Conceptual Introduction

For positive integers $n \in \mathbb{N}$, $a^n$ simply means multiplying $n$ copies of $a$ together. From that definition alone, multiplying $a^m$ by $a^n$ puts $m$ copies next to $n$ copies, giving $a^{m+n}$.

If we **demand** that the rule $a^m \cdot a^n = a^{m+n}$ continue to hold even when $m = 0$, negative, or fractional, then the meanings of $a^0$, $a^{-n}$, and $a^{1/n}$ are not arbitrary conventions—they are **forced** by algebra!

---

## D. Formal Mathematical Definitions

1. **Positive Integer Exponents:** For $a \in \mathbb{R}$ and $n \in \mathbb{N}$:

    $$a^n \stackrel{\text{def}}{=} \underbrace{a \cdot a \cdots a}_{n \text{ factors}}$$

2. **Zero and Negative Integer Exponents:** For $a \neq 0$ and $n \in \mathbb{N}$:

    $$a^0 \stackrel{\text{def}}{=} 1, \qquad a^{-n} \stackrel{\text{def}}{=} \frac{1}{a^n}$$

3. **Principal $n$-th Root ($\sqrt[n]{a}$):**
   - For $a \ge 0$ and $n \in \mathbb{N}$, $\sqrt[n]{a}$ is the unique **non-negative** real number $r \ge 0$ such that $r^n = a$.
   - For $a < 0$ and $n$ odd, $\sqrt[n]{a}$ is the unique real number $r$ such that $r^n = a$.
   - For $a < 0$ and $n$ even, $\sqrt[n]{a}$ is **not** a real number (because $r^{2k} \ge 0$ for all $r \in \mathbb{R}$).
4. **Rational Exponents:** For $a > 0$ and $m \in \mathbb{Z}, n \in \mathbb{N}$:

    $$a^{1/n} \stackrel{\text{def}}{=} \sqrt[n]{a}, \qquad a^{m/n} \stackrel{\text{def}}{=} (\sqrt[n]{a})^m = \sqrt[n]{a^m}$$

5. **Order of Operations:**
   1. Grouping symbols: $(\,)$, $[\,]$, fraction bars, and radical bars.
   2. Exponents and roots (evaluated right-to-left for stacked powers: $a^{b^c} = a^{(b^c)}$).
   3. Multiplication and division (left-to-right).
   4. Addition and subtraction (left-to-right).

---

## E. Mathematical Development and Derivations

### 1. Why $a^0 = 1$ and $a^{-n} = \frac{1}{a^n}$ (for $a \neq 0$)
Suppose we want $a^m \cdot a^n = a^{m+n}$ to hold for all integers.
- Setting $m = 0$: $a^0 \cdot a^n = a^{0+n} = a^n$. Since $a \neq 0$, $a^n \neq 0$, so dividing by $a^n$ forces $a^0 = 1$.
- Setting $m = -n$: $a^{-n} \cdot a^n = a^{-n + n} = a^0 = 1$. Dividing by $a^n$ forces $a^{-n} = \frac{1}{a^n}$.

*(Note: $0^0$ is left indeterminate in arithmetic/analysis because $0^n = 0$ for $n > 0$ conflicts with $a^0 = 1$ for $a \neq 0$.)*

### 2. Why $a^{1/n} = \sqrt[n]{a}$ (for $a > 0$)
If $(a^p)^q = a^{pq}$ holds for fractional exponents, then:

$$\left(a^{1/n}\right)^n = a^{(1/n) \cdot n} = a^1 = a$$

Therefore, $a^{1/n}$ must be a number whose $n$-th power is $a$, namely $\sqrt[n]{a}$.

### 3. The Five Core Exponent Laws
For $a, b > 0$ and $x, y \in \mathbb{Q}$ (and for all $a, b \neq 0$ when $x, y \in \mathbb{Z}$):
1. $a^x a^y = a^{x+y}$
2. $\frac{a^x}{a^y} = a^{x-y}$
3. $(a^x)^y = a^{xy}$
4. $(ab)^x = a^x b^x$
5. $\left(\frac{a}{b}\right)^x = \frac{a^x}{b^x}$

---

## F. Theorems and Proofs

### Theorem 1 (Product Rule for Radicals): For $a \ge 0, b \ge 0$ and $n \in \mathbb{N}$, $\sqrt[n]{ab} = \sqrt[n]{a}\sqrt[n]{b}$.

**Proof:**
Let $x = \sqrt[n]{a} \ge 0$ and $y = \sqrt[n]{b} \ge 0$, so $x^n = a$ and $y^n = b$. Since $x \ge 0$ and $y \ge 0$, their product $xy \ge 0$. Using commutativity and associativity of multiplication:

$$(xy)^n = x^n y^n = ab$$

By definition, $\sqrt[n]{ab}$ is the unique non-negative number whose $n$-th power is $ab$. Since $xy \ge 0$ and $(xy)^n = ab$, we must have $xy = \sqrt[n]{ab}$. $\blacksquare$

### Theorem 2 (Irrationality of $\sqrt{2}$ — Classical Proof by Contradiction)
$\sqrt{2} \notin \mathbb{Q}$ (no fraction $\frac{p}{q}$ satisfies $\left(\frac{p}{q}\right)^2 = 2$).

**Proof:**
Suppose for contradiction that $\sqrt{2} = \frac{p}{q}$ where $p, q \in \mathbb{Z}$, $q > 0$, and $\frac{p}{q}$ is in **lowest terms** (so $\gcd(p, q) = 1$, meaning $p$ and $q$ are not both even). Squaring both sides gives:

$$2 = \frac{p^2}{q^2} \implies p^2 = 2q^2$$

Thus $p^2$ is even. Since the square of any odd integer is odd (Chapter A.02, Exercise 9), $p$ itself must be even: write $p = 2k$ for some $k \in \mathbb{Z}$. Substituting gives:

$$(2k)^2 = 2q^2 \implies 4k^2 = 2q^2 \implies q^2 = 2k^2$$

Thus $q^2$ is even, which forces $q$ to be even as well. Hence both $p$ and $q$ are divisible by $2$, contradicting $\gcd(p, q) = 1$. Therefore $\sqrt{2} \notin \mathbb{Q}$. $\blacksquare$

---

## G. Worked Examples

### Example 1 (Elementary): Order of Operations & Negative Bases
Evaluate: (a) $-3^2$, (b) $(-3)^2$, (c) $2 + 3 \cdot 4^2$.

**Solution:**
- (a) $-3^2 = -(3^2) = -9$ (exponents bind tighter than unary negation).
- (b) $(-3)^2 = (-3)(-3) = 9$.
- (c) $2 + 3 \cdot 16 = 2 + 48 = 50$.

### Example 2 (Intermediate): Rational Exponents
Evaluate $27^{-2/3}$ and $\left(\frac{16}{81}\right)^{3/4}$.

**Solution:**
- $27^{-2/3} = \frac{1}{27^{2/3}} = \frac{1}{(\sqrt[3]{27})^2} = \frac{1}{3^2} = \frac{1}{9}$.
- $\left(\frac{16}{81}\right)^{3/4} = \left(\frac{\sqrt[4]{16}}{\sqrt[4]{81}}\right)^3 = \left(\frac{2}{3}\right)^3 = \frac{8}{27}$.

### Example 3 (Conceptual): Why $\sqrt{x^2} = \lvert x \rvert$, NOT $x$
Evaluate $\sqrt{(-5)^2}$.

**Solution:**
$\sqrt{(-5)^2} = \sqrt{25} = 5 = \lvert -5 \rvert$. By definition, $\sqrt{\cdot}$ always returns the **non-negative** root!

### Example 4 (Challenging): Simplifying Radicals
Simplify $\sqrt{72} - \sqrt{18} + \frac{6}{\sqrt{2}}$.

**Solution:**
- $\sqrt{72} = \sqrt{36 \cdot 2} = 6\sqrt{2}$
- $\sqrt{18} = \sqrt{9 \cdot 2} = 3\sqrt{2}$
- $\frac{6}{\sqrt{2}} = \frac{6\sqrt{2}}{2} = 3\sqrt{2}$
Total: $6\sqrt{2} - 3\sqrt{2} + 3\sqrt{2} = 6\sqrt{2}$.

---

## H. Applications and Connections
- **Geometry & Graphics:** Euclidean distance $\sqrt{(x_2 - x_1)^2 + (y_2 - y_1)^2}$ and vector normalization $\frac{\mathbf{v}}{\|\mathbf{v}\|}$.
- **Scientific Notation & IEEE-754:** Floating-point numbers represent values in base-2 scientific notation $m \cdot 2^e$.

---

## I. Common Mistakes
1. **Freshman's Dream:** Writing $\sqrt{a + b} = \sqrt{a} + \sqrt{b}$ or $(a + b)^2 = a^2 + b^2$. Counterexample: $\sqrt{9 + 16} = \sqrt{25} = 5 \neq 3 + 4 = 7$.
2. **Writing $\sqrt{x^2} = x$:** Fails for $x < 0$; the true identity is $\sqrt{x^2} = \lvert x \rvert$.
3. **Confusing $-a^n$ with $(-a)^n$:** $-2^4 = -16$, whereas $(-2)^4 = +16$.

---

## J. Exercises

1. Evaluate: (a) $5^0 + 5^{-1}$, (b) $-4^2 + (-4)^2$, (c) $64^{-1/2}$.
2. Simplify using positive exponents only (assume $x, y > 0$): $\dfrac{(x^2 y^{-3})^2}{x^{-1} y^2}$.
3. Simplify: $\sqrt{50} + 3\sqrt{8} - \sqrt{32}$.
4. Rationalize the denominator: $\frac{10}{\sqrt{5}}$.
5. Explain why $\sqrt{a^2 + b^2} \neq a + b$ for $a, b > 0$ by squaring both sides.
6. Prove that $\sqrt{3} \notin \mathbb{Q}$. *(Hint: Adapt Theorem 2 using divisibility by $3$, noting that if $3 \nmid p$, then $p = 3k + 1$ or $3k + 2$, and in both cases $3 \nmid p^2$.)*

---

## K. Solutions

1. (a) $1 + \frac{1}{5} = \frac{6}{5}$; (b) $-16 + 16 = 0$; (c) $\frac{1}{\sqrt{64}} = \frac{1}{8}$.
2. $\frac{x^4 y^{-6}}{x^{-1} y^2} = x^{4 - (-1)} y^{-6 - 2} = x^5 y^{-8} = \frac{x^5}{y^8}$.
3. $5\sqrt{2} + 3(2\sqrt{2}) - 4\sqrt{2} = (5 + 6 - 4)\sqrt{2} = 7\sqrt{2}$.
4. $\frac{10}{\sqrt{5}} \cdot \frac{\sqrt{5}}{\sqrt{5}} = \frac{10\sqrt{5}}{5} = 2\sqrt{5}$.
5. $(a + b)^2 = a^2 + 2ab + b^2 > a^2 + b^2$ since $2ab > 0$. Taking square roots preserves strict inequality on positive numbers, so $a + b > \sqrt{a^2 + b^2}$.
6. **Proof:** Suppose $\sqrt{3} = \frac{p}{q}$ in lowest terms ($\gcd(p, q) = 1$). Then $p^2 = 3q^2$, so $3 \mid p^2$. If $3 \nmid p$, then $p = 3k + r$ with $r \in \{1, 2\}$, so $p^2 = 9k^2 + 6kr + r^2 = 3(3k^2 + 2kr) + r^2$; since $r^2 \in \{1, 4\}$, $3 \nmid p^2$, a contradiction. Thus $3 \mid p$, so $p = 3m$, giving $9m^2 = 3q^2 \implies q^2 = 3m^2$, so $3 \mid q$ too, contradicting $\gcd(p, q) = 1$. $\blacksquare$

---

## L. Mastery Assessment
- [ ] Derive $a^0 = 1$ and $a^{-n} = \frac{1}{a^n}$ from $a^m a^n = a^{m+n}$.
- [ ] Prove that $\sqrt{2}$ is irrational.
- [ ] Score at least 5/6 on the exercises above.
