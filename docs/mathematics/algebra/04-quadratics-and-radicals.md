# Chapter B.04: Quadratic Equations & Radical Equations

**Primary References:** Serge Lang, *Basic Mathematics*, Ch. 4 (*Quadratic Equations*); Harold R. Jacobs, *Elementary Algebra*, Ch. 12–13.  
**Prerequisites:** [Chapter B.03](03-polynomials-and-factoring.md), [Chapter A.05](../foundations/05-exponents-roots-and-radicals.md).

---

## A. Motivation

Linear equations ($ax + b = 0$) model constant-rate processes. The moment we compute projectile motion ($h(t) = -\frac{1}{2}gt^2 + v_0 t + h_0$), ray–sphere intersections in computer graphics, or rectangular areas, we encounter **quadratic equations** ($ax^2 + bx + c = 0$). Unlike linear equations, quadratics can have two solutions, one solution, or no real solutions at all—and **completing the square** derives the universal formula for solving every quadratic.

---

## B. Prerequisites

- Factoring and the Zero-Product Property ([Chapter B.03](03-polynomials-and-factoring.md)).
- Square roots and $\sqrt{x^2} = \lvert x \rvert$ ([Chapter A.05](../foundations/05-exponents-roots-and-radicals.md)).

---

## C. Conceptual Introduction

Why is "completing the square" named that? Geometrically, $x^2 + bx$ is an $x \times x$ square plus a rectangle of area $bx$. Splitting that rectangle into two strips of width $\frac{b}{2}$ and placing them on two sides of the square leaves a missing corner of size $\left(\frac{b}{2}\right)^2$. Adding $\left(\frac{b}{2}\right)^2$ literally completes the geometric square $\left(x + \frac{b}{2}\right)^2$!

---

## D. Formal Mathematical Definitions

1. **Quadratic Equation:** An equation reducible to standard form:

    $$ax^2 + bx + c = 0 \qquad (a, b, c \in \mathbb{R},\; a \neq 0)$$

2. **Discriminant ($\Delta$):**

    $$\Delta \stackrel{\text{def}}{=} b^2 - 4ac$$

3. **Radical Equation:** An equation in which the unknown variable appears inside a radical ($\sqrt{\cdot}$).

---

## E. Mathematical Development and Derivations

### 1. Deriving the Quadratic Formula by Completing the Square
Start with $ax^2 + bx + c = 0$ where $a \neq 0$.
1. Divide through by $a$:

    $$x^2 + \frac{b}{a}x + \frac{c}{a} = 0$$

2. Move the constant term to the right:

    $$x^2 + \frac{b}{a}x = -\frac{c}{a}$$

3. Add $\left(\frac{b}{2a}\right)^2 = \frac{b^2}{4a^2}$ to both sides to complete the square on the left:

    $$x^2 + \frac{b}{a}x + \frac{b^2}{4a^2} = \frac{b^2}{4a^2} - \frac{c}{a}$$

4. Factor the left side and combine the right side over $4a^2$:

    $$\left(x + \frac{b}{2a}\right)^2 = \frac{b^2 - 4ac}{4a^2}$$

5. Take square roots of both sides (noting $\sqrt{4a^2} = 2\lvert a \rvert$, and the $\pm$ absorbs the sign of $a$):
   - If $b^2 - 4ac < 0$, there is **no real solution** (a square cannot be negative in $\mathbb{R}$).
   - If $b^2 - 4ac \ge 0$:

    $$x + \frac{b}{2a} = \pm \frac{\sqrt{b^2 - 4ac}}{2a} \implies x = \frac{-b \pm \sqrt{b^2 - 4ac}}{2a}$$

---

## F. Theorems and Proofs

### Theorem 1 (Discriminant Classification)
For $ax^2 + bx + c = 0$ ($a \neq 0$) with $\Delta = b^2 - 4ac$:
- If $\Delta > 0$, there are **two distinct** real roots.
- If $\Delta = 0$, there is **one repeated** real root ($x = -\frac{b}{2a}$).
- If $\Delta < 0$, there are **no** real roots.

*(Proof: Immediate from $\left(x + \frac{b}{2a}\right)^2 = \frac{\Delta}{4a^2}$, since $4a^2 > 0$: $\sqrt{\Delta} > 0$ gives two distinct values, $\sqrt{0} = 0$ gives one value, and $\Delta < 0$ is impossible in $\mathbb{R}$. $\blacksquare$)*

### Theorem 2 (Vieta's Formulas for Quadratics)
If $r_1, r_2$ are the roots of $ax^2 + bx + c = 0$ ($a \neq 0$), then:

$$r_1 + r_2 = -\frac{b}{a}, \qquad r_1 r_2 = \frac{c}{a}$$

**Proof:**
Since $r_1, r_2$ are roots, $ax^2 + bx + c = a(x - r_1)(x - r_2) = a(x^2 - (r_1 + r_2)x + r_1 r_2) = ax^2 - a(r_1 + r_2)x + a r_1 r_2$. Equating coefficients of $x$ and $1$ gives $-a(r_1 + r_2) = b$ and $a r_1 r_2 = c$. Dividing by $a \neq 0$ yields both identities. $\blacksquare$

---

## G. Worked Examples

### Example 1 (Elementary): Solving by Completing the Square
Solve $x^2 - 6x + 4 = 0$.

**Solution:**
$x^2 - 6x = -4 \implies x^2 - 6x + 9 = -4 + 9 \implies (x - 3)^2 = 5 \implies x = 3 \pm \sqrt{5}$.

### Example 2 (Intermediate): Radical Equation & Extraneous Roots
Solve $\sqrt{x + 7} = x + 1$.

**Solution:**
Square both sides: $x + 7 = (x + 1)^2 = x^2 + 2x + 1 \implies x^2 + x - 6 = 0 \implies (x + 3)(x - 2) = 0$.
Candidate solutions: $x = -3$ and $x = 2$.
**Mandatory check** (squaring is not reversible!):
- $x = -3$: $\sqrt{-3 + 7} = \sqrt{4} = 2$, whereas $-3 + 1 = -2$. **Extraneous!**
- $x = 2$: $\sqrt{2 + 7} = 3 = 2 + 1$. **Valid!**
Solution: $x = 2$.

### Example 3 (Challenging): Using Vieta's Formulas
If $r_1, r_2$ are the roots of $2x^2 - 5x + 1 = 0$, find $r_1^2 + r_2^2$ without computing $r_1$ or $r_2$.

**Solution:**
By Vieta's formulas, $r_1 + r_2 = \frac{5}{2}$ and $r_1 r_2 = \frac{1}{2}$. Therefore:

$$r_1^2 + r_2^2 = (r_1 + r_2)^2 - 2r_1 r_2 = \left(\frac{5}{2}\right)^2 - 2\left(\frac{1}{2}\right) = \frac{25}{4} - 1 = \frac{21}{4}$$

---

## H. Applications and Connections
- **Ray–Sphere Intersection:** Substituting a ray $\mathbf{p}(t) = \mathbf{o} + t\mathbf{d}$ into $\|\mathbf{p} - \mathbf{c}\|^2 = R^2$ produces a quadratic in $t$; the discriminant $\Delta$ determines whether the ray misses ($\Delta < 0$), grazes ($\Delta = 0$), or pierces ($\Delta > 0$) the sphere.

---

## I. Common Mistakes
1. **Forgetting to Check Extraneous Solutions in Radical Equations:** Squaring $A = B$ yields $A^2 = B^2$, which is also satisfied by $A = -B$. Always substitute candidates back into the **original** equation.
2. **Dividing by $x$:** Solving $x^2 = 5x$ by dividing by $x$ loses the root $x = 0$. Always factor: $x(x - 5) = 0$.

---

## J. Exercises

1. Solve by completing the square: $2x^2 + 8x - 10 = 0$.
2. Use the discriminant to determine the number of real roots of $3x^2 - 4x + 2 = 0$.
3. Solve: $\sqrt{2x + 3} - x = 0$.
4. Solve: $x^4 - 5x^2 + 4 = 0$. *(Hint: Let $u = x^2$.)*
5. Find all values of $k$ for which $x^2 + kx + 9 = 0$ has exactly one real root.

---

## K. Solutions

1. Divide by $2$: $x^2 + 4x = 5 \implies (x + 2)^2 = 9 \implies x + 2 = \pm 3 \implies x = 1$ or $x = -5$.
2. $\Delta = (-4)^2 - 4(3)(2) = 16 - 24 = -8 < 0 \implies$ **no real roots**.
3. $\sqrt{2x + 3} = x$ (requires $x \ge 0$). Squaring: $2x + 3 = x^2 \implies x^2 - 2x - 3 = 0 \implies (x - 3)(x + 1) = 0$. Check: $x = 3$ gives $\sqrt{9} = 3$ (valid); $x = -1$ fails $x \ge 0$ (extraneous). Solution: $x = 3$.
4. $u^2 - 5u + 4 = 0 \implies (u - 1)(u - 4) = 0 \implies x^2 = 1$ or $x^2 = 4 \implies x \in \{-2, -1, 1, 2\}$.
5. $\Delta = k^2 - 36 = 0 \implies k = \pm 6$.

---

## L. Mastery Assessment
- [ ] Derive the quadratic formula from $ax^2 + bx + c = 0$ by completing the square.
- [ ] Prove Vieta's formulas and explain why radical equations can produce extraneous roots.
- [ ] Score at least 4/5 on the exercises above.
