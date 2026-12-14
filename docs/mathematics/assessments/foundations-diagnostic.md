# Diagnostic & Mastery Assessment: Division A (Chapters 1–2)

**Passing Standard:** Complete all problems without reference notes. To pass, you must achieve **at least 85%** overall and **100% on the structural proof items (Problems 5–6)**.

---

## Problems

1. **(Number Classification)** For each number, state the **smallest** set among $\mathbb{N}, \mathbb{W}, \mathbb{Z}, \mathbb{Q}, \mathbb{R}$ to which it belongs:
   (a) $-\frac{24}{6}$, (b) $\frac{0}{7}$, (c) $\frac{7}{3}$, (d) $-15$, (e) $\sqrt{3}$.
2. **(Order & Absolute Value)** Order from least to greatest: $-\frac{4}{5},\; -\frac{7}{9},\; -\lvert -\frac{1}{2} \rvert,\; 0,\; \frac{2}{11}$.
3. **(Distance)** Find the exact distance on the number line between $-\frac{5}{4}$ and $\frac{7}{6}$.
4. **(Axiom Identification)** Justify each equality in the derivation $(a + b)^2 = a^2 + 2ab + b^2$ using only commutativity, associativity, and distributivity.
5. **(Proof — Sign Rule)** Using only the arithmetic axioms and $a \cdot 0 = 0$, prove that $(-a)(-b) = ab$ for all $a, b \in \mathbb{R}$.
6. **(Proof — Divisibility)** Let $d, a, b \in \mathbb{Z}$ with $d \neq 0$. Prove that if $d \mid a$ and $d \mid (a + b)$, then $d \mid b$.

---

## Answer Key & Grading Rubric

1. (a) $-\frac{24}{6} = -4 \in \mathbb{Z}$; (b) $0 \in \mathbb{W}$; (c) $\frac{7}{3} \in \mathbb{Q}$; (d) $-15 \in \mathbb{Z}$; (e) $\sqrt{3} \in \mathbb{R}$ (irrational).
2. $-\frac{4}{5} = -\frac{36}{45} < -\frac{7}{9} = -\frac{35}{45} < -\frac{1}{2} < 0 < \frac{2}{11}$.
3. $\left\lvert \frac{7}{6} - \left(-\frac{5}{4}\right) \right\rvert = \left\lvert \frac{14}{12} + \frac{15}{12} \right\rvert = \frac{29}{12}$.
4. $(a+b)(a+b) = (a+b)a + (a+b)b$ *(distributivity)* $= a^2 + ba + ab + b^2$ *(distributivity)* $= a^2 + ab + ab + b^2$ *(commutativity)* $= a^2 + 2ab + b^2$ *(distributivity: $1\cdot ab + 1\cdot ab = (1+1)ab$)*.
5. See [Chapter A.02, Theorem 2](../foundations/02-arithmetic-operations-and-properties.md#f-theorems-and-proofs).
6. Since $d \mid a$ and $d \mid (a+b)$, $a = dk$ and $a+b = dm$ for some $k, m \in \mathbb{Z}$. Subtracting gives $b = (a+b) - a = dm - dk = d(m - k)$. Since $m - k \in \mathbb{Z}$, $d \mid b$. $\blacksquare$
