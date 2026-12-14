# Mathematics Prerequisite Dependency Graph

This Directed Acyclic Graph (DAG) defines the **strict logical dependencies** across all 19 mathematical subjects (Parts A–S). A subject must not be started until all incoming prerequisite edges are satisfied.

```mermaid
flowchart TD
    A["Part A: Elementary Mathematics"] --> B["Part B: Mathematical Reasoning"]
    A --> C["Part C: Geometry & Trigonometry"]
    B --> D["Part D: Precalculus"]
    C --> D

    D --> E["Part E: Calculus I"]
    B --> E
    E --> F["Part F: Calculus II"]

    D --> G["Part G: Linear Algebra"]
    B --> G

    B --> I["Part I: Discrete Mathematics"]
    I --> J["Part J: Number Theory"]

    F --> H["Part H: Multivariable Calculus"]
    G --> H

    F --> K["Part K: Real Analysis"]
    B --> K

    F --> L["Part L: Differential Equations"]
    G --> L

    G --> M["Part M: Numerical Analysis"]
    H --> M
    L --> M

    F --> N["Part N: Probability & Statistics"]
    I --> N

    K --> O["Part O: Measure Theory & Adv. Probability"]
    N --> O

    H --> P["Part P: Optimization"]
    G --> P
    K --> P

    K --> Q["Part Q: Fourier Analysis"]
    H --> Q

    H --> R["Part R: Differential Geometry"]
    G --> R
    K --> R

    C --> S["Part S: Projective & Computational Geometry"]
    G --> S
    I --> S
```

---

## Explicit Prerequisite Matrix

| Part | Subject | Hard Prerequisites | Recommended Co-Requisites / Enrichment |
|---|---|---|---|
| **A** | Elementary Mathematics | None (Arithmetic) | — |
| **B** | Mathematical Reasoning | A | — |
| **C** | Geometry & Trigonometry | A | B (for Euclidean proof style) |
| **D** | Precalculus | B, C | — |
| **E** | Calculus I | B, D | — |
| **F** | Calculus II | E | — |
| **G** | Linear Algebra | B, D | E (helpful for inner product analogies) |
| **H** | Multivariable Calculus | F, G | — |
| **I** | Discrete Mathematics | B | D |
| **J** | Number Theory | B, I | — |
| **K** | Real Analysis | B, F | G |
| **L** | Differential Equations | F, G | H |
| **M** | Numerical Analysis | G, H, L | — |
| **N** | Probability & Statistics | F, I | H (for joint continuous densities) |
| **O** | Measure Theory & Adv. Prob | K, N | — |
| **P** | Optimization | G, H, K | M (for numerical convergence rates) |
| **Q** | Fourier Analysis | H, K | — |
| **R** | Differential Geometry | G, H, K | L (for geodesics ODEs) |
| **S** | Projective & Comp. Geometry | C, G, I | H, P (for multi-view/nonlinear fitting) |
