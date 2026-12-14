# Chapter A.04: Prime Numbers, Greatest Common Divisor & Least Common Multiple

**Primary References:** Courant & Robbins, *What Is Mathematics?*, Ch. I; Serge Lang, *Basic Mathematics*, Ch. 1.  
**Prerequisites:** [Chapter A.02](02-arithmetic-operations-and-properties.md) (divisibility $d \mid n$), [Chapter A.03](03-fractions-decimals-ratios-percentages.md).

---

## A. Motivation

How do we systematically reduce a large fraction like $\frac{1071}{462}$ to lowest terms without guessing factors? How do we find the exact least common denominator of two large integers? And why can every positive integer greater than $1$ be broken down into a **unique** product of indivisible building blocks?

The integers are built multiplicatively out of **prime numbers**—just as molecules are built out of atoms. Understanding primes, the **Division Algorithm**, **Greatest Common Divisor (GCD)**, and **Least Common Multiple (LCM)** turns guesswork into exact algorithms.

---

## B. Prerequisites

- Divisibility $d \mid n$ and Linearity of Divisibility (Theorem 3 of [Chapter A.02](02-arithmetic-operations-and-properties.md)).

---

## C. Conceptual Introduction

Consider the number $12$: we can factor it as $12 = 2 \times 6 = 2 \times 2 \times 3$. Notice that $2$ and $3$ cannot be factored into smaller positive integers greater than $1$. They are **primes**—the multiplicative atoms of $\mathbb{Z}$.

When comparing two integers $a$ and $b$:
- Their **GCD** is the largest integer that divides both $a$ and $b$ (used to simplify $\frac{a}{b}$).
- Their **LCM** is the smallest positive integer divisible by both $a$ and $b$ (used to find common denominators).

---

## D. Formal Mathematical Definitions

1. **Prime and Composite Numbers:**
   - An integer $p > 1$ is **prime** if its only positive divisors are $1$ and $p$.
   - An integer $n > 1$ that is not prime is **composite** (meaning $n = ab$ for some integers $1 < a, b < n$).
   - *(Note: $1$ is **neither** prime nor composite; excluding $1$ from primes is required for unique prime factorization.)*
2. **Greatest Common Divisor ($\gcd(a, b)$):**
   For integers $a, b$ (not both $0$), $\gcd(a, b)$ is the largest positive integer $d$ such that $d \mid a$ and $d \mid b$. If $\gcd(a, b) = 1$, $a$ and $b$ are **coprime** (relatively prime).
3. **Least Common Multiple ($\operatorname{lcm}(a, b)$):**
   For nonzero integers $a, b$, $\operatorname{lcm}(a, b)$ is the smallest positive integer $m$ such that $a \mid m$ and $b \mid m$.

---

## E. Mathematical Development and Derivations

### 1. The Division Algorithm (Quotient-Remainder Property)
For any integer $a$ and positive integer $b > 0$, there exist **unique** integers $q$ (quotient) and $r$ (remainder) such that:

$$a = bq + r \qquad \text{with } 0 \le r < b$$

### 2. Why the Euclidean Algorithm Works
Suppose $a = bq + r$. What is the relationship between $\gcd(a, b)$ and $\gcd(b, r)$?
- If $d$ divides both $a$ and $b$, then by Linearity of Divisibility, $d$ divides $a - bq = r$. So $d$ divides both $b$ and $r$.
- Conversely, if $d$ divides both $b$ and $r$, then $d$ divides $bq + r = a$. So $d$ divides both $a$ and $b$.

Since $(a, b)$ and $(b, r)$ have the **exact same set of common divisors**, they have the **exact same greatest common divisor**:

$$\gcd(a, b) = \gcd(b, r)$$

Replacing $(a, b)$ with $(b, r)$ strictly decreases the second number ($0 \le r < b$), so repeating this step must eventually reach remainder $0$, at which point $\gcd(d, 0) = d$.

---

## F. Theorems and Proofs

### Theorem 1 (Infinitude of Primes — Euclid)
There are infinitely many prime numbers.

**Proof (by Contradiction):**
Suppose for contradiction that there are only finitely many primes: $p_1, p_2, \dots, p_n$. Consider the integer:

$$N = (p_1 p_2 \cdots p_n) + 1$$

Since $N > 1$, $N$ has at least one prime factor $p$. Because $p_1, \dots, p_n$ is assumed to be the complete list of all primes, $p$ must equal one of $p_i$. Therefore $p \mid (p_1 p_2 \cdots p_n)$. Since $p \mid N$ as well, by Linearity of Divisibility:

$$p \mid (N - p_1 p_2 \cdots p_n) = 1$$

No prime $p > 1$ can divide $1$, a contradiction. Thus there are infinitely many primes. $\blacksquare$

### Theorem 2 (Fundamental Theorem of Arithmetic — Statement)
Every integer $n > 1$ can be written as a product of prime numbers, and this factorization is **unique** up to the order of the factors:

$$n = p_1^{e_1} p_2^{e_2} \cdots p_k^{e_k} \quad (p_1 < p_2 < \dots < p_k \text{ primes},\; e_i \ge 1)$$

*(Existence follows by strong induction: if $n$ is prime, we are done; if $n = ab$ with $1 < a, b < n$, factor $a$ and $b$. Uniqueness is proved rigorously in Division J using Euclid's Lemma.)*

### Theorem 3 (GCD–LCM Product Identity)
For any positive integers $a, b$:

$$\gcd(a, b) \cdot \operatorname{lcm}(a, b) = a \cdot b$$

*(From prime factorizations $a = \prod p_i^{\alpha_i}$ and $b = \prod p_i^{\beta_i}$: $\gcd(a, b) = \prod p_i^{\min(\alpha_i, \beta_i)}$ and $\operatorname{lcm}(a, b) = \prod p_i^{\max(\alpha_i, \beta_i)}$. Since $\min(\alpha, \beta) + \max(\alpha, \beta) = \alpha + \beta$ for all $\alpha, \beta$, multiplying them yields $\prod p_i^{\alpha_i + \beta_i} = ab$. $\blacksquare$)*

---

## G. Worked Examples

### Example 1 (Elementary): Prime Factorization
Find the prime factorization of $360$.

**Solution:**
$360 = 36 \times 10 = (6 \times 6) \times (2 \times 5) = (2 \cdot 3)(2 \cdot 3)(2 \cdot 5) = 2^3 \cdot 3^2 \cdot 5$.

### Example 2 (Intermediate): Reducing a Fraction via Euclidean Algorithm
Reduce $\frac{1071}{462}$ to lowest terms using the Euclidean Algorithm.

**Solution:**
1. $1071 = 462 \cdot 2 + 147 \implies \gcd(1071, 462) = \gcd(462, 147)$
2. $462 = 147 \cdot 3 + 21 \implies \gcd(462, 147) = \gcd(147, 21)$
3. $147 = 21 \cdot 7 + 0 \implies \gcd(147, 21) = 21$.

Divide numerator and denominator by $21$: $\frac{1071 \div 21}{462 \div 21} = \frac{51}{22}$.

### Example 3 (Conceptual): Why $1$ Is Not Prime
Explain what breaks if $1$ were classified as a prime number.

**Solution:**
Unique factorization (Theorem 2) would fail: $6 = 2 \cdot 3 = 1 \cdot 2 \cdot 3 = 1^2 \cdot 2 \cdot 3 = \dots$ would have infinitely many different prime factorizations.

### Example 4 (Challenging): Computing LCM of Large Numbers
Find $\operatorname{lcm}(462, 1071)$.

**Solution:**
Using Theorem 3 and Example 2 ($\gcd(1071, 462) = 21$):

$$\operatorname{lcm}(462, 1071) = \frac{462 \cdot 1071}{21} = 22 \cdot 1071 = 23562$$

### Example 5 (Application): Synchronizing Periodic Events
Two gears with $18$ teeth and $24$ teeth mesh together at a marked tooth. After how many teeth of rotation will the same two teeth meet again?

**Solution:**
They meet whenever the total number of teeth rotated is a multiple of both $18$ and $24$. The first return is $\operatorname{lcm}(18, 24) = \frac{18 \cdot 24}{\gcd(18, 24)} = \frac{432}{6} = 72$ teeth.

---

## H. Applications and Connections
- **Exact Rational Arithmetic:** Every rational library uses $\gcd$ to keep $\frac{p}{q}$ canonical.
- **Number Theory (Division J) & Cryptography:** Prime factorization and the Extended Euclidean Algorithm form the core of modular inverses and RSA.

---

## I. Common Mistakes
1. **Treating $1$ or $2$ Incorrectly:** $1$ is **not** prime; $2$ **is** prime (the only even prime).
2. **Assuming $\gcd(a, b) \cdot \operatorname{lcm}(a, b, c) = abc$ for 3 numbers:** Theorem 3 holds for **two** numbers, **not** three! Counterexample: $a=b=c=2 \implies \gcd=2, \operatorname{lcm}=2$, and $2 \cdot 2 = 4 \neq 8$.

---

## J. Exercises

1. List all prime numbers less than $50$.
2. Find the prime factorizations of $504$ and $594$.
3. Use the Euclidean Algorithm to compute $\gcd(899, 493)$ and $\operatorname{lcm}(899, 493)$.
4. Reduce $\frac{899}{493}$ to lowest terms.
5. Prove that for any integer $n$, $\gcd(n, n + 1) = 1$ (consecutive integers are always coprime).
6. Find two positive integers $a, b$ such that $\gcd(a, b) = 12$ and $\operatorname{lcm}(a, b) = 180$. Find all such pairs $\{a, b\}$.
7. Two periodic signals pulse every $14\text{ ms}$ and $21\text{ ms}$, starting together at $t = 0$. When do they next pulse simultaneously?

---

## K. Solutions

1. $2, 3, 5, 7, 11, 13, 17, 19, 23, 29, 31, 37, 41, 43, 47$.
2. $504 = 2^3 \cdot 3^2 \cdot 7$; $594 = 2 \cdot 3^3 \cdot 11$.
3. $899 = 493 \cdot 1 + 406$; $493 = 406 \cdot 1 + 87$; $406 = 87 \cdot 4 + 58$; $87 = 58 \cdot 1 + 29$; $58 = 29 \cdot 2 + 0$. Thus $\gcd(899, 493) = 29$. $\operatorname{lcm}(899, 493) = \frac{899 \cdot 493}{29} = 31 \cdot 493 = 15283$.
4. $\frac{899 \div 29}{493 \div 29} = \frac{31}{17}$.
5. **Proof:** Suppose $d > 0$ divides both $n$ and $n + 1$. By Linearity of Divisibility, $d \mid ((n + 1) - n) = 1$. Since the only positive divisor of $1$ is $1$, $d = 1$. Thus $\gcd(n, n+1) = 1$. $\blacksquare$
6. Let $a = 12x, b = 12y$ with $\gcd(x, y) = 1$. By Theorem 3, $12 \cdot 180 = (12x)(12y) \implies xy = 15$. Coprime factor pairs of $15$ are $(1, 15)$ and $(3, 5)$. Thus $\{a, b\} = \{12, 180\}$ or $\{36, 60\}$.
7. $\operatorname{lcm}(14, 21) = 42\text{ ms}$.

---

## L. Mastery Assessment
- [ ] Prove that there are infinitely many primes.
- [ ] Explain why $\gcd(a, b) = \gcd(b, r)$ when $a = bq + r$.
- [ ] Score at least 6/7 on the exercises above.
