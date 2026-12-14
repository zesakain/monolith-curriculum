# Prerequisite Map (Divisions A–S)

This map defines **strict prerequisites**, **helpful background**, and **parallel tracks** across all 19 mathematical divisions.

```mermaid
flowchart TD
    A["A: Elementary Mathematics"] --> B["B: Elementary Algebra"]
    A --> C["C: Geometry & Trigonometry"]
    B --> C
    B --> D["D: Mathematical Reasoning & Proof"]
    B --> E["E: Precalculus"]
    C --> E
    D --> E

    E --> F["F: Single-Variable Calculus"]
    D --> F
    E --> G["G: Linear Algebra"]
    D --> G
    D --> I["I: Discrete Mathematics"]
    I --> J["J: Number Theory"]

    F --> H["H: Multivariable & Vector Calculus"]
    G --> H
    F --> K["K: Real Analysis"]
    D --> K
    F --> L["L: Differential Equations"]
    G --> L

    G --> M["M: Numerical Mathematics"]
    H --> M
    L --> M
    F --> N["N: Probability & Statistics"]
    I --> N

    K --> O["O: Measure Theory & Adv. Prob"]
    N --> O
    G --> P["P: Optimization"]
    H --> P
    K --> P

    H --> Q["Q: Fourier Analysis"]
    K --> Q
    G --> R["R: Differential Geometry"]
    H --> R
    K --> R
    C --> S["S: Projective & Comp. Geometry"]
    G --> S
    I --> S
```

## Dependency Classification Table

| Division | Strict Prerequisites | Helpful Background | Parallel Options |
|---|---|---|---|
| **A. Elementary Mathematics** | None | — | — |
| **B. Elementary Algebra** | A | Informal D | — |
| **C. Geometry & Trigonometry** | A, B (linear equations) | — | B (later chapters) |
| **D. Mathematical Reasoning & Proof** | A, B | C | C |
| **E. Precalculus** | B, C, D | — | — |
| **F. Single-Variable Calculus** | D, E | — | G, I |
| **G. Linear Algebra** | D, E | — | F, I |
| **H. Multivariable Calculus** | F, G | — | K, L |
| **I. Discrete Mathematics** | D | E | F, G |
| **J. Number Theory** | D, I | — | F, G |
| **K. Real Analysis** | D, F | G | H, L |
| **L. Differential Equations** | F, G | H | H, K |
| **M. Numerical Mathematics** | G, H, L | — | N, P |
| **N. Probability & Statistics** | F, I | H | M, L |
| **O. Measure Theory & Adv. Prob** | K, N | — | P, Q, R |
| **P. Optimization** | G, H, K | M | N, O |
| **Q. Fourier Analysis** | H, K | — | P, R |
| **R. Differential Geometry** | G, H, K | L | Q, S |
| **S. Projective & Comp. Geometry** | C, G, I | H, P | Q, R |
