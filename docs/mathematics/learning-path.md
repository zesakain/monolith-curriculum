# Mathematics Learning Path (Absolute Zero to Advanced Engineering)

This learning path defines the **ordered progression** across all 19 divisions (**A–S**) of the Mathematics Division. Every placement is governed by mathematical dependencies—not convention.

---

## Guiding Principle

> *"Never skip prerequisites merely because a topic is commonly considered elementary. A student must always know what they are learning, why they are learning it, what they must already know, what comes next, and how mastery is evaluated."*

---

## Stage I: Absolute Foundations (Divisions A–D)

| Order | Division | Core Focus | Strict Prerequisites | Parallel / Co-Requisites |
|---|---|---|---|---|
| **1** | **A. Elementary Mathematics** | Number systems ($\mathbb{N}, \mathbb{W}, \mathbb{Z}, \mathbb{Q}, \mathbb{R}$), number lines, arithmetic operations & properties, divisibility, fractions, decimals, ratios, exponents, radicals, units, intro variables. | None (starts from absolute zero) | — |
| **2** | **B. Elementary Algebra** | Algebraic manipulation, linear equations/systems, polynomials, factoring, quadratics, rational/exponential/logarithmic expressions, functions, domain/range, inverses. | Division A | Informal reasoning from Division D |
| **3** | **C. Geometry & Trigonometry** | Euclidean plane/solid geometry, congruence, similarity, circles, perimeter/area/volume, Cartesian coordinates, vectors in geometry, trig ratios, unit circle, identities, conics. | Division A, Division B (linear equations) | — |
| **4** | **D. Mathematical Reasoning & Proof** | Propositions, logical connectives, quantifiers, sets, relations, functions, direct/contrapositive/contradiction proofs, induction, equivalence relations, cardinality. | Division A, Division B | Taught progressively alongside B & C, formalized here before E & G |

---

## Stage II: Core University Mathematics (Divisions E–J)

| Order | Division | Core Focus | Strict Prerequisites | Parallel / Co-Requisites |
|---|---|---|---|---|
| **5** | **E. Precalculus** | Unified function theory, polynomial/rational/exp/log/trig synthesis, sequences & series, parametric equations, polar coordinates, complex numbers, vectors, limits preview. | Divisions B, C, D | — |
| **6** | **F. Single-Variable Calculus** | Limits, continuity, derivatives, chain rule, implicit differentiation, optimization, MVT, Taylor polynomials, Riemann integration, FTC, infinite series, power series. | Divisions D, E | — |
| **7** | **G. Linear Algebra** | Linear systems, Gaussian elimination, matrices, determinants, vector spaces, basis/dimension, linear transformations, rank-nullity, eigenvalues, inner products, Gram-Schmidt, QR, SVD, spectral theorem. | Divisions D, E | Can run in parallel with F (after E) |
| **8** | **I. Discrete Mathematics** | Combinatorics, counting, recurrences, graph theory, trees, DAGs, connectivity, discrete probability, Boolean algebra, asymptotic reasoning. | Division D | Can run in parallel with F or G |
| **9** | **J. Number Theory** | Divisibility, primes, GCD, Euclidean algorithm, modular arithmetic, congruences, Diophantine equations, arithmetic functions. | Divisions D, I | Optional after I; foundational for cryptography & hashing |

---

## Stage III: Multivariable, Analysis & Differential Equations (Divisions H, K, L)

| Order | Division | Core Focus | Strict Prerequisites | Parallel / Co-Requisites |
|---|---|---|---|---|
| **10** | **H. Multivariable & Vector Calculus** | $\mathbb{R}^n \to \mathbb{R}^m$ limits/continuity, partial/total derivatives, gradients, Jacobians, Hessians, multiple integrals, cylindrical/spherical, vector fields, line/surface integrals, Green's/Stokes'/Divergence theorems. | Divisions F, G | — |
| **11** | **K. Real Analysis** | Completeness of $\mathbb{R}$, sequences/series rigor, compactness, connectedness, uniform continuity, uniform convergence, Riemann integrability, metric spaces, point-set topology. | Divisions D, F | G (helpful for $\mathbb{R}^n$ norms) |
| **12** | **L. Differential Equations & Dynamical Systems** | First/higher-order ODEs, linear systems, IVPs/BVPs, existence & uniqueness, stability, numerical ODEs, nonlinear systems, phase portraits. | Divisions F, G | H |

---

## Stage IV: Numerical, Stochastic & Optimization Mathematics (Divisions M–P)

| Order | Division | Core Focus | Strict Prerequisites | Parallel / Co-Requisites |
|---|---|---|---|---|
| **13** | **M. Numerical Mathematics & Scientific Computing** | IEEE-754 floating-point, round-off/truncation error, conditioning, stability, root-finding, interpolation, numerical differentiation/integration, numerical linear algebra, iterative solvers. | Divisions G, H, L | — |
| **14** | **N. Probability & Statistics** | Probability spaces, axioms, conditioning, Bayes, random variables, discrete/continuous distributions, expectation, variance, covariance, LLN, CLT, estimation, hypothesis testing. | Divisions F, I | H (joint continuous densities) |
| **15** | **O. Measure Theory & Advanced Probability** | $\sigma$-algebras, measures, measurable functions, Lebesgue integration, MCT/DCT, product measures, Monte Carlo theory, importance sampling, variance reduction, QMC, Markov chains. | Divisions K, N | — |
| **16** | **P. Optimization** | Convex sets & functions, unconstrained/constrained optimization, Lagrange multipliers, KKT conditions, gradient/Newton methods, least-squares optimization. | Divisions G, H, K | M |

---

## Stage V: Harmonic Analysis & Geometry for Graphics/Engineering (Divisions Q–S)

| Order | Division | Core Focus | Strict Prerequisites | Parallel / Co-Requisites |
|---|---|---|---|---|
| **17** | **Q. Fourier Analysis & Signal Mathematics** | Periodic functions, Fourier series, Fourier transform, DFT, FFT, convolution, Nyquist-Shannon sampling, aliasing, filtering. | Divisions H, K | — |
| **18** | **R. Differential Geometry** | Parametrized curves, curvature/torsion, surfaces, tangent planes, normals, first & second fundamental forms, Gaussian/mean curvature, geodesics, charts, manifolds, differential forms. | Divisions G, H, K | L |
| **19** | **S. Projective & Computational Geometry** | Homogeneous coordinates, projective spaces, affine/projective transforms, perspective projection, robust geometric predicates, convex hulls, intersections, spatial structures. | Divisions C, G, I | H, P |
