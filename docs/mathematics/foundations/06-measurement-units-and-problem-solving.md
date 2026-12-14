# Chapter A.06: Measurement, Units, Elementary Geometry & Problem Solving

**Primary References:** Serge Lang, *Basic Mathematics*, Ch. 5 & Ch. 7; Harold R. Jacobs, *Elementary Algebra*, Ch. 1–2.  
**Prerequisites:** [Chapters A.01–A.05](05-exponents-roots-and-radicals.md).

---

## A. Motivation

Pure numbers have no physical scale: $5 + 3 = 8$ is true for apples, meters, or seconds, but $5\text{ meters} + 3\text{ seconds}$ is **meaningless**. In science, engineering, and computer graphics, numbers carry **units** (dimensions) and describe **geometric measurements** (length, area, volume, angle). Dimensional reasoning catches algebraic errors before you ever compute a number, and connects arithmetic to the physical world.

---

## B. Prerequisites

- Fractions, ratios, and proportions ([Chapter A.03](03-fractions-decimals-ratios-percentages.md)).
- Exponents and square roots ([Chapter A.05](05-exponents-roots-and-radicals.md)).

---

## C. Conceptual Introduction

Treating units as algebraic factors ($5\text{ m/s} \times 3\text{ s} = 15\text{ m}$) works because physical quantities obey the same distributive and multiplicative scaling rules as numbers. Similarly, area scales as the **square** of length ($\text{m}^2$), and volume scales as the **cube** of length ($\text{m}^3$).

---

## D. Formal Mathematical Definitions

1. **Dimensional Consistency:** Two quantities can be added or equated **only** if they share the exact same dimension (e.g., length, time, mass, or dimensionless).
2. **Unit Conversion Factor:** A ratio equal to $1$ formed from equivalent measurements (e.g., $\frac{100\text{ cm}}{1\text{ m}} = 1$).
3. **Scientific Notation:** Expressing a nonzero real number $x$ as:

    $$x = \pm m \times 10^k \qquad \text{with } 1 \le m < 10,\; k \in \mathbb{Z}$$

4. **Elementary Geometric Measures:**
   - **Rectangle** (sides $w, h$): Perimeter $P = 2(w + h)$, Area $A = wh$.
   - **Triangle** (base $b$, height $h$): Area $A = \frac{1}{2}bh$.
   - **Right Triangle** (legs $a, b$, hypotenuse $c$): $a^2 + b^2 = c^2$ (Pythagorean Theorem, proved geometrically in Division C).
   - **Circle** (radius $r$): Circumference $C = 2\pi r$, Area $A = \pi r^2$.
   - **Rectangular Box** ($w \times h \times d$): Volume $V = whd$.

---

## E. Mathematical Development and Derivations

### 1. Why Area of a Triangle Is $\frac{1}{2}bh$
Given a triangle with base $b$ and perpendicular height $h$ (dropping an altitude inside the base), the altitude splits the triangle into two right triangles. Each right triangle is exactly half of a rectangle of the same base and height. By additivity of area:

$$A = \frac{1}{2} b_1 h + \frac{1}{2} b_2 h = \frac{1}{2}(b_1 + b_2)h = \frac{1}{2}bh$$

### 2. Scaling Law for Area and Volume
If every linear dimension of a figure is scaled by a positive factor $k > 0$:
- Lengths scale by $k^1 = k$.
- Areas scale by $k^2$ (since $A' = (kw)(kh) = k^2(wh) = k^2 A$).
- Volumes scale by $k^3$ (since $V' = (kw)(kh)(kd) = k^3 V$).

---

## F. Theorems and Proofs

### Theorem 1 (Dimensional Invariance of Conversion)
Multiplying a physical quantity $Q$ by a unit conversion factor $\frac{u_2}{u_1} = 1$ preserves the physical quantity while changing its numerical representation.
*(Proof: By the multiplicative identity axiom, $Q \cdot 1 = Q$. Since $1\text{ m} = 100\text{ cm}$, $\frac{100\text{ cm}}{1\text{ m}} = 1$, so $3.5\text{ m} \cdot \frac{100\text{ cm}}{1\text{ m}} = 350\text{ cm}$ represents the same physical length. $\blacksquare$)*

---

## G. Worked Examples

### Example 1 (Elementary): Compound Unit Conversion
Convert $90\text{ km/h}$ to $\text{m/s}$.

**Solution:**

$$90\,\frac{\text{km}}{\text{h}} \cdot \frac{1000\text{ m}}{1\text{ km}} \cdot \frac{1\text{ h}}{3600\text{ s}} = \frac{90000}{3600}\,\frac{\text{m}}{\text{s}} = 25\text{ m/s}$$

### Example 2 (Intermediate): Area Unit Conversion Pitfall
How many square centimeters ($\text{cm}^2$) are in $1\text{ m}^2$?

**Solution:**
Since $1\text{ m} = 100\text{ cm}$, squaring both sides gives:

$$1\text{ m}^2 = (100\text{ cm})^2 = 10000\text{ cm}^2$$

### Example 3 (Conceptual): Estimation (Order of Magnitude)
Estimate the number of pixels in a $3840 \times 2160$ (4K) display.

**Solution:**
$3840 \approx 4 \times 10^3$ and $2160 \approx 2 \times 10^3$, so $4 \times 10^3 \cdot 2 \times 10^3 = 8 \times 10^6$ (about 8 million pixels; exact value: $8,294,400$).

### Example 4 (Challenging): Scaling a 3D Model
A 3D mesh cube of side $2\text{ cm}$ is scaled uniformly so its surface area becomes $9$ times larger. By what factor does its volume increase?

**Solution:**
Area scales as $k^2 = 9 \implies k = 3$ (since $k > 0$). Volume scales as $k^3 = 3^3 = 27$.

---

## H. Applications and Connections
- **Physics & Dimensional Analysis:** Verifying formulas like $d = \frac{1}{2}at^2$ ($\text{m/s}^2 \cdot \text{s}^2 = \text{m}$).
- **Computer Graphics:** Distinguishing world-space units (meters) from pixel units, and understanding why doubling resolution quadruples ($2^2 = 4$) fragment shader workload.

---

## I. Common Mistakes
1. **Linear Conversion for Areas/Volumes:** Thinking $1\text{ m}^2 = 100\text{ cm}^2$ instead of $100^2 = 10000\text{ cm}^2$.
2. **Adding Incompatible Units:** Writing $2\text{ m} + 50\text{ cm} = 52$ without converting to a common unit ($2.5\text{ m}$ or $250\text{ cm}$).

---

## J. Exercises

1. Convert $15\text{ m/s}$ to $\text{km/h}$.
2. Convert $2.5\text{ m}^3$ to $\text{cm}^3$ using scientific notation.
3. A right triangle has legs $5\text{ cm}$ and $12\text{ cm}$. Find its hypotenuse and area.
4. Estimate $(4.92 \times 10^5) \times (1.98 \times 10^{-2})$ to one significant figure, then compute the exact value.
5. A cylindrical tank's radius and height are both doubled. By what factor does its volume increase?
6. A texture of size $512 \times 512$ occupies $1\text{ MB}$ of memory. Assuming identical bytes per pixel, how much memory does a $2048 \times 2048$ texture require?

---

## K. Solutions

1. $15\,\frac{\text{m}}{\text{s}} \cdot \frac{3600\text{ s}}{1\text{ h}} \cdot \frac{1\text{ km}}{1000\text{ m}} = 54\text{ km/h}$.
2. $2.5\text{ m}^3 \cdot (10^2\text{ cm/m})^3 = 2.5 \times 10^6\text{ cm}^3$.
3. Hypotenuse $c = \sqrt{5^2 + 12^2} = \sqrt{25 + 144} = \sqrt{169} = 13\text{ cm}$. Area $A = \frac{1}{2}(5)(12) = 30\text{ cm}^2$.
4. Estimate: $5 \times 10^5 \cdot 2 \times 10^{-2} = 10 \times 10^3 = 1 \times 10^4 = 10000$. Exact: $4.92 \times 1.98 \times 10^3 = 9.7416 \times 10^3 = 9741.6$.
5. Both linear dimensions scale by $k = 2$, so volume scales by $k^3 = 2^3 = 8$.
6. Each side scales by $\frac{2048}{512} = 4$, so pixel area scales by $4^2 = 16$. Memory $= 16\text{ MB}$.

---

## L. Mastery Assessment
- [ ] Perform multi-step unit conversions including squared and cubed units.
- [ ] Explain area ($k^2$) and volume ($k^3$) scaling laws.
- [ ] Score at least 5/6 on the exercises above.
