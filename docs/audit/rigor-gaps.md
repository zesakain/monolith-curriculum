# 7. Areas Where Theoretical Rigor Is Insufficient

While the original curriculum over-indexes on introductory textbooks, it paradoxically **lacks rigor** in the exact mathematical and systems theories that govern modern rendering, shader compilers, and GPU synchronization.

## 7.1 Light Transport as Functional Analysis & Measure Theory
- **Current state:** Calculus (Riemann) + undergraduate probability.
- **What is missing:** Kajiya's Rendering Equation is a **Fredholm integral equation of the second kind** on the space of radiance functions over surfaces/directions:

  $$L_o(x, \omega_o) = L_e(x, \omega_o) + \int_{\Omega} f_r(x, \omega_i, \omega_o) L_i(x, \omega_i) |\cos\theta_i| \, d\sigma(\omega_i)$$

- **Why rigor matters:** Understanding Neumann series convergence (why path tracing converges when albedo $< 1$), Dirac delta distributions (perfect specular/mirror BRDFs in measure-theoretic integrals), and Radon-Nikodym derivatives for path-space Jacobian transforms (Veach's path integral) requires **Real Analysis + Measure-Theoretic Probability**.

## 7.2 Shader Compiler Theory: SSA, Uniformity & Divergence
- **Current state:** Dragon Book / Appel / Cooper & Torczon (general-purpose CPU compilers).
- **What is missing:**
  - **SSA Construction & Destruction** (Cytron et al. dominance frontiers, $\phi$-node placement, out-of-SSA coalescing).
  - **SIMT Divergence & Uniformity Analysis:** GPUs execute threads in lockstep warps/wavefronts. Knowing which values are *dynamically uniform* (scalarized to SGPRs on AMD RDNA) vs. *divergent* (VGPRs + `EXEC` mask reconvergence) is the single biggest differentiator of a GPU shader compiler (Mesa **NIR** + **ACO**).

## 7.3 Formal Memory Consistency Models & GPU Synchronization
- **Current state:** Vulkan cookbooks that show *how* to copy-paste a `VkImageMemoryBarrier`.
- **What is missing:** Formal **Memory Consistency Models** (Sequential Consistency, Release-Acquire, Happens-Before, Scopes: subgroup vs. workgroup vs. device, **Vulkan Memory Model**, Availability & Visibility operations). Without this, engineers write subtle data races that pass on one GPU vendor and corrupt memory on another.

## 7.4 Floating-Point Error Analysis & Geometric Predicates
- **Current state:** Buried in general numerical analysis.
- **What is missing:** Rigorous ULP error bounds, catastrophic cancellation in quadratic ray-sphere / ray-triangle intersections, **reversed-Z floating-point depth precision**, and Shewchuk's exact adaptive floating-point predicates for robust computational geometry.
