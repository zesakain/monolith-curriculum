# Phase 1: Analysis, Differential Geometry & Numerics

**Goal:** Close the critical mathematical gaps identified in the audit—**Real Analysis**, **Differential Geometry**, **Monte Carlo Theory**, **Numerical Linear Algebra**, and **Fourier Sampling**—so that Physically Based Rendering and geometry processing are understood from first principles.

## Core Curriculum

| Sub-Topic | Primary Resource | Role & Scope |
|---|---|---|
| **Real Analysis (Bridge)** | Stephen Abbott — *Understanding Analysis* (or Rudin *Principles of Mathematical Analysis*) | Metric spaces, completeness, uniform convergence, $\mathbb{R}^n$ topology, rigorous integration. |
| **Differential Geometry** | Manfredo P. do Carmo — *Differential Geometry of Curves and Surfaces* | Frenet frames, first/second fundamental forms, Gaussian/mean curvature, tangent spaces, geodesics. |
| **Discrete Differential Geometry** | Keenan Crane — *Discrete Differential Geometry: An Applied Introduction* | Bridges continuous differential geometry & forms to triangle meshes, Laplacians, and curvature. |
| **Probability & Monte Carlo** | Joseph K. Blitzstein & Jessica Hwang — *Introduction to Probability* + Art B. Owen — *Monte Carlo theory, methods and examples* | Conditional expectation, variance reduction, importance sampling, Quasi-Monte Carlo (Sobol/Halton). |
| **Numerical Linear Algebra & Floating-Point** | Lloyd N. Trefethen & David Bau — *Numerical Linear Algebra* + David Goldberg — *What Every Computer Scientist Should Know About Floating-Point Arithmetic* | Conditioning, stability, QR, SVD, Krylov methods, IEEE-754 ULP error analysis. |
| **Fourier & Sampling Theory** | Elias M. Stein & Rami Shakarchi — *Fourier Analysis: An Introduction* (Ch. 1–5) | Fourier series/transforms, convolution, Nyquist-Shannon sampling, aliasing. |

## Optional / Deepening
- **Michael Spivak — *Calculus on Manifolds***: Now properly gated *after* Real Analysis + Linear Algebra.
- **Stephen Boyd & Lieven Vandenberghe — *Convex Optimization*** / **Nocedal & Wright — *Numerical Optimization***: For inverse kinematics, mesh parameterization, and differentiable rendering.
- **Boyce, DiPrima & Meade — *Elementary Differential Equations***: For physics simulation / integrators.

## Engineering Milestone
1. **Monte Carlo Integrator:** Build a C++/Python benchmark comparing uniform sampling, importance sampling, Multiple Importance Sampling (MIS, balance heuristic), and Sobol QMC on discontinuous 2D test integrands.
2. **Numerical Stability Lab:** Demonstrate catastrophic cancellation and reversed-Z vs. standard-Z depth buffer precision in IEEE-754 `float32`.
