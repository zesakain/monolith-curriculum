# 2. Missing Mathematical & CS Prerequisites

Despite having over 40 math books, the original registry omits several **load-bearing mathematical and physical foundations** required to understand modern computer graphics, physically based rendering, and GPU compilers.

## 2.1 Real Analysis (The Bridge to Rigorous Calculus & Measure Theory)
- **Gap:** The original Part I jumps from *Calculus* (Spivak/Apostol) straight to *Calculus on Manifolds* (Spivak) and *Advanced Calculus* (Fitzpatrick) without an explicit **Real Analysis** foundation (metric spaces, completeness, uniform convergence, $\mathbb{R}^n$ topology, Lebesgue measure/integration).
- **Why it matters:** Without metric-space topology and rigorous $\mathbb{R}^n$ analysis, *Calculus on Manifolds* is nearly unreadable, and **Lebesgue integration / measure theory** is the actual mathematical language of Physically Based Rendering.
- **Required addition:** Stephen Abbott (*Understanding Analysis*) or Walter Rudin (*Principles of Mathematical Analysis*) / Terence Tao (*Analysis I & II*).

## 2.2 Measure-Theoretic Probability & Monte Carlo Theory
- **Gap:** Part I.I includes standard undergraduate probability (Blitzstein, Ross, Hogg/McKean/Craig), which stops at basic distributions and limit theorems. It completely misses **Monte Carlo integration, variance reduction, importance sampling, Multiple Importance Sampling (MIS), and Quasi-Monte Carlo (QMC)** theory.
- **Why it matters:** Kajiya's Rendering Equation is a high-dimensional integral solved via Monte Carlo. Understanding why MIS works, why Russian roulette is unbiased, and how low-discrepancy sequences reduce error requires dedicated Monte Carlo theory.
- **Required addition:** Art B. Owen (*Monte Carlo theory, methods and examples*) and Eric Veach (*Robust Monte Carlo Methods for Light Transport Simulation*, 1997 PhD Thesis).

## 2.3 Differential Geometry of Curves & Surfaces
- **Gap:** Part I.L covers *projective* and *computational* geometry (Voronoi, convex hulls, camera matrices), while Part I.D covers abstract differential forms. Neither covers **classical differential geometry of curves and surfaces** (first/second fundamental forms, Gaussian & mean curvature, principal directions, tangent spaces, geodesics, parametric/NURBS surfaces).
- **Why it matters:** Normal mapping, anisotropic BRDFs (tangent/bitangent frames), curvature-driven shading, subdivision surfaces, and mesh parameterization all depend on surface differential geometry.
- **Required addition:** Manfredo P. do Carmo (*Differential Geometry of Curves and Surfaces*) or Keenan Crane (*Discrete Differential Geometry: An Applied Introduction*).

## 2.4 Radiometry, Photometry, Color Science & Optics
- **Gap:** Computer graphics is applied optical physics and human visual perception, yet there is **no reference** on colorimetry (CIE 1931 XYZ, chromaticity, sRGB/Display P3/ACEScg, spectral vs. tristimulus rendering) or wave/physical optics (Fresnel equations, polarization, thin-film interference, microfacet theory).
- **Required addition:**
  - Erik Reinhard et al. (*Color Imaging: Fundamentals and Applications*) or Mark D. Fairchild (*Color Appearance Models*, selected chapters).
  - Eugene Hecht (*Optics*, selected chapters on electromagnetic wave propagation, Fresnel reflection/refraction).

## 2.5 IEEE-754 Floating-Point Arithmetic & Geometric Robustness
- **Gap:** Graphics shaders and intersection kernels fail silently due to precision loss, catastrophic cancellation, ULP drift, and Z-fighting.
- **Why it matters:** Implementing reversed-Z depth buffers, watertight ray-triangle intersection (Woop et al.), shadow bias elimination, and adaptive geometric predicates requires rigorous floating-point analysis.
- **Required addition:** David Goldberg (*What Every Computer Scientist Should Know About Floating-Point Arithmetic*) + Pharr et al. (*PBRT* Ch. 3.9 Managing Error).

## 2.6 Data Structures & Algorithms (Moved from Part IX!)
- **Gap:** Asymptotic analysis, hash tables, trees, graphs, and spatial acceleration structures (BVH, SAH, kd-trees, octrees) were placed in **Part IX (Additional References)** instead of as a hard prerequisite for Compilers, OS, and Graphics.
