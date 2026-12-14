# 1. Topics Included Without Sufficient Justification

A curriculum spanning mathematics to Mesa drivers is already vast. Including entire subfields that do not feed into **rendering mathematics, geometry processing, shader compilation, GPU architecture, or Linux kernel/driver systems** dilutes focus and adds years of dead weight.

## Removed / Downgraded Topics

### 1.1 Number Theory (Part I.F)
- **Original entries:** Burton (*Elementary Number Theory*), Silverman (*A Friendly Introduction to Number Theory*), Hardy & Wright (*An Introduction to the Theory of Numbers*).
- **Audit verdict:** **Unjustified as a standalone track.**
- **Reasoning:** Analytic and classical number theory (modular arithmetic proofs, quadratic reciprocity, Diophantine equations, prime distribution) have almost zero direct application in rendering, Vulkan, or Mesa drivers. The only intersection with graphics is **low-discrepancy sequences (Halton, Sobol, Niederreiter) and hashing/PRNGs** for Monte Carlo sampling—which are covered directly in Monte Carlo methods (Pharr et al. Ch. 7, Owen), not Hardy & Wright.

### 1.2 Mathematical Logic & Advanced Complexity Theory (Part I.E & II.A)
- **Original entries:** Kleene (*Mathematical Logic*), Arora & Barak (*Computational Complexity: A Modern Approach*), Moore & Mertens (*The Nature of Computation*).
- **Audit verdict:** **Unjustified for systems & graphics engineering.**
- **Reasoning:** Kleene's formal proof theory/recursion theory and Arora & Barak's PCP theorem, interactive proofs, and circuit lower bounds belong to a **PhD-level Theoretical Computer Science** track. For compiler theory (parsing, type checking, SSA optimization, register allocation), **Sipser** (automata, CFGs, decidability) and **Pierce** (type systems, optionally) are more than sufficient.

### 1.3 Analog Electronics & Microelectronic Circuits (Part II.B)
- **Original entries:** Horowitz & Hill (*The Art of Electronics*), Malvino & Bates (*Electronic Principles*), Sedra & Smith (*Microelectronic Circuits*).
- **Audit verdict:** **Unjustified.**
- **Reasoning:** BJT/MOSFET small-signal models, op-amp feedback loops, analog filters, and PCB circuit design belong to **Electrical Engineering**, not Computer Graphics or Driver Engineering. Understanding GPU hardware requires **digital logic, synchronous pipelining, memory hierarchies, caches, and SIMT/SIMD execution**—all of which are covered by *Harris & Harris* and *Hennessy & Patterson*.

### 1.4 Operations Research (Part I.J)
- **Original entry:** Hillier & Lieberman (*Introduction to Operations Research*).
- **Audit verdict:** **Unjustified.**
- **Reasoning:** Simplex tableau mechanics for industrial supply chains, queuing theory, and inventory optimization are irrelevant to graphics. Optimization in graphics (inverse kinematics, mesh parameterization, differentiable rendering, shader register allocation/instruction scheduling) uses **numerical/convex optimization** (Nocedal & Wright, Boyd & Vandenberghe) and **graph/combinatorial algorithms**, not Operations Research.

### 1.5 Historical / Philosophical Essays & Obsolete 32-bit Assembly
- **Original entries:**
  - von Neumann (*The Computer and the Brain*) — Historical/neuroscience essay; zero engineering utility.
  - Bartlett (*Programming from the Ground Up*, 2004) & Blum (*Professional Assembly Language*, 2005) — **32-bit IA-32 Linux assembly**. Modern graphics/Mesa development runs on **x86-64 / AArch64** and compiles to **SPIR-V / RDNA / Intel Xe ISAs**. Studying 32-bit `int 0x80` syscalls is counterproductive.
- **Replacement:** Targeted x86-64 ABI & assembly reading via *CS:APP* (Ch. 3) + *Godbolt Compiler Explorer* + AMD RDNA / Intel Xe ISA manuals.

### 1.6 Bytecode Interpreters Without SSA Compiler Context
- **Original entry:** Nystrom (*Crafting Interpreters*).
- **Audit verdict:** **Misaligned.**
- **Reasoning:** While *Crafting Interpreters* is an excellent book for learning tree-walk interpreters and stack-based bytecode VMs, Mesa's shader compiler stack (**NIR**, **ACO**, **LLVM AMDGPU**) is built around **Static Single Assignment (SSA) IR, control-flow graphs, dominance frontiers, and vector/scalar register allocation**. Keep only if used as a warm-up; otherwise replace with SSA-focused compiler engineering.
