# Monolith Curriculum: Audit & Revised Architecture

> **Core Mandate:** Intellectual and technical correctness over curriculum aesthetics. Every book, mathematical topic, systems layer, and engineering specification must justify its place in the dependency chain from **foundational mathematics** to **real-time rendering, Vulkan engineering, and Mesa/DRM driver development**.

---

## Executive Summary of the Audit

The original **Master Book Registry (Parts I–IX)** assembled an impressive bibliography of ~105+ books and specifications. However, an adversarial technical audit revealed systemic structural, pedagogical, and factual flaws that would stall a learner for years before writing a single shader or driver pass:

1. **Severe Book Bloat & Redundancy:** Multiple 800–1,000-page textbooks covering identical introductory material (e.g., 5 Calculus books, 5 Linear Algebra books, 4 C books, 3 introductory OS textbooks, 5 overlapping 3D/CG math books).
2. **Misplaced Foundations:** *Algorithms & Data Structures* (CLRS, Sedgewick, Slotin) was relegated to **Part IX (Additional References)** instead of serving as a core prerequisite *before* Compilers, Operating Systems, and Graphics.
3. **Critical Mathematical Gaps:** Missing **Real Analysis** (bridge to measure-theoretic integration and *Calculus on Manifolds*), **Monte Carlo & Measure-Theoretic Light Transport** (Veach, Owen), **Differential Geometry of Curves & Surfaces**, and **Colorimetry / Radiometry**.
4. **Technical & Architectural Misconceptions:**
   - **Gallium3D** was listed as required for modern Mesa Vulkan driver work (`RADV`, `ANV`), whereas Mesa's hardware Vulkan drivers **do not use Gallium3D**—they talk directly to Linux DRM/libdrm and compile via **NIR**.
   - **Vulkan Programming Guide (2016)** is severely outdated (pre-Vulkan 1.2/1.3 dynamic rendering, `synchronization2`, buffer device address, and descriptor indexing).
   - **32-bit x86 Assembly** books (2004–2005) and **C++11-era** books were treated as current without modern C++20/23 or GPU ISA context.
   - **GPU Gems (2004–2007)** were placed as core GPU architecture texts alongside modern SIMT compute.
5. **Missing Practical Implementation Spine:** Zero structured progression of engineering artifacts (math library $\rightarrow$ software rasterizer $\rightarrow$ path tracer $\rightarrow$ SSA shader IR $\rightarrow$ Vulkan 1.3 renderer $\rightarrow$ Mesa/NIR/DRM driver inspection).

---

## Navigation Guide

<div class="grid cards" markdown>

-   **8-Point Curriculum Audit**

    ---

    Systematic critique of unjustified topics, missing prerequisites, ordering bugs, overlooked references, bloat, and factual errors.

    [Start the Audit](audit/index.md)

-   **University Benchmarks**

    ---

    Structural comparison against MIT, Stanford, CMU, and ETH Zurich Mathematics, Computer Engineering, and Graphics tracks.

    [View Benchmarks](benchmarks/university-comparison.md)

-   **Revised Curriculum Architecture**

    ---

    A dependency-driven **Directed Acyclic Graph (DAG)** separating **Mandatory Core** from **Specialization Tracks** across 6 phases.

    [Explore Architecture](curriculum/architecture.md)

-   **Revised Master Registry**

    ---

    The pruned, updated, and tier-classified bibliography with explicit replacements and removal justifications.

    [View Revised Registry](curriculum/master-registry-revised.md)

</div>
