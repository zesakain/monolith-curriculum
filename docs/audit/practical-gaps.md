# 6. Missing Practical Implementation & Tooling

The original registry treats Computer Graphics and Systems Engineering almost entirely as a **textbook reading exercise**. In reality, graphics and driver engineering are **craft-heavy disciplines** where reading without building produces an illusion of competence.

## 6.1 Missing Engineering Milestones (The Build Spine)

Every phase must terminate in a concrete, testable software artifact:

1. **Phase 0–1 (Math $\rightarrow$ Code):**
   - Implement a **header-only SIMD math library** in C/C++ (`vec2/3/4`, `mat3/4`, `quat`, `aabb`, `ray`, `frustum`) verified against analytical identities and ULP/epsilon bounds.
   - Implement a **Monte Carlo 1D/2D integrator** demonstrating variance reduction (uniform vs. importance sampling vs. MIS vs. Sobol QMC).
2. **Phase 2 (Systems & Compilers):**
   - Implement a **custom memory allocator** (arena, pool, free-list) and cache-aware BVH / spatial hash benchmark (inspired by Slotin).
   - Build a **minimal SSA IR & dead-code elimination / constant-folding pass** (in C or Python/C++) to internalize dominance frontiers and SSA before reading Mesa's NIR.
3. **Phase 3 (Graphics Theory):**
   - **Software Rasterizer from scratch** (CPU framebuffer, barycentric rasterization, perspective-correct attribute interpolation, depth buffer, back-face culling) — e.g., *tinyrenderer* scope.
   - **CPU Path Tracer** (*Ray Tracing in One Weekend* $\rightarrow$ BVH with SAH $\rightarrow$ Cook-Torrance GGX microfacet BRDF + MIS).
4. **Phase 4 (GPU & Vulkan 1.3+):**
   - **Modern Vulkan Renderer** using `VK_KHR_dynamic_rendering`, `VK_KHR_synchronization2`, **Buffer Device Address (BDA)**, and **bindless descriptors**.
   - **GPU-Driven Pipeline**: Compute shader frustum/occlusion culling $\rightarrow$ `vkCmdDrawIndexedIndirectCount`.
5. **Phase 5 (Mesa, DRM & Driver Internals):**
   - Build **Mesa from source** with Meson/Ninja (`-Dvulkan-drivers=amd,intel,swrast`).
   - Run Vulkan workloads under `lavapipe` (`VK_ICD_FILENAMES`) and `RADV`/`ANV`, capturing and reading **NIR** and **ACO/LLVM** shader dumps (`RADV_DEBUG=nir,shaders`).
   - Write a minimal **Linux DRM/KMS** userspace program (`libdrm` dumb buffer + page flip) to demystify kernel mode setting and GEM/TTM buffer objects.

## 6.2 Missing Industry Tooling & Profilers
The original registry omits the daily diagnostic tools of graphics and driver engineers:
- **Frame & GPU Debuggers:** **RenderDoc**, NVIDIA Nsight Graphics, AMD Radeon GPU Profiler (RGP).
- **CPU/System Profilers:** **Tracy Profiler**, Linux `perf`, `valgrind`, AddressSanitizer / ThreadSanitizer (`-fsanitize=address,thread`).
- **Shader & SPIR-V Tooling:** `glslangValidator` / `dxc`, `spirv-dis`, `spirv-val`, `spirv-opt`, Mesa `shader-db`.
- **Vulkan Validation:** Vulkan Configurator (`vkconfig`), Synchronization Validation, GPU-Assisted Validation.
