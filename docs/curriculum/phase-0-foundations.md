# Phase 0: Mathematical Foundations

**Goal:** Establish proof literacy, single- and multivariable calculus fluency, and geometric/algebraic linear algebra—without getting trapped in 12 overlapping pre-calculus and calculus textbooks.

## Core Curriculum

| Sub-Topic | Primary Resource | Role & Scope |
|---|---|---|
| **Proofs & Logic** | Richard Hammack — *Book of Proof* | Sets, logic, induction, functions, relations. (Replaces *Velleman* + *Kleene*.) |
| **Single-Variable Calculus** | James Stewart — *Calculus: Early Transcendentals* **OR** Michael Spivak — *Calculus* | Choose **Stewart** for fast engineering fluency, or **Spivak** if committing to pure-math rigor. Do **not** read 5 calculus books. |
| **Linear Algebra (Applied)** | Gilbert Strang — *Introduction to Linear Algebra* | Matrices, subspaces, eigenvalues, SVD, projections. |
| **Linear Algebra (Rigorous)** | Sheldon Axler — *Linear Algebra Done Right* | Vector spaces, linear maps, invariant subspaces, spectral theorem. (Replaces *Lay* and *Hoffman & Kunze*.) |
| **Multivariable & Vector Calc** | H. M. Schey — *Div, Grad, Curl, and All That* + John & Barbara Hubbard — *Vector Calculus, Linear Algebra, and Differential Forms* | Schey for rapid physical intuition ($\nabla, \nabla\cdot, \nabla\times$, Stokes); Hubbard for rigorous integration of linear algebra + multivariable calculus. |
| **Discrete Math** | Kenneth H. Rosen — *Discrete Mathematics and Its Applications* (selected chapters) | Combinatorics, recurrences, graphs, trees. |

## Optional / Deepening
- **Serge Lang — *Basic Mathematics***: Only if pre-calculus/trigonometry gaps exist.
- **Tom M. Apostol — *Calculus, Vol. 1 & 2***: Reference for linear differential equations and rigorous integration.

## Engineering Milestone
- **Math Verification Suite (C++20 / Python):** Implement 2D/3D vector, matrix, quaternion, and linear solver primitives (`LU` / `QR` via Householder) and validate orthogonality, determinant identities, and projection properties with automated unit tests.
