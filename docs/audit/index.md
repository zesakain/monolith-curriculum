# 8-Point Curriculum Audit Overview

This audit challenges the original **Master Book Registry (Parts I–IX)** without defending prior design choices. Every section is evaluated against a single engineering objective:

> **Target Outcome:** Deep, first-principles mastery of **Mathematics $\rightarrow$ Systems & Compilers $\rightarrow$ Physically Based & Real-Time Computer Graphics $\rightarrow$ Vulkan Engineering $\rightarrow$ Mesa/DRM Driver Internals**.

## Audit Dimensions

| # | Dimension | Core Finding | Severity |
|---|---|---|---|
| 1 | [Unjustified Topics](unjustified-topics.md) | Pure math/EE/theory bloat (Number Theory, Kleene Logic, Analog Circuits, Operations Research, 32-bit x86) with negligible graphics/driver ROI. | High |
| 2 | [Missing Prerequisites](missing-prerequisites.md) | No Real Analysis, Measure-Theoretic Monte Carlo, Differential Geometry, Colorimetry/Radiometry, or IEEE-754 Numerical Robustness. | Critical |
| 3 | [Premature Subjects](premature-subjects.md) | *Trefethen & Bau* in Intro Linear Algebra; *Calculus on Manifolds* without Analysis; *Arora & Barak* before CS basics; Algorithms buried in Part IX. | Critical |
| 4 | [Overlooked References](overlooked-references.md) | Missing Veach (MIS), Owen (Monte Carlo), Crane/Botsch (Geometry), Rudin/Tao (Analysis), *Ray Tracing Gems*, *A Trip Through the Graphics Pipeline*, SSA Compiler texts. | High |
| 5 | [Redundancy & Bloat](redundancy-analysis.md) | ~40%+ of the 105+ entries are overlapping textbooks (5 Calculus, 5 Linear Algebra, 4 C, 6 C++, 3 OS, 5 CG Math) plus cross-part duplicates. | Critical |
| 6 | [Missing Practical Implementation](practical-gaps.md) | Pure reading list with no software rasterizer, path tracer, SSA IR pass, Vulkan 1.3 renderer, Mesa build/NIR dump labs, or profiling tools. | Critical |
| 7 | [Insufficient Theoretical Rigor](rigor-gaps.md) | Missing light-transport integral operator theory, SSA/divergence analysis, formal GPU memory models, and floating-point error analysis. | High |
| 8 | [Technical Assumptions Verified](technical-assumptions.md) | Corrects false claims about Gallium3D in Mesa Vulkan (`RADV`/`ANV`), outdated 2016 Vulkan books, CUDA-to-Vulkan transferability, and sequential reading. | Critical |
