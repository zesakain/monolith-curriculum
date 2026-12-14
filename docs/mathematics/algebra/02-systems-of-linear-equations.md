# Chapter B.02: Systems of Linear Equations

**Primary References:** Serge Lang, *Basic Mathematics*, Ch. 2 (*Linear Equations*); Harold R. Jacobs, *Elementary Algebra*, Ch. 7 (*Simultaneous Equations*).  
**Prerequisites:** [Chapter B.01](01-variables-expressions-and-linear-equations.md).

---

## A. Motivation

Many real problems involve **multiple unknowns** constrained by **multiple conditions** simultaneously—for instance, finding where two straight paths intersect, or balancing two chemical/resource mixtures. A single equation in two variables ($2x + y = 5$) has infinitely many solutions; we need a **system** of equations to pin down a unique point.

---

## B. Prerequisites

- Linear equations in one variable ([Chapter B.01](01-variables-expressions-and-linear-equations.md)).

---

## C. Conceptual Introduction

A linear equation $ax + by = c$ (with $a, b$ not both $0$) represents a **straight line** in the plane. Solving a $2 \times 2$ system means finding all points $(x, y)$ that lie on **both** lines at once. Geometrically, two lines in a plane can:
1. Intersect at **exactly one point** (unique solution).
2. Be **parallel and distinct** (no solution — inconsistent).
3. **Coincide** as the same line (infinitely many solutions — dependent).

---

## D. Formal Mathematical Definitions

1. **System of Two Linear Equations:**

    $$\begin{cases} a_1 x + b_1 y = c_1 \\ a_2 x + b_2 y = c_2 \end{cases}$$

2. **Solution:** An ordered pair $(x, y) \in \mathbb{R}^2$ that satisfies both equations simultaneously.
3. **Consistent vs. Inconsistent:** A system is **consistent** if it has at least one solution, and **inconsistent** if it has no solution.

---

## E. Mathematical Development and Derivations

### 1. Method of Elimination (General $2 \times 2$ Derivation)
Consider:

$$\begin{cases} a_1 x + b_1 y = c_1 \\ a_2 x + b_2 y = c_2 \end{cases}$$

Multiply the first equation by $b_2$ and the second by $b_1$ to match the $y$-coefficients:

$$\begin{cases} a_1 b_2 x + b_1 b_2 y = c_1 b_2 \\ a_2 b_1 x + b_1 b_2 y = c_2 b_1 \end{cases}$$

Subtract the second from the first ($y$ is eliminated):

$$(a_1 b_2 - a_2 b_1) x = c_1 b_2 - c_2 b_1$$

Similarly, eliminating $x$ gives:

$$(a_1 b_2 - a_2 b_1) y = a_1 c_2 - a_2 c_1$$

Notice the quantity $\Delta = a_1 b_2 - a_2 b_1$ (the **$2 \times 2$ determinant**, studied deeply in Division G). Whenever $\Delta \neq 0$, there is a **unique** solution:

$$x = \frac{c_1 b_2 - c_2 b_1}{a_1 b_2 - a_2 b_1}, \qquad y = \frac{a_1 c_2 - a_2 c_1}{a_1 b_2 - a_2 b_1}$$

---

## F. Theorems and Proofs

### Theorem 1 (Solvability Criterion for $2 \times 2$ Systems)
The system $a_1 x + b_1 y = c_1$, $a_2 x + b_2 y = c_2$ has a **unique** solution if and only if $a_1 b_2 - a_2 b_1 \neq 0$.

**Proof:**
($\Leftarrow$) If $\Delta = a_1 b_2 - a_2 b_1 \neq 0$, the elimination formulas above give explicit values $(x, y)$ that satisfy both equations, and any solution must satisfy $\Delta x = c_1 b_2 - c_2 b_1$ and $\Delta y = a_1 c_2 - a_2 c_1$, proving uniqueness.
($\Rightarrow$) If $\Delta = 0$, then $(a_2, b_2)$ is a scalar multiple of $(a_1, b_1)$ (assuming neither equation is $0=0$), meaning the two lines have the same slope/direction: they are either parallel (no solution) or identical (infinitely many solutions)—never a unique intersection. $\blacksquare$

---

## G. Worked Examples

### Example 1 (Elementary): Elimination
Solve $\begin{cases} 3x + 2y = 16 \\ 5x - 2y = 8 \end{cases}$.

**Solution:**
Add the two equations directly: $8x = 24 \implies x = 3$. Substitute into the first: $3(3) + 2y = 16 \implies 2y = 7 \implies y = \frac{7}{2}$. Solution: $\left(3, \frac{7}{2}\right)$.

### Example 2 (Intermediate): $3 \times 3$ System
Solve $\begin{cases} x + y + z = 6 \\ 2x - y + z = 3 \\ x + 2y - z = 2 \end{cases}$.

**Solution:**
- Add (1) and (3) to eliminate $z$: $2x + 3y = 8$.
- Add (2) and (3) to eliminate $z$: $3x + y = 5 \implies y = 5 - 3x$.
- Substitute into $2x + 3y = 8$: $2x + 3(5 - 3x) = 8 \implies -7x = -7 \implies x = 1$.
- Then $y = 5 - 3(1) = 2$, and $z = 6 - 1 - 2 = 3$. Solution: $(1, 2, 3)$.

### Example 3 (Conceptual): Inconsistent vs. Dependent Systems
Classify: (a) $\begin{cases} 2x - 4y = 6 \\ x - 2y = 5 \end{cases}$, (b) $\begin{cases} 2x - 4y = 6 \\ x - 2y = 3 \end{cases}$.

**Solution:**
- (a) Multiply second by $2$: $2x - 4y = 10$, contradicting $2x - 4y = 6$. **Inconsistent** (parallel lines, $\emptyset$).
- (b) Multiply second by $2$: $2x - 4y = 6$, identical to the first. **Dependent** (infinitely many solutions: $\{(2y + 3, y) \mid y \in \mathbb{R}\}$).

### Example 4 (Application): Line Intersection
Find the intersection point of the lines $y = 2x - 1$ and $3x + 4y = 18$.

**Solution:**
Substitute $y = 2x - 1$ into $3x + 4y = 18$: $3x + 4(2x - 1) = 18 \implies 11x = 22 \implies x = 2$, $y = 3$. Intersection: $(2, 3)$.

---

## H. Applications and Connections
- **Linear Algebra Preview (Division G):** Elimination is the $2 \times 2$ and $3 \times 3$ seed of **Gaussian elimination**; $\Delta = a_1 b_2 - a_2 b_1$ is the **determinant**.

---

## I. Common Mistakes
1. **Multiplying Only One Side:** When scaling $x - 2y = 5$ by $2$, writing $2x - 4y = 5$ instead of $10$.
2. **Substituting Back Into the Same Equation:** Substituting $y = 5 - 3x$ back into the equation it came from produces $0 = 0$ instead of solving for $x$.

---

## J. Exercises

1. Solve by substitution: $\begin{cases} y = 3x - 4 \\ 2x + 5y = 14 \end{cases}$.
2. Solve by elimination: $\begin{cases} 4x + 3y = 11 \\ 3x - 2y = -4 \end{cases}$.
3. Solve the $3 \times 3$ system: $\begin{cases} x - y + 2z = 5 \\ 2x + y - z = 4 \\ 3x + 2y + z = 10 \end{cases}$.
4. For what value(s) of $k$ does $\begin{cases} kx + 2y = 4 \\ 3x + y = 2 \end{cases}$ have infinitely many solutions?
5. A boat travels $24\text{ km}$ downstream in $2\text{ hours}$ and returns upstream in $3\text{ hours}$. Find the boat's speed in still water and the current's speed.

---

## K. Solutions

1. $2x + 5(3x - 4) = 14 \implies 17x = 34 \implies x = 2$, $y = 2$.
2. Multiply first by $2$, second by $3$: $8x + 6y = 22$ and $9x - 6y = -12$. Adding: $17x = 10 \implies x = \frac{10}{17}$, $y = \frac{3(10/17) + 4}{2} = \frac{49}{17}$.
3. Add (1) and (2): $3x + z = 9 \implies z = 9 - 3x$. Add $2 \times (2)$ and (3): $7x + 4y - z = 18$ — easier: add (2) and (3): $5x + 3y = 14$. Also $2 \times (1) + 2 \times (2)$? Better: (1) $+ (3)$? Multiply (2) by $2$: $4x + 2y - 2z = 8$; add to (1): $5x + y = 13 \implies y = 13 - 5x$. Substitute into $5x + 3y = 14$: $5x + 3(13 - 5x) = 14 \implies -10x = -25 \implies x = \frac{5}{2}$, $y = \frac{1}{2}$, $z = \frac{3}{2}$.
4. Multiply second by $2$: $6x + 2y = 4$. For identical equations, $k = 6$.
5. Let $b =$ boat speed, $c =$ current speed. $b + c = \frac{24}{2} = 12$ and $b - c = \frac{24}{3} = 8$. Adding: $2b = 20 \implies b = 10\text{ km/h}$, $c = 2\text{ km/h}$.

---

## L. Mastery Assessment
- [ ] Derive the general $2 \times 2$ elimination solution and identify $\Delta = a_1 b_2 - a_2 b_1$.
- [ ] Score at least 4/5 on the exercises above.
