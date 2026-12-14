# 8. Technical Assumptions & Misconceptions Verified

Several explicit notes and structural assumptions in the original Master Book Registry do not hold up under technical verification.

## 8.1 Assumption: "Gallium3D is a core documentation requirement for Mesa Vulkan drivers (RADV / ANV)."
- **Verdict:** **FACTUALLY INCORRECT.**
- **Verification:** In Mesa:
  - **Gallium3D** is Mesa's state-tracker and driver framework for **OpenGL** (and legacy D3D9/VA-API), used by drivers such as `radeonsi`, `iris`, `nouveau`, `llvmpipe`, and `zink` (GL-over-Vulkan).
  - Mesa's hardware **Vulkan drivers** — **`RADV`** (AMD), **`ANV`** (Intel), **`NVK`** (NVIDIA), and **`Turnip`** (Qualcomm Adreno) — **do NOT use Gallium3D**. They implement the Vulkan ICD interface directly, compile SPIR-V to **NIR** (New Intermediate Representation) and hardware-specific backends (**ACO** / LLVM for AMD, **Brw** for Intel, **NAK** for NVIDIA), and communicate directly with the Linux kernel via **DRM/libdrm** ioctls.
  - *(Exception: `lavapipe` wraps `llvmpipe` via Gallium, but that is a software CPU rasterizer, not a hardware GPU driver.)*
- **Action:** Remove Gallium3D as a Vulkan driver prerequisite; demote to an optional OpenGL/legacy architecture note.

## 8.2 Assumption: "Vulkan Programming Guide (Sellers & Kessenich) and Vulkan Cookbook (Lapinski) are primary Vulkan references."
- **Verdict:** **OUTDATED (2016–2017 Era).**
- **Verification:** Both books target **Vulkan 1.0** (pre-2018), teaching `VkRenderPass` + `VkFramebuffer` boilerplate, legacy `vkCmdPipelineBarrier`, static descriptor pools, and manual subpass dependencies. Modern Vulkan (**1.3 / 1.4**) centers on:
  - `VK_KHR_dynamic_rendering` (no render pass/framebuffer objects)
  - `VK_KHR_synchronization2`
  - **Buffer Device Address (BDA)** (`VK_KHR_buffer_device_address`)
  - **Descriptor Indexing / Bindless** (`VK_EXT_descriptor_indexing`)
  - **Shader Objects** / Mesh Shaders (`VK_EXT_mesh_shader`)
- **Action:** Replace Sellers & Lapinski with the official **Vulkan Guide** (`docs.vulkan.org/guide`), **vkguide.dev** (Vulkan 1.3), **Kosarevsky & Latypov** (*3D Graphics Rendering Cookbook*), and the **Khronos Vulkan Samples**.

## 8.3 Assumption: "CUDA books translate directly to Vulkan Compute & Mesa."
- **Verdict:** **PARTIALLY TRUE (Mental Model Only).**
- **Verification:** *Programming Massively Parallel Processors* (Kirk & Hwu) is genuinely valuable for understanding SIMT execution, warp divergence, coalesced global memory access, shared memory bank conflicts, and occupancy. However, CUDA hides explicit memory barriers, descriptor sets, image layouts, and non-NVIDIA hardware differences (e.g., AMD RDNA Wave32/Wave64 scalar vs. vector register files).
- **Action:** Keep *PMPP* (4th ed.) for parallel architecture principles; drop *The CUDA Handbook* and *Professional CUDA C Programming* to avoid NVIDIA-specific API lock-in.

## 8.4 Assumption: "John Vince's *Mathematics for Computer Graphics* (7th ed., 2025) is an integration reference."
- **Verdict:** **OVERSTATED.**
- **Verification:** Vince's textbook is a clear, accessible **undergraduate survey** covering algebra, matrices, quaternions, and basic calculus/Fourier concepts. It is a helpful *on-ramp*, not a rigorous integration text for Physically Based Rendering, differential geometry, or numerical linear algebra.

## 8.5 Assumption: "C++11-era books (Meyers 2014, Stroustrup 2013) are sufficient for modern graphics engines."
- **Verdict:** **OUTDATED.**
- **Verification:** Modern C++ graphics engines and Vulkan wrappers heavily leverage **C++20/23** (`std::span`, `concepts`, `constexpr` math, `std::format`, `std::expected`, designated initializers). Keep *A Tour of C++ (3rd ed., C++20)* and *cppreference* alongside *Effective Modern C++* (for move semantics/perfect forwarding fundamentals).
