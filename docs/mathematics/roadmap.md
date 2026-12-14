# Complete Mathematics Roadmap (Parts A–S)

This roadmap organizes all 19 mathematical subjects into **5 Progressive Tiers**. Rather than treating mathematics as a flat checklist, each tier establishes the definitions, proof techniques, and conceptual machinery required by the next.

---

## Tier 1: Foundations & Mathematical Literacy

| Part | Subject | Core Scope | Primary References |
|---|---|---|---|
| **A** | **Elementary Mathematics** | Arithmetic, number systems ($\mathbb{N}, \mathbb{Z}, \mathbb{Q}, \mathbb{R}$), fractions, ratios, exponents, radicals, algebraic expressions, equations, inequalities, polynomials, factoring, functions, coordinate systems. | Lang (*Basic Math*), Jacobs (*Elementary Algebra*) |
| **B** | **Mathematical Reasoning** | Propositions, logical operators, quantifiers ($\forall, \exists$), sets, relations, functions, direct proofs, contradiction, contraposition, mathematical induction, equivalence, necessary/sufficient conditions. | Hammack (*Book of Proof*), Velleman (*How to Prove It*) |
| **C** | **Geometry & Trigonometry** | Euclidean plane & solid geometry, congruence, similarity, circles, coordinate geometry, radians, trigonometric functions & identities, inverse trig, polar coordinates. | Lang & Murrow (*Geometry*), Stewart (*Precalculus*) |
| **D** | **Precalculus** | Polynomial, rational, exponential, and logarithmic functions; complex numbers ($\mathbb{C}$); sequences & series; parametric equations; polar functions. | Stewart (*Precalculus*) |

> **Pedagogical Note:** Part B (*Mathematical Reasoning*) is placed **before** Calculus I so the learner never memorizes $\epsilon$-$\delta$ definitions or induction proofs mechanically.

---

## Tier 2: Core Calculus, Linear Algebra & Discrete Foundations

| Part | Subject | Core Scope | Primary References |
|---|---|---|---|
| **E** | **Calculus I** | Real number properties, $\epsilon$-$\delta$ limits, continuity, derivatives, differentiation rules, chain rule, implicit differentiation, Mean Value Theorem, Taylor polynomials, optimization/related rates. | Spivak (*Calculus*), Apostol Vol. 1 |
| **F** | **Calculus II** | Darboux/Riemann integration, Fundamental Theorem of Calculus, integration techniques, improper integrals, sequences, infinite series, convergence tests, power & Taylor series. | Spivak (*Calculus*), Apostol Vol. 1 |
| **G** | **Linear Algebra** | Vectors, matrices, linear systems, Gaussian elimination, vector spaces, subspaces, linear independence, basis/dimension, linear transformations, determinants, eigenvalues/eigenvectors, orthogonality, inner product spaces, diagonalization, SVD. | Strang (*Intro to LA*), Axler (*LA Done Right*) |
| **I** | **Discrete Mathematics** | Logic, set theory, relations, functions, combinatorics, counting, recurrence relations, graph theory, trees, Boolean algebra, discrete structures. | Rosen (*Discrete Math*), Diestel (*Graph Theory*), Graham/Knuth (*Concrete Math*) |
| **J** | **Number Theory** | Divisibility, primes, GCD, Euclidean algorithm, modular arithmetic, congruences, Fundamental Theorem of Arithmetic, Diophantine equations. | Burton (*Elementary Number Theory*), Silverman |

> **Pedagogical Note:** Parts G (*Linear Algebra*) and I (*Discrete Mathematics*) can be studied in parallel with or immediately following Calculus I–II. Part J (*Number Theory*) builds directly on Part B (induction/proofs) and Part I (modular/discrete structures).

---

## Tier 3: Multivariable Calculus, Analysis & Differential Equations

| Part | Subject | Core Scope | Primary References |
|---|---|---|---|
| **H** | **Multivariable Calculus** | Functions of $\mathbb{R}^n \to \mathbb{R}^m$, limits/continuity, partial derivatives, gradients, directional derivatives, multivariable chain rule, multiple integrals, Jacobians, coordinate transforms, vector fields, $\nabla\cdot, \nabla\times$, line/surface integrals, Green's, Stokes', and Divergence theorems. | Schey (*Div, Grad, Curl*), Hubbard & Hubbard |
| **K** | **Real Analysis** | Completeness of $\mathbb{R}$ (supremum axiom), sequences/series rigor, metric spaces, compactness, connectedness, uniform continuity, uniform convergence of function sequences, Riemann-Stieltjes / Riemann integrability criteria. | Abbott (*Understanding Analysis*), Rudin (*Principles*) |
| **L** | **Differential Equations** | First-order & second-order ODEs, linear systems of ODEs, Laplace transforms, boundary value problems, numerical ODE methods, phase-plane stability, nonlinear systems. | Boyce/DiPrima/Meade, Strogatz (*Nonlinear Dynamics*) |

### Justification of Depth for Part K (Real Analysis)
Real Analysis is **not** included for abstract ornament. It is the mandatory bridge that:
1. Explains *why* Taylor series, uniform convergence, and term-by-term differentiation/integration work.
2. Introduces **metric spaces, compactness, and connectedness**, which are required for **Part P (Optimization)** (Weierstrass extreme value theorem, convex set topology) and **Part R (Differential Geometry)**.
3. Prepares the learner for **Part O (Measure Theory)** without hand-waving.

---

## Tier 4: Numerical Computing, Probability & Optimization

| Part | Subject | Core Scope | Primary References |
|---|---|---|---|
| **M** | **Numerical Analysis** | IEEE-754 floating-point arithmetic, rounding/truncation errors, conditioning & numerical stability, root finding, interpolation, numerical differentiation/integration, numerical linear systems ($LU, QR, \text{Cholesky}$), iterative methods (CG, GMRES), numerical eigenvalues. | Heath (*Scientific Computing*), Trefethen & Bau (*Numerical LA*) |
| **N** | **Probability & Statistics** | Probability spaces, conditional probability & Bayes, random variables, discrete/continuous distributions, expectation, variance, covariance, joint distributions, LLN & CLT, statistical inference, Monte Carlo methods. | Blitzstein & Hwang, Hogg/McKean/Craig, Owen (*Monte Carlo*) |
| **P** | **Optimization** | Unconstrained & constrained optimization, gradient descent, Newton/quasi-Newton methods, convex sets & convex functions, Lagrange multipliers, Karush-Kuhn-Tucker (KKT) conditions, numerical optimization. | Boyd & Vandenberghe (*Convex Opt*), Nocedal & Wright (*Numerical Opt*) |

---

## Tier 5: Advanced Analysis, Fourier Theory & Geometry

| Part | Subject | Core Scope | Primary References |
|---|---|---|---|
| **O** | **Measure Theory & Advanced Probability** | $\sigma$-algebras, measure spaces, measurable functions, Lebesgue integration, Monotone/Dominated Convergence Theorems, Fatou's Lemma, probability measures, stochastic processes. | Royden & Fitzpatrick (*Real Analysis*), Owen (*Monte Carlo*) |
| **Q** | **Fourier Analysis** | Periodic functions, Fourier series & convergence, Fourier transform, convolution theorem, Discrete Fourier Transform (DFT), Fast Fourier Transform (FFT), Nyquist-Shannon sampling, frequency analysis, filtering. | Stein & Shakarchi (*Fourier Analysis*), Oppenheim & Schafer |
| **R** | **Differential Geometry** | Parametrized curves, tangent vectors, arc length, curvature & torsion, regular surfaces, surface normals, first & second fundamental forms, Gaussian/mean curvature, geodesics, coordinate charts, manifolds (when justified). | do Carmo (*Diff Geom*), Crane (*Discrete Diff Geom*), Spivak (*Calculus on Manifolds*) |
| **S** | **Projective & Computational Geometry** | Homogeneous coordinates, projective spaces ($\mathbb{P}^2, \mathbb{P}^3$), projective & affine transformations, perspective projection, convex hulls, spatial partitioning (kd-trees, BSP, BVH), geometric intersection, Delaunay triangulation. | Lengyel (*FGED Vol. 1*), de Berg et al. (*Comp Geom*), Hartley & Zisserman |

### Where Measure Theory (Part O) Is Genuinely Useful (vs. Overkill)
- **Where Measure Theory IS genuinely useful:**
  1. **Lebesgue Integration & Convergence Theorems (MCT / DCT):** Justifies interchanging limits and integrals in Fourier analysis, PDEs, and rendering/physics integrals.
  2. **Rigorous Probability & Monte Carlo:** Defining continuous + discrete + singular distributions (e.g., Dirac delta distributions in ideal specular reflections) on a single unified measure space, and **Radon-Nikodym derivatives** for change-of-measure in importance sampling.
  3. **Stochastic Processes:** Formalizing martingales, Markov chains, and Brownian motion.
- **Where Measure Theory is NOT required:**
  - Elementary combinatorics, basic discrete distributions, standard hypothesis testing, and routine Riemann integration of smooth functions do **not** require $\sigma$-algebras; Part N handles them cleanly using multivariable calculus.
