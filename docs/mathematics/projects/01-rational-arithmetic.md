# Project 01: Exact Rational Arithmetic

**Division:** A (Elementary Mathematics)  
**Prerequisites:** [A.03 Fractions](../foundations/03-fractions-decimals-ratios-percentages.md), [A.04 Primes & GCD](../foundations/04-primes-gcd-lcm.md).

---

## 1. Mathematical Foundation

Unlike floating-point numbers (`0.1 + 0.2 != 0.3` in IEEE-754), a **rational number** $\frac{p}{q}$ ($p \in \mathbb{Z}, q \in \mathbb{N}$) represents fractions **without any rounding error**. To keep representations unique (canonical), every rational $\frac{p}{q}$ must be maintained in **lowest terms** with $q > 0$:

$$d = \gcd(\lvert p \rvert, q), \qquad p \leftarrow \frac{p}{d}, \qquad q \leftarrow \frac{q}{d}$$

## 2. Specification

Implement a `Rational(p, q)` type (in Python, C, or C++) supporting:
1. Canonicalization via the **Euclidean Algorithm** (and raising an error if $q = 0$).
2. Exact `+`, `-`, `*`, `/`, and `==` using the derived formulas from Chapter A.03.
3. Exact comparison (`<`, `<=`, `>`, `>=`) via cross-multiplication $ad < bc$ (since $b, d > 0$).

## 3. Verification Experiments

1. Verify that `Rational(1, 10) + Rational(2, 10) == Rational(3, 10)` (exact, unlike IEEE-754 `0.1 + 0.2`).
2. Test associativity and distributivity across 1,000 random rationals.
3. Implement the midpoint density test from Chapter A.01 Theorem 1: start with $a = \frac{1}{3}, b = \frac{1}{2}$ and generate $10$ consecutive midpoints, verifying strict order $a < m_k < b$ at every step.
