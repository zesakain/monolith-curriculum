# Chapter A.03: Fractions, Decimals, Ratios, Proportions & Percentages

**Primary References:** Serge Lang, *Basic Mathematics*, Ch. 1 (*Rational Numbers*); Harold R. Jacobs, *Elementary Algebra*, Ch. 4 (*The Rational Numbers*).  
**Prerequisites:** [Chapter A.01](01-mathematical-language-and-numbers.md), [Chapter A.02](02-arithmetic-operations-and-properties.md).

---

## A. Motivation

Why do we multiply fractions straight across ($\frac{a}{b} \cdot \frac{c}{d} = \frac{ac}{bd}$), yet we need a **common denominator** to add them ($\frac{a}{b} + \frac{c}{d} \neq \frac{a+c}{b+d}$)? And why do we "flip and multiply" when dividing fractions?

Without deriving these rules from the structural axioms of [Chapter A.02](02-arithmetic-operations-and-properties.md), fraction arithmetic becomes a fragile set of memorized tricks—leading to the classic error $\frac{1}{2} + \frac{1}{3} = \frac{2}{5}$. Once we derive fraction arithmetic from the definition $\frac{a}{b} = a \cdot b^{-1}$, every rule becomes transparent and connects naturally to **decimals**, **ratios**, **proportions**, and **percentages**.

---

## B. Prerequisites

- Definition of $\mathbb{Q}$ and fraction equality $\frac{a}{b} = \frac{c}{d} \iff ad = bc$ ([Chapter A.01](01-mathematical-language-and-numbers.md)).
- Structural axioms of addition and multiplication, multiplicative inverse $b^{-1}$, and distributivity ([Chapter A.02](02-arithmetic-operations-and-properties.md)).

---

## C. Conceptual Introduction

A fraction $\frac{a}{b}$ (with $b \neq 0$) has two complementary meanings:
1. **Part-Whole / Unit Partition:** Divide $1$ whole unit into $b$ equal parts, each of size $\frac{1}{b}$, and take $a$ of those parts.
2. **Exact Quotient:** $\frac{a}{b} = a \cdot b^{-1}$, the unique number $x$ such that $b \cdot x = a$.

You can only add quantities directly when they are measured in the **same unit** (same denominator): $2\text{ fifths} + 1\text{ fifth} = 3\text{ fifths}$. Adding $2\text{ thirds} + 1\text{ fourth}$ requires subdividing both into a common unit (twelfths).

---

## D. Formal Mathematical Definitions

1. **Rational Number Representation:** For $a, b \in \mathbb{Z}$ with $b \neq 0$,

    $$\frac{a}{b} \stackrel{\text{def}}{=} a \cdot b^{-1}$$

    where $a$ is the **numerator** and $b$ is the **denominator**.
2. **Lowest Terms (Reduced Form):** A fraction $\frac{a}{b}$ is in **lowest terms** if $b > 0$ and $a, b$ share no common positive factor other than $1$.
3. **Decimal Expansion:** A base-10 positional representation using powers of $\frac{1}{10}$:

    $$d_0 . d_1 d_2 d_3 \dots = d_0 + \frac{d_1}{10} + \frac{d_2}{100} + \frac{d_3}{1000} + \dots \quad (d_i \in \{0, 1, \dots, 9\}, \; i \ge 1)$$

4. **Ratio and Proportion:**
   - The **ratio** of quantity $a$ to nonzero quantity $b$ is $\frac{a}{b}$ (often written $a : b$).
   - A **proportion** is an equality of two ratios: $\frac{a}{b} = \frac{c}{d}$ ($b \neq 0, d \neq 0$).
5. **Percentage:** "Per hundred":

    $$p\% \stackrel{\text{def}}{=} \frac{p}{100}$$

---

## E. Mathematical Development and Derivations

### 1. Deriving Fraction Multiplication
Let $b \neq 0$ and $d \neq 0$. First, what is $(b \cdot d)^{-1}$? Since $(b \cdot d) \cdot (b^{-1} \cdot d^{-1}) = (b \cdot b^{-1}) \cdot (d \cdot d^{-1}) = 1 \cdot 1 = 1$, uniqueness of the multiplicative inverse gives:

$$(bd)^{-1} = b^{-1} d^{-1}$$

Now compute $\frac{a}{b} \cdot \frac{c}{d}$ using commutativity and associativity:

$$\frac{a}{b} \cdot \frac{c}{d} = (a \cdot b^{-1}) \cdot (c \cdot d^{-1}) = (a \cdot c) \cdot (b^{-1} \cdot d^{-1}) = (ac) \cdot (bd)^{-1} = \frac{ac}{bd}$$

### 2. Deriving Fraction Addition
Why can we add fractions with the same denominator? By distributivity:

$$\frac{a}{d} + \frac{c}{d} = a \cdot d^{-1} + c \cdot d^{-1} = (a + c) \cdot d^{-1} = \frac{a + c}{d}$$

For unlike denominators ($b \neq 0, d \neq 0$), scale each fraction by $1 = \frac{d}{d}$ and $1 = \frac{b}{b}$:

$$\frac{a}{b} + \frac{c}{d} = \frac{ad}{bd} + \frac{bc}{bd} = \frac{ad + bc}{bd}$$

### 3. Deriving Fraction Division ("Invert and Multiply")
Let $b \neq 0, c \neq 0, d \neq 0$. We want the multiplicative inverse of $\frac{c}{d}$. Notice:

$$\frac{c}{d} \cdot \frac{d}{c} = \frac{cd}{dc} = 1$$

So $\left(\frac{c}{d}\right)^{-1} = \frac{d}{c}$. Therefore, by definition of division:

$$\frac{a}{b} \div \frac{c}{d} = \frac{a}{b} \cdot \left(\frac{c}{d}\right)^{-1} = \frac{a}{b} \cdot \frac{d}{c} = \frac{ad}{bc}$$

---

## F. Theorems and Proofs

### Theorem 1 (Cross-Multiplication Criterion for Proportions)
For $a, b, c, d \in \mathbb{R}$ with $b \neq 0$ and $d \neq 0$:

$$\frac{a}{b} = \frac{c}{d} \iff ad = bc$$

**Proof:**
- ($\Rightarrow$) Suppose $\frac{a}{b} = \frac{c}{d}$. Multiply both sides by $bd$:

    $$\left(a \cdot b^{-1}\right) bd = \left(c \cdot d^{-1}\right) bd \implies a(b^{-1}b)d = c(d^{-1}d)b \implies ad = bc$$

- ($\Leftarrow$) Suppose $ad = bc$. Multiply both sides by $(bd)^{-1} = b^{-1}d^{-1}$ (which exists since $b \neq 0, d \neq 0$):

    $$ad(b^{-1}d^{-1}) = bc(b^{-1}d^{-1}) \implies a b^{-1} (d d^{-1}) = c d^{-1} (b b^{-1}) \implies \frac{a}{b} = \frac{c}{d}. \quad \blacksquare$$

### Theorem 2 (Terminating vs. Repeating Decimals — Structural Characterization)
Every rational number $\frac{p}{q}$ in lowest terms ($q > 0$) has a decimal expansion that either **terminates** or **eventually repeats**. Specifically, it terminates if and only if $q$ has no prime factors other than $2$ and $5$.

*(Proof sketch: During long division of $p$ by $q$, there are only $q$ possible remainders $\{0, 1, \dots, q-1\}$. Either a remainder reaches $0$ (terminating), or by the Pigeonhole Principle some nonzero remainder must repeat within at most $q$ steps, causing the digit sequence to cycle indefinitely.)*

---

## G. Worked Examples

### Example 1 (Elementary): Exact Fraction Arithmetic
Compute $\frac{5}{6} - \frac{3}{8}$ and $\frac{4}{9} \div \frac{8}{15}$, expressing each result in lowest terms.

**Solution:**
- Common denominator for $6$ and $8$ is $24$:

    $$\frac{5}{6} - \frac{3}{8} = \frac{5 \cdot 4}{24} - \frac{3 \cdot 3}{24} = \frac{20 - 9}{24} = \frac{11}{24}$$

- Division:

    $$\frac{4}{9} \div \frac{8}{15} = \frac{4}{9} \cdot \frac{15}{8} = \frac{4 \cdot 15}{9 \cdot 8} = \frac{60}{72} = \frac{5}{6}$$

### Example 2 (Intermediate): Converting Repeating Decimals to Fractions
Express $x = 0.\overline{27} = 0.272727\dots$ as a fraction in lowest terms.

**Solution:**
Since the repeating block has length $2$, multiply by $10^2 = 100$:

$$100x = 27.272727\dots$$

Subtract $x = 0.272727\dots$:

$$99x = 27 \implies x = \frac{27}{99} = \frac{3}{11}$$

### Example 3 (Conceptual): Why Percentages Are Not Symmetric
A stock drops by $20\%$ on Monday and rises by $20\%$ on Tuesday. Does it return to its original value?

**Solution:**
**No.** Let the original value be $V > 0$.
- After a $20\%$ drop: $V \cdot (1 - 0.20) = 0.80V$.
- After a $20\%$ rise on the new value: $(0.80V) \cdot (1 + 0.20) = 0.80 \cdot 1.20 V = 0.96V$.
The net change is $-4\%$, because the $20\%$ increase was applied to a *smaller* base ($0.80V$ instead of $V$).

### Example 4 (Challenging): Compound Fraction Simplification
Simplify $\dfrac{\frac{1}{2} + \frac{1}{3}}{\frac{1}{4} - \frac{1}{6}}$.

**Solution:**
Multiply numerator and denominator by the least common multiple of $2, 3, 4, 6$, which is $12$:

$$\frac{12 \left(\frac{1}{2} + \frac{1}{3}\right)}{12 \left(\frac{1}{4} - \frac{1}{6}\right)} = \frac{6 + 4}{3 - 2} = \frac{10}{1} = 10$$

### Example 5 (Application): Aspect Ratios and Scaling
An image has resolution $1920 \times 1080$. Express its aspect ratio in lowest terms, and find the height if scaled proportionally to width $1280$.

**Solution:**
- Aspect ratio: $\frac{1920}{1080} = \frac{192}{108} = \frac{16}{9}$ ($16:9$).
- Proportion for height $h$: $\frac{1280}{h} = \frac{16}{9} \implies 16h = 1280 \cdot 9 \implies h = 80 \cdot 9 = 720$.

---

## H. Applications and Connections
- **Exact Arithmetic vs. Floating-Point:** Rationals $\frac{p}{q}$ represent exact values like $\frac{1}{3} = 0.\overline{3}$, whereas binary floating-point (IEEE-754) cannot even represent $\frac{1}{10} = 0.1$ exactly because $10 = 2 \cdot 5$ has prime factor $5 \neq 2$.
- **Proportions & Scaling:** Foundation for similar triangles (Division C), linear transformations (Division G), and screen-space aspect ratios.

---

## I. Common Mistakes
1. **Adding Numerators and Denominators:** Writing $\frac{a}{b} + \frac{c}{d} = \frac{a+c}{b+d}$. Counterexample: $\frac{1}{2} + \frac{1}{2} = 1$, whereas $\frac{1+1}{2+2} = \frac{2}{4} = \frac{1}{2}$.
2. **Adding Percentages Without Checking the Base:** Assuming $+25\%$ followed by $-25\%$ nets to $0\%$.
3. **Confusing $0.\overline{9}$ with "Less Than 1":** Letting $x = 0.999\dots$ gives $10x - x = 9 \implies 9x = 9 \implies x = 1$.

---

## J. Exercises

### 1. Basic Comprehension
1. Explain why $\frac{a}{b}$ and $\frac{ak}{bk}$ ($k \neq 0$) represent the same rational number.
2. Why does $\frac{1}{8} = 0.125$ terminate, whereas $\frac{1}{6} = 0.1\overline{6}$ repeats?

### 2. Computational Practice
3. Compute in lowest terms: (a) $\frac{7}{12} + \frac{5}{18}$, (b) $\frac{14}{15} \cdot \frac{25}{28}$, (c) $\frac{9}{10} \div \frac{12}{25}$.
4. Convert $0.1\overline{45} = 0.1454545\dots$ to a fraction in lowest terms.
5. What percent of $80$ is $14$?

### 3. Conceptual Reasoning
6. If $0 < a < b$, which is larger: $\frac{a}{b}$ or $\frac{a+1}{b+1}$? Test with numbers, then prove your answer.

### 4. Proof Exercises
7. Prove that if $\frac{a}{b} = \frac{c}{d}$ ($b, d \neq 0, b + d \neq 0$), then $\frac{a}{b} = \frac{a+c}{b+d}$.

### 5. Challenging Problem
8. A price increases by $p\%$ and then decreases by $q\%$, returning to the original price. Express $q$ in terms of $p$.

### 6. Application Problem
9. A 3D scene renders a texture of $2048 \times 1024$ pixels. If memory bandwidth scales proportionally with total pixel count and a $1024 \times 512$ texture takes $1.5\text{ ms}$ to process, how long does the $2048 \times 1024$ texture take?

---

## K. Solutions

1. $\frac{ak}{bk} = (ak)(bk)^{-1} = ak \cdot b^{-1}k^{-1} = a b^{-1} (k k^{-1}) = ab^{-1} = \frac{a}{b}$.
2. $8 = 2^3$ has only prime factor $2$, so $\frac{1}{8} = \frac{125}{1000} = 0.125$ terminates. $6 = 2 \cdot 3$ has prime factor $3 \notin \{2, 5\}$, so $\frac{1}{6}$ cannot equal $\frac{m}{10^k}$ for any integers $m, k$.
3. (a) $\frac{21 + 10}{36} = \frac{31}{36}$; (b) $\frac{14 \cdot 25}{15 \cdot 28} = \frac{1 \cdot 5}{3 \cdot 2} = \frac{5}{6}$; (c) $\frac{9}{10} \cdot \frac{25}{12} = \frac{3 \cdot 5}{2 \cdot 4} = \frac{15}{8}$.
4. Let $x = 0.14545\dots$. Then $10x = 1.4545\dots$ and $1000x = 145.4545\dots$. Subtracting: $990x = 144 \implies x = \frac{144}{990} = \frac{8}{55}$.
5. $\frac{14}{80} = \frac{7}{40} = 0.175 = 17.5\%$.
6. **$\frac{a+1}{b+1}$ is larger.** Proof: $\frac{a+1}{b+1} - \frac{a}{b} = \frac{b(a+1) - a(b+1)}{b(b+1)} = \frac{ab + b - ab - a}{b(b+1)} = \frac{b - a}{b(b+1)} > 0$ since $b - a > 0$ and $b(b+1) > 0$. $\blacksquare$
7. **Proof:** Let $r = \frac{a}{b} = \frac{c}{d}$, so $a = rb$ and $c = rd$. Then $a + c = rb + rd = r(b + d)$. Since $b + d \neq 0$, dividing by $b + d$ gives $\frac{a+c}{b+d} = r = \frac{a}{b}$. $\blacksquare$
8. $(1 + \frac{p}{100})(1 - \frac{q}{100}) = 1 \implies 1 - \frac{q}{100} = \frac{100}{100 + p} \implies \frac{q}{100} = \frac{p}{100 + p} \implies q = \frac{100p}{100 + p}$.
9. Pixel counts: $2048 \times 1024 = 4 \cdot (1024 \times 512)$. By proportionality, time $= 4 \times 1.5\text{ ms} = 6.0\text{ ms}$.

---

## L. Mastery Assessment
- [ ] Derive fraction addition, multiplication, and division from $\frac{a}{b} = a b^{-1}$.
- [ ] Convert repeating decimals to lowest-terms fractions and explain why $q = 2^a 5^b$ characterizes terminating decimals.
- [ ] Score at least 7/9 on the exercises (including Problem 6 and Problem 7).
