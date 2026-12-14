# Mathematics Glossary & Notation Reference

This glossary grows incrementally as new divisions and chapters are authored. Every symbol and term listed here has been **formally defined** in the corresponding lesson.

---

## Division A: Elementary Mathematics

### Number Sets & Membership
| Symbol | Name | Meaning | Introduced In |
|---|---|---|---|
| $\in$ | Element of | $x \in S$ means $x$ is a member of set $S$. | [A.01](foundations/01-mathematical-language-and-numbers.md) |
| $\notin$ | Not an element of | $x \notin S$ means $x$ is not a member of set $S$. | [A.01](foundations/01-mathematical-language-and-numbers.md) |
| $\subseteq$ | Subset | $A \subseteq B$ means every element of $A$ is also in $B$. | [A.01](foundations/01-mathematical-language-and-numbers.md) |
| $\mathbb{N}$ | Natural numbers | $\{1, 2, 3, 4, \dots\}$ (counting numbers). | [A.01](foundations/01-mathematical-language-and-numbers.md) |
| $\mathbb{W}$ | Whole numbers | $\{0, 1, 2, 3, \dots\} = \mathbb{N} \cup \{0\}$. | [A.01](foundations/01-mathematical-language-and-numbers.md) |
| $\mathbb{Z}$ | Integers | $\{\dots, -2, -1, 0, 1, 2, \dots\}$. | [A.01](foundations/01-mathematical-language-and-numbers.md) |
| $\mathbb{Q}$ | Rational numbers | $\left\{\frac{p}{q} \;\middle\vert\; p, q \in \mathbb{Z},\; q \neq 0\right\}$. | [A.01](foundations/01-mathematical-language-and-numbers.md) |
| $\mathbb{R}$ | Real numbers | All numbers representable as points on the continuous number line (rationals and irrationals). | [A.01](foundations/01-mathematical-language-and-numbers.md) |

### Order, Operations & Divisibility
| Symbol | Name | Meaning | Introduced In |
|---|---|---|---|
| $<, >, \le, \ge$ | Strict / non-strict order | $a < b$ means $a$ lies strictly to the left of $b$ on the number line ($b - a$ is positive). | [A.01](foundations/01-mathematical-language-and-numbers.md) |
| $\lvert x \rvert$ | Absolute value | Distance of $x$ from $0$ on the number line: $\lvert x \rvert = x$ if $x \ge 0$, and $-x$ if $x < 0$. | [A.01](foundations/01-mathematical-language-and-numbers.md) |
| $-a$ | Additive inverse | The unique number such that $a + (-a) = 0$. | [A.02](foundations/02-arithmetic-operations-and-properties.md) |
| $a^{-1}$ or $\frac{1}{a}$ | Multiplicative inverse | For $a \neq 0$, the unique number such that $a \cdot a^{-1} = 1$. | [A.02](foundations/02-arithmetic-operations-and-properties.md) |
| $d \mid n$ | Divides | For $d, n \in \mathbb{Z}$ with $d \neq 0$, there exists $k \in \mathbb{Z}$ such that $n = d \cdot k$. | [A.02](foundations/02-arithmetic-operations-and-properties.md) |
| $d \nmid n$ | Does not divide | No integer $k$ exists such that $n = d \cdot k$. | [A.02](foundations/02-arithmetic-operations-and-properties.md) |
| $\gcd(a, b)$ | Greatest common divisor | Largest positive integer $d$ dividing both $a$ and $b$. | [A.04](foundations/04-primes-gcd-lcm.md) |
| $\operatorname{lcm}(a, b)$ | Least common multiple | Smallest positive integer $m$ divisible by both $a$ and $b$. | [A.04](foundations/04-primes-gcd-lcm.md) |
| $\sqrt[n]{a}$ | Principal $n$-th root | Unique non-negative $r$ with $r^n = a$ (for $a \ge 0$). | [A.05](foundations/05-exponents-roots-and-radicals.md) |

---

## Division B: Elementary Algebra

| Symbol | Name | Meaning | Introduced In |
|---|---|---|---|
| $\Delta$ | Discriminant | For $ax^2 + bx + c = 0$, $\Delta = b^2 - 4ac$ (determines root count). | [B.04](algebra/04-quadratics-and-radicals.md) |
| $f \colon A \to B$ | Function | Rule assigning to each $x \in A$ a unique $f(x) \in B$. | [B.05](algebra/05-exponentials-logarithms-and-functions.md) |
| $f \circ g$ | Function composition | $(f \circ g)(x) = f(g(x))$. | [B.05](algebra/05-exponentials-logarithms-and-functions.md) |
| $f^{-1}$ | Inverse function | Reverses $f$: $f^{-1}(f(x)) = x$. | [B.05](algebra/05-exponentials-logarithms-and-functions.md) |
| $\log_b y$ | Logarithm (base $b$) | Unique $x$ such that $b^x = y$ ($b > 0, b \neq 1, y > 0$). | [B.05](algebra/05-exponentials-logarithms-and-functions.md) |
