# University Curriculum Benchmark Comparison

To ensure our revised architecture reflects real academic and engineering standards rather than arbitrary preferences, we benchmark the **original registry** against established curricula in **Mathematics**, **Computer Engineering**, and **Computer Graphics**.

---

## 1. Benchmark Institutions & Reference Tracks

| Domain | Reference University Curricula | Core Structure |
|---|---|---|
| **Mathematics** | **MIT Course 18** (Mathematics), **ETH Zurich** (D-MATH) | Single-variable Calculus $\rightarrow$ Linear Algebra (18.06/18.700) & Multivariable Calculus (18.02) $\rightarrow$ Real Analysis (18.100) & Differential Equations (18.03) $\rightarrow$ Probability (18.600) / Numerical Analysis (18.330) / Differential Geometry (18.950). |
| **Computer Engineering & Systems** | **CMU** (15-213, 15-410, 15-411, 15-418), **MIT Course 6** (6.101, 6.191, 6.1810, 6.172) | Discrete Math $\rightarrow$ Data Structures & Algorithms $\rightarrow$ Computer Systems (*CS:APP* / 15-213) & Digital Architecture $\rightarrow$ Operating Systems + Compilers + Parallel Architecture (15-418). |
| **Computer Graphics** | **CMU** (15-462, 15-468), **Stanford** (CS248, CS348B, CS348K), **ETH Zurich** (Computer Graphics & Rendering) | Linear Algebra + Multivariable Calc + C/C++ + Algorithms $\rightarrow$ **Intro Graphics (Rasterizer + Ray Tracer + Mesh Processing)** $\rightarrow$ **Physically Based Rendering (Monte Carlo / Veach / PBRT)** + **Real-Time GPU Rendering & Parallelism**. |

---

## 2. Gap Analysis: Original Registry vs. University Standards

### 2.1 Mathematics Comparison
- **How Universities Do It:**
  - *No university math or graphics track* requires 5 Calculus books, 5 Linear Algebra books, and 7 pre-calculus books.
  - **MIT 18.06** uses **Strang** for applied/computational intuition; **18.700** uses **Axler** or **Hoffman & Kunze** for proof-based algebra—never both simultaneously at the intro level.
  - **Real Analysis (MIT 18.100 / Rudin or Abbott)** is a **mandatory gate** before *Calculus on Manifolds* (Spivak) or Measure-Theoretic Probability.
  - **Number Theory** and **Mathematical Logic (Kleene)** are *electives* for pure math/cryptography, never core prerequisites for applied analysis or graphics.
  - **Differential Geometry of Curves & Surfaces (do Carmo)** is standard for geometry/graphics; **Operations Research** is in Management/IE, not Graphics.

### 2.2 Computer Engineering Comparison
- **How Universities Do It:**
  - **Algorithms & Data Structures** is taught in **Year 1–2** (immediately after intro programming and discrete math), *never* as "Additional References" at the end!
  - **CMU 15-213 (*CS:APP*)** serves as the single canonical bridge between hardware/digital logic and OS/Compilers.
  - **Analog Electronics (Sedra & Smith, Malvino & Bates)** is strictly **Electrical Engineering**, *excluded* from Computer Science and Graphics Engineering tracks (Digital Design like *Harris & Harris* + *Patterson & Hennessy* is the boundary).
  - **Compilers (CMU 15-411 / Stanford CS143)** focuses on SSA, dataflow analysis, and register allocation—not 1980s Dragon Book LR-parser theory alone.

### 2.3 Computer Graphics Comparison
- **How Universities Do It (CMU 15-462/15-468, Stanford CS248/348B/348K, ETH):**
  1. **Immediate Project Grounding:** Students build a **software rasterizer**, a **half-edge mesh editor**, and a **Monte Carlo path tracer** within their *first* graphics course (Marschner & Shirley / *PBRT* / Crane DDG)—they do *not* wait until after reading 60 math/OS books.
  2. **Rendering Theory (CS348B / 15-468):** Directly teaches **Radiometry, Colorimetry, Monte Carlo Integration, Veach's MIS, Microfacet BRDFs, and BVH acceleration**.
  3. **Visual Computing Systems (Stanford CS348K / CMU 15-418):** Connects **GPU hardware pipelines** (*A Trip Through the Graphics Pipeline*, *PMPP*) to **modern graphics APIs (Vulkan/Metal/DX12)** and performance engineering (*Systems Performance*, *Slotin*).

---

## 3. Structural Decisions Driven by This Benchmark

1. **Promote Algorithms & Data Structures** to Phase 2 core (mandatory before OS, Compilers, and Graphics).
2. **Insert Real Analysis & Differential Geometry** into Phase 1 (fixing the broken bridge to *Calculus on Manifolds* and *PBRT*).
3. **Eliminate EE Analog Electronics, Number Theory, Operations Research, and Pure Complexity Theory** from the core path.
4. **Adopt the Spiral / Project-Based Model:** Move from **Math $\rightarrow$ Software Rasterizer/Path Tracer** in Phase 3 *before* tackling **GPU Hardware / Vulkan** (Phase 4) and **Mesa / NIR / Linux DRM** (Phase 5).
