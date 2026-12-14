# 3. Subjects Introduced Too Early & Dependency Errors

The original curriculum is structured as a **linear taxonomy** (All Math $\rightarrow$ All Computation $\rightarrow$ All Languages/Compilers $\rightarrow$ All OS $\rightarrow$ All Graphics $\rightarrow$ All GPU/Vulkan/Mesa). This creates both **premature introductions** and **broken dependencies**.

## 3.1 Specific Ordering Failures

| Subject / Book | Original Placement | Why It Is Premature / Misplaced | Correct Placement |
|---|---|---|---|
| **Trefethen & Bau (*Numerical Linear Algebra*)** | Part I.C (Intro Linear Algebra) | Assumes solid linear algebra (SVD, QR, eigenvalues), multivariable calculus, and numerical stability concepts. Placing it beside Strang's intro book traps beginners. | **Phase 1: Numerical Methods**, *after* Strang/Axler and Multivariable Calculus. |
| **Spivak (*Calculus on Manifolds*)** | Part I.D (Multivariable Calculus) | Notoriously terse; assumes $\mathbb{R}^n$ topology, linear algebra (dual spaces, determinants as alternating forms), and real analysis maturity. | **Phase 1: Advanced Math**, *after* Real Analysis + Linear Algebra. |
| **Arora & Barak (*Computational Complexity*)** | Part II.A (Before C, Digital Logic, & Algorithms) | Graduate complexity theory placed before the student has even learned Data Structures & Algorithms (buried in Part IX!). | Removed from core; optional **Theory Track** *after* Algorithms. |
| **CLRS / Sedgewick / Slotin (*Algorithms*)** | Part IX ("Referensi Tambahan") | Compilers (Part III.D), OS (Part IV), and Graphics BVHs/rasterization (Part V) *cannot* be implemented without graph algorithms, trees, hashing, and cache-aware data structures. | **Phase 2: Core CS**, *before* Compilers, OS, and Graphics. |
| **CS:APP (*Bryant & O'Hallaron*)** | Scattered across III.A, IV, VIII | Listed three times, yet it is the foundational bridge *between* Digital Architecture (Part II.C) and C/OS/Systems (Parts III–IV). | **Phase 2: Systems Bridge** (single canonical placement). |
| **Hartley & Zisserman (*Multiple View Geometry*)** | Part I.L (Math Foundations) | Assumes projective geometry, SVD/numerical optimization (Levenberg-Marquardt), and camera models; it is a **Computer Vision** textbook, not a math prerequisite for general graphics. | **Optional Specialization** (Vision / Photogrammetry), *after* Linear Algebra & Numerical Optimization. |
| **GPU Gems 1–3 (2004–2007)** | Part VI (Core GPU Architecture) | These are mid-2000s DirectX 9 / OpenGL 2 shader trick collections, *not* modern GPU compute/hardware architecture texts. | **Deprecated / Historical Reference**; replace with *Ray Tracing Gems* + *A Trip Through the Graphics Pipeline*. |

## 3.2 The "Sequential Waterfall" Fallacy
Reading Parts I through IV (over 60 textbooks) before writing a single line of graphics code guarantees burnout. Many mathematical topics (e.g., differential forms, convex optimization, Fourier analysis) make **far more sense** when motivated by concrete graphics problems (e.g., BRDF integration, inverse kinematics, texture anti-aliasing).

**Fix:** Replace the linear list with a **Spiral / Dependency DAG** (see [Revised Architecture](../curriculum/architecture.md)), allowing a learner to build a minimal software rasterizer and ray tracer *early* once basic Linear Algebra + Calculus + C/C++ are complete, then loop back to deeper analysis, compilers, Vulkan, and Mesa.
