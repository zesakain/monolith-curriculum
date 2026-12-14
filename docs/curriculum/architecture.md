# Revised Curriculum Architecture

The revised curriculum replaces the linear 9-part book dump with a **6-Phase Dependency-Driven DAG (Directed Acyclic Graph)**. Every phase pairs **Primary Texts** (1–2 per topic, no bloat) with **Mandatory Implementation Milestones**.

## Dependency Graph

```mermaid
flowchart TD
    P0["Phase 0: Math Foundations<br/>(Proofs, Calculus, Linear Algebra)"]
    P1["Phase 1: Analysis, Geometry & Numerics<br/>(Real Analysis, DiffGeom, Monte Carlo, Numerical LA)"]
    P2["Phase 2: Systems, Algorithms & Compilers<br/>(CS:APP, C/C++20, Algorithms, OS, SSA Compilers)"]
    P3["Phase 3: Graphics Theory & Rendering<br/>(Software Rasterizer, PBRT, Veach MIS, Colorimetry)"]
    P4["Phase 4: GPU Architecture & Vulkan 1.3+<br/>(SIMT/PMPP, Vulkan Spec, Dynamic Rendering, RGP/RenderDoc)"]
    P5["Phase 5: Mesa, NIR & DRM Drivers<br/>(Linux DRM/KMS, NIR SSA, ACO/RADV, ANV)"]

    P0 --> P1
    P0 --> P2
    P1 --> P3
    P2 --> P3
    P2 --> P4
    P3 --> P4
    P4 --> P5
```

## Design Principles

1. **Strict Tiering:**
   - **Core (Mandatory):** Required to progress along the critical path.
   - **Deepening (Optional):** For mathematical rigor or specialized sub-tracks (e.g., *Calculus on Manifolds*, *Convex Optimization*, *Multiple View Geometry*).
   - **Reference Only:** Encyclopedic handbooks (*TAOCP*, *CLRS*, *Golub & Van Loan*, *Real-Time Rendering*) consulted on demand rather than read cover-to-cover.
2. **Parallel Progression:** Once **Phase 0** is complete, **Phase 1** (Advanced Math) and **Phase 2** (Systems & Algorithms) can proceed in parallel.
3. **Artifact-Gated Phases:** You do not graduate from a phase by finishing a book; you graduate by shipping its **engineering milestone**.
4. **No Duplicates, No Dead Weight:** Cross-section duplicates are eliminated; EE analog circuits, classical number theory, operations research, 32-bit x86 assembly, and Gallium3D (for Vulkan) are removed.
