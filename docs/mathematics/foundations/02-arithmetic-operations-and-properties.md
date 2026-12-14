# Chapter A.02: Arithmetic Operations, Structural Properties & Divisibility

**Primary References:** Serge Lang, *Basic Mathematics*, Ch. 1 & Ch. 3; Harold R. Jacobs, *Elementary Algebra*, Ch. 1 & Ch. 3.  
**Prerequisites:** [Chapter A.01: Mathematical Language, Number Systems & the Number Line](01-mathematical-language-and-numbers.md).

---

## A. Motivation

Why does $(-3) \times (-4) = +12$? Why is $5 \div 0$ undefined? Why are we allowed to rearrange $2 + 7 + 8$ into $(2 + 8) + 7$, yet we **cannot** rearrange $10 - 6 - 2$ into $10 - (6 - 2)$?

Most students are told to memorize rules ("two negatives make a positive", "never divide by zero", "PEMDAS"). That is not mathematics. In mathematics, arithmetic works because addition and multiplication obey a small set of **fundamental structural properties**. Once those properties are stated clearly, *every* sign rule, *every* algebraic rearrangement, and the impossibility of dividing by zero follow by pure logical deduction.

---

## B. Prerequisites

From [Chapter A.01](01-mathematical-language-and-numbers.md), you must already know:
- The number sets $\mathbb{N}, \mathbb{W}, \mathbb{Z}, \mathbb{Q}, \mathbb{R}$ and membership notation ($\in, \notin$).
- The number line and order relations ($<, >, \le, \ge$).

---

## C. Conceptual Introduction

There are really only **two** primary arithmetic operations on numbers: **addition ($+$)** and **multiplication ($\cdot$ or $\times$)**.

- **Subtraction ($-$)** is not an independent operation; it is *adding the opposite* (the additive inverse). Moving 3 steps left is the same as adding $-3$.
- **Division ($\div$)** is not an independent operation; it is *multiplying by the reciprocal* (the multiplicative inverse). Splitting into 4 equal parts is the same as multiplying by $\frac{1}{4}$.

Viewing subtraction and division this way immediately explains why they behave differently from addition and multiplication: addition and multiplication are **commutative** and **associative**, whereas subtraction and division are not.

---

## D. Formal Mathematical Definitions

### 1. The Structural Axioms of Addition and Multiplication (in $\mathbb{R}$ and $\mathbb{Q}$)
For all numbers $a, b, c \in \mathbb{R}$:

1. **Closure:** $a + b \in \mathbb{R}$ and $a \cdot b \in \mathbb{R}$.
2. **Commutativity:**

   $$a + b = b + a \qquad \text{and} \qquad a \cdot b = b \cdot a$$

3. **Associativity:**

   $$(a + b) + c = a + (b + c) \qquad \text{and} \qquad (a \cdot b) \cdot c = a \cdot (b \cdot c)$$

4. **Identities:**
   - **Additive identity ($0$):** $a + 0 = 0 + a = a$.
   - **Multiplicative identity ($1$):** $a \cdot 1 = 1 \cdot a = a$, with $1 \neq 0$.
5. **Inverses:**
   - **Additive inverse ($-a$):** For every $a \in \mathbb{R}$, there exists a unique number $-a$ such that:

     $$a + (-a) = 0$$

   - **Multiplicative inverse ($a^{-1}$ or $\frac{1}{a}$):** For every $a \in \mathbb{R}$ with $a \neq 0$, there exists a unique number $a^{-1}$ such that:

     $$a \cdot a^{-1} = 1$$

6. **Distributivity (connecting $+$ and $\cdot$):**

   $$a \cdot (b + c) = a \cdot b + a \cdot c \qquad \text{and} \qquad (b + c) \cdot a = b \cdot a + c \cdot a$$

### 2. Subtraction and Division
- **Subtraction:** $a - b \stackrel{\text{def}}{=} a + (-b)$.
- **Division:** For $b \neq 0$, $a \div b = \frac{a}{b} \stackrel{\text{def}}{=} a \cdot b^{-1}$.

### 3. Factors, Multiples, and Divisibility (in $\mathbb{Z}$)
Let $d, n \in \mathbb{Z}$ with $d \neq 0$.
- We say **$d$ divides $n$** (written $d \mid n$) if there exists an integer $k \in \mathbb{Z}$ such that:

  $$n = d \cdot k$$

- In this case, $d$ is called a **factor** (or **divisor**) of $n$, and $n$ is called a **multiple** of $d$.
- If no such integer $k$ exists, we write $d \nmid n$.
- An integer $n \in \mathbb{Z}$ is **even** if $2 \mid n$ (so $n = 2k$ for some $k \in \mathbb{Z}$), and **odd** if $n = 2k + 1$ for some $k \in \mathbb{Z}$.

---

## E. Mathematical Development

### 1. Uniqueness of the Additive Inverse
Why do we say *the* additive inverse $-a$? Suppose a number $a$ had two additive inverses, $x$ and $y$, so $a + x = 0$ and $a + y = 0$. Then:

$$x = x + 0 = x + (a + y) = (x + a) + y = (a + x) + y = 0 + y = y$$

Every step used only the identity, associativity, and commutativity axioms. Thus $x = y$: the additive inverse of $a$ is **unique**.

### 2. Why Division by Zero Is Undefined
Suppose we tried to define $1 \div 0 = q$ for some real number $q$. By the definition of division (inverse of multiplication), $q$ would have to satisfy:

$$0 \cdot q = 1$$

However, as we prove in **Theorem 1** below, $0 \cdot q = 0$ for *every* real number $q$. That would force $0 = 1$, contradicting the axiom $1 \neq 0$. Therefore, $a \div 0$ cannot exist in any number system satisfying the arithmetic axioms.

What about $0 \div 0$? Any number $q$ satisfies $0 \cdot q = 0$, so $0 \div 0$ would not have a unique valueâ€”it is **indeterminate**, hence also undefined as an arithmetic operation.

---

## F. Theorems and Proofs

### Theorem 1 (Multiplication by Zero): For every $a \in \mathbb{R}$, $a \cdot 0 = 0$.
- **Proof:**
  Since $0$ is the additive identity, $0 + 0 = 0$. Multiply both sides by $a$:

  $$a \cdot (0 + 0) = a \cdot 0$$

  By the distributive law on the left:

  $$a \cdot 0 + a \cdot 0 = a \cdot 0$$

  Add the additive inverse $-(a \cdot 0)$ to both sides:

  $$(a \cdot 0 + a \cdot 0) + (-(a \cdot 0)) = a \cdot 0 + (-(a \cdot 0))$$

  By associativity on the left and the inverse axiom on both sides:

  $$a \cdot 0 + 0 = 0 \implies a \cdot 0 = 0. \quad \blacksquare$$

### Theorem 2 (Sign Rules): For all $a, b \in \mathbb{R}$:
1. $(-1) \cdot a = -a$
2. $(-a) \cdot b = -(a \cdot b)$
3. $(-a) \cdot (-b) = a \cdot b$

- **Proof of (1):**
  We show that $(-1) \cdot a$ acts as the additive inverse of $a$:

  $$a + (-1) \cdot a = 1 \cdot a + (-1) \cdot a = (1 + (-1)) \cdot a = 0 \cdot a = 0$$

  (using $1 \cdot a = a$, distributivity, additive inverse, and Theorem 1). Since the additive inverse of $a$ is unique, $(-1) \cdot a = -a$. $\blacksquare$

- **Proof of (2):**
  Using (1) and associativity:

  $$(-a) \cdot b = ((-1) \cdot a) \cdot b = (-1) \cdot (a \cdot b) = -(a \cdot b). \quad \blacksquare$$

- **Proof of (3):**
  First note that $-(-x) = x$ because $x + (-x) = 0$ shows $x$ is the unique additive inverse of $-x$. Now apply (2) twice:

  $$(-a) \cdot (-b) = -(a \cdot (-b)) = -(-(a \cdot b)) = a \cdot b. \quad \blacksquare$$

### Theorem 3 (Linearity of Divisibility)
Let $d, a, b \in \mathbb{Z}$ with $d \neq 0$. If $d \mid a$ and $d \mid b$, then $d \mid (a + b)$ and $d \mid (a - b)$.
- **Proof:**
  Since $d \mid a$ and $d \mid b$, there exist integers $k, m \in \mathbb{Z}$ such that $a = d \cdot k$ and $b = d \cdot m$. Then:

  $$a + b = d \cdot k + d \cdot m = d \cdot (k + m)$$

  Since $k, m \in \mathbb{Z}$, closure of $\mathbb{Z}$ under addition guarantees $k + m \in \mathbb{Z}$. Thus $d \mid (a + b)$.
  Similarly, $a - b = d \cdot (k - m)$, and $k - m \in \mathbb{Z}$, so $d \mid (a - b)$. $\blacksquare$

---

## G. Worked Examples

### Example 1 (Elementary): Mental Arithmetic via Associativity & Distributivity
Compute $25 \times 38 \times 4$ and $17 \times 99$ without a calculator, naming each property used.

**Solution:**
- $25 \times 38 \times 4 = 25 \times (38 \times 4) = 25 \times (4 \times 38)$ *(commutativity)* $= (25 \times 4) \times 38$ *(associativity)* $= 100 \times 38 = 3800$.
- $17 \times 99 = 17 \times (100 - 1) = 17 \times 100 - 17 \times 1$ *(distributivity)* $= 1700 - 17 = 1683$.

### Example 2 (Intermediate): Testing Closure of Number Sets
Which of the sets $\mathbb{N}, \mathbb{Z}, \mathbb{Q}$ are closed under: (a) subtraction, (b) division by nonzero elements?

**Solution:**
- **(a) Subtraction:** $\mathbb{N}$ is **not** closed ($3 - 5 = -2 \notin \mathbb{N}$). $\mathbb{Z}$ and $\mathbb{Q}$ **are** closed.
- **(b) Nonzero division:** $\mathbb{N}$ and $\mathbb{Z}$ are **not** closed ($3 \div 2 = \frac{3}{2} \notin \mathbb{Z}$). $\mathbb{Q}$ **is** closed (if $\frac{p}{q}, \frac{r}{s} \in \mathbb{Q}$ with $r \neq 0$, then $\frac{p}{q} \div \frac{r}{s} = \frac{ps}{qr} \in \mathbb{Q}$ since $qr \neq 0$).

### Example 3 (Conceptual): Non-Associativity of Subtraction
Show by counterexample that subtraction is neither commutative nor associative.

**Solution:**
- Not commutative: $5 - 2 = 3$, whereas $2 - 5 = -3 \neq 3$.
- Not associative: $(10 - 6) - 2 = 4 - 2 = 2$, whereas $10 - (6 - 2) = 10 - 4 = 6 \neq 2$.

### Example 4 (Challenging): Divisibility Deduction
Without dividing $700035$ by $7$ directly, determine whether $7 \mid 700035$.

**Solution:**
Write $700035 = 700000 + 35 = 7 \cdot 100000 + 7 \cdot 5$. Since $7 \mid 700000$ and $7 \mid 35$, by **Theorem 3**, $7 \mid (700000 + 35)$, so $7 \mid 700035$.

### Example 5 (Application): Parity of Products
If $n$ is an odd integer, is $n^2 + 3n$ even or odd?

**Solution:**
Write $n = 2k + 1$ for some $k \in \mathbb{Z}$. Then:

$$n^2 + 3n = (2k + 1)^2 + 3(2k + 1) = (4k^2 + 4k + 1) + (6k + 3) = 4k^2 + 10k + 4 = 2(2k^2 + 5k + 2)$$

Since $2k^2 + 5k + 2 \in \mathbb{Z}$, $n^2 + 3n$ is **always even** for any odd integer $n$.

---

## H. Applications

- **Algebraic Simplification & Factoring:** Every factoring identity ($ab + ac = a(b + c)$) is simply the distributive law read from right to left.
- **Computer Arithmetic & Hashing:** Divisibility and remainders form the foundation of modular arithmetic, cyclic buffers, and hash tables.

---

## I. Common Mistakes

1. **Over-distributing Multiplication over Multiplication:** Writing $2(3 \cdot 4) = (2 \cdot 3)(2 \cdot 4) = 48$ instead of $24$. Multiplication distributes over **addition**, not over multiplication!
2. **Dropping Parentheses with Negation:** Writing $-(a + b) = -a + b$. By Theorem 2(1) and distributivity, $-(a + b) = (-1)(a + b) = -a - b$.
3. **Canceling Across Addition:** Writing $\frac{a + b}{a} = b$ or $1 + b$. Division distributes over addition: $\frac{a + b}{a} = \frac{a}{a} + \frac{b}{a} = 1 + \frac{b}{a}$ (for $a \neq 0$).
4. **Saying "$0 \mid 5$":** By definition, $d \mid n$ requires $d \neq 0$ (or $5 = 0 \cdot k$, which is impossible). Note that $5 \mid 0$ **is** true because $0 = 5 \cdot 0$.

---

## J. Exercises

### 1. Basic Comprehension
1. Identify the property illustrated by each equation:
   (a) $4 \cdot (x + 3) = 4x + 12$, (b) $(a + 5) + 2 = a + (5 + 2)$, (c) $9 \cdot \frac{1}{9} = 1$.
2. State whether each is true or false: (a) $6 \mid 42$, (b) $42 \mid 6$, (c) $7 \mid 0$, (d) $0 \mid 7$.

### 2. Computational Practice
3. Use structural properties to compute mentally: (a) $125 \times 19 \times 8$, (b) $43 \times 102$.
4. List all positive factors of $36$.

### 3. Conceptual Reasoning
5. Give a counterexample showing that division is not associative on nonzero real numbers.
6. Explain in your own words why $a \div 0$ is undefined, using the definition of multiplicative inverse.

### 4. Proof Exercises
7. Prove that the multiplicative identity $1$ is unique. *(Hint: Suppose $1$ and $1'$ both satisfy $a \cdot 1 = a$ and $a \cdot 1' = a$ for all $a$; compute $1 \cdot 1'$.)*
8. Prove that if $d \mid a$ and $a \mid b$ (with $d \neq 0, a \neq 0$), then $d \mid b$ (transitivity of divisibility).

### 5. Challenging Problems
9. Prove that the sum of any two odd integers is even, and the product of any two odd integers is odd.
10. Suppose $d \mid (2a + 3b)$ and $d \mid (a + 2b)$ for integers $d \neq 0, a, b$. Prove that $d \mid a$ and $d \mid b$. *(Hint: Use Theorem 3 to eliminate $b$, then eliminate $a$.)*

### 6. Application Problem
11. A tiling pattern uses rectangular blocks of width $12\text{ cm}$. Can a wall of width $186\text{ cm}$ be tiled using whole blocks without cutting? Justify using divisibility.

---

## K. Solutions

1. (a) Distributivity; (b) Associativity of addition; (c) Multiplicative inverse.
2. (a) True ($42 = 6 \cdot 7$); (b) False (no integer $k$ gives $6 = 42k$); (c) True ($0 = 7 \cdot 0$); (d) False ($d \neq 0$ required, and $0 \cdot k = 0 \neq 7$).
3. (a) $(125 \times 8) \times 19 = 1000 \times 19 = 19000$; (b) $43 \times (100 + 2) = 4300 + 86 = 4386$.
4. $1, 2, 3, 4, 6, 9, 12, 18, 36$.
5. $(16 \div 4) \div 2 = 4 \div 2 = 2$, whereas $16 \div (4 \div 2) = 16 \div 2 = 8 \neq 2$.
6. Division by $0$ would require a number $0^{-1}$ such that $0 \cdot 0^{-1} = 1$. By Theorem 1, $0 \cdot x = 0$ for every $x$, which would force $0 = 1$, a contradiction.
7. **Proof:** Since $1$ is a multiplicative identity, $1' \cdot 1 = 1'$. Since $1'$ is also a multiplicative identity, $1' \cdot 1 = 1$. Therefore $1 = 1' \cdot 1 = 1'$. $\blacksquare$
8. **Proof:** Since $d \mid a$, there exists $k \in \mathbb{Z}$ with $a = d \cdot k$. Since $a \mid b$, there exists $m \in \mathbb{Z}$ with $b = a \cdot m$. Substituting gives $b = (d \cdot k) \cdot m = d \cdot (k \cdot m)$ by associativity. Since $k \cdot m \in \mathbb{Z}$, we have $d \mid b$. $\blacksquare$
9. **Proof:** Let $m = 2j + 1$ and $n = 2k + 1$ ($j, k \in \mathbb{Z}$).
   - Sum: $m + n = (2j + 1) + (2k + 1) = 2(j + k + 1)$, which is even.
   - Product: $mn = (2j + 1)(2k + 1) = 4jk + 2j + 2k + 1 = 2(2jk + j + k) + 1$, which is odd. $\blacksquare$
10. **Proof:** By Theorem 3, since $d \mid (a + 2b)$, $d \mid 2(a + 2b) = 2a + 4b$. Now $d$ divides $(2a + 4b) - (2a + 3b) = b$. Since $d \mid b$, $d \mid 2b$, and therefore $d \mid (a + 2b) - 2b = a$. $\blacksquare$
11. $186 = 180 + 6 = 12 \cdot 15 + 6$. Since $12 \nmid 6$, $12 \nmid 186$ (otherwise by Theorem 3, $12 \mid (186 - 180) = 6$, false). So it **cannot** be tiled without cutting.

---

## L. Mastery Assessment

You are ready for **Chapter A.03** when you can, without notes:
- [ ] List all 6 structural axioms of addition and multiplication.
- [ ] Prove that $a \cdot 0 = 0$ and $(-a)(-b) = ab$ from the axioms.
- [ ] Explain why division by zero is impossible.
- [ ] Prove divisibility properties using $n = d \cdot k$ and score at least 9/11 on the exercises.
