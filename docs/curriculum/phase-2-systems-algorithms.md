# Phase 2: Systems, Algorithms & SSA Compilers

**Goal:** Build rock-solid systems engineering, cache-aware algorithm design, modern C/C++20, Linux OS internals, and **SSA-based compiler theory**—forming the mandatory foundation for both high-performance rendering engines and Mesa GPU drivers.

## Core Curriculum

| Sub-Topic | Primary Resource | Role & Scope |
|---|---|---|
| **Digital Logic & Architecture** | David Money Harris & Sarah L. Harris — *Digital Design and Computer Architecture* + Noam Nisan & Shimon Schocken — *The Elements of Computing Systems* | Boolean logic, pipelining, hazards, caches, virtual memory, hardware-to-software stack. |
| **Systems Bridge** | Randal E. Bryant & David R. O'Hallaron — *Computer Systems: A Programmer's Perspective (CS:APP)* | x86-64 ABI, memory hierarchy, linking, processes, virtual memory. (Single canonical placement.) |
| **Algorithms & Modern Hardware** | Thomas H. Cormen et al. — *CLRS* (Core Ch. 1–26) + Sergey Slotin — *Algorithms for Modern Hardware* | Asymptotics, trees, graphs, hashing, plus SIMD, cache-line layout, branch prediction. |
| **Modern C & C++20** | Jens Gustedt — *Modern C* (or K. N. King) + David R. Hanson — *C Interfaces and Implementations* + Bjarne Stroustrup — *A Tour of C++ (3rd ed.)* + Anthony Williams — *C++ Concurrency in Action* | C17/C23 for Linux/Mesa; C++20 (`std::span`, concepts, atomics, memory model) for engines. |
| **Operating Systems & Linux** | Remzi & Andrea Arpaci-Dusseau — *Operating Systems: Three Easy Pieces (OSTEP)* + Michael Kerrisk — *The Linux Programming Interface* + Brendan Gregg — *Systems Performance* | Virtualization, concurrency, `mmap`, `ioctl`, `epoll`, `perf` profiling. |
| **SSA Compiler Theory** | Keith D. Cooper & Linda Torczon — *Engineering a Compiler* + Fabrice Rastello et al. — *SSA-Based Compiler Design* | CFG, dominance frontiers, SSA construction, dataflow analysis, liveness, register allocation. |

## Optional / Deepening
- **Hennessy & Patterson — *Computer Architecture: A Quantitative Approach***: Deep dive into out-of-order execution, cache coherence, and vector processors.
- **Michael Sipser — *Introduction to the Theory of Computation***: Automata & decidability background.

## Engineering Milestones
1. **Cache-Aware Spatial Index:** Implement a cache-aligned BVH (Bounding Volume Hierarchy) with Surface Area Heuristic (SAH) and benchmark AoS vs. SoA traversal using `perf stat`.
2. **Toy SSA Optimizer:** Write a small SSA IR with dominance-frontier $\phi$-insertion, copy propagation, and dead-code elimination—direct prep for reading Mesa's **NIR**.
