# Phase 4: GPU Architecture & Modern Vulkan Engineering

**Goal:** Bridge rendering theory to real GPU hardware execution (SIMT, wavefronts, memory hierarchies, tile-based vs. immediate-mode) and master **modern Vulkan (1.3 / 1.4)** without 2016-era boilerplate.

## Core Curriculum

| Sub-Topic | Primary Resource | Role & Scope |
|---|---|---|
| **GPU Hardware Pipeline** | Fabian "ryg" Giesen — *A Trip Through the Graphics Pipeline* | Command processors, vertex fetch, primitive assembly, rasterizer, early-Z, ROPs. |
| **SIMT & Parallel Compute** | David B. Kirk, Wen-mei W. Hwu & Izzat El Hajj — *Programming Massively Parallel Processors (4th ed.)* | Warps/wavefronts, divergence, coalesced memory, shared memory bank conflicts, occupancy. |
| **Modern Ray Tracing & GPU** | Eric Haines & Tomas Akenine-Möller (Eds.) — *Ray Tracing Gems I & II* | Modern GPU ray-tracing pipelines, BVH updates, denoising, precision. (Replaces *GPU Gems 1–3*.) |
| **Vulkan 1.3+ Engineering** | Sergey Kosarevsky & Viktor Latypov — *3D Graphics Rendering Cookbook* + **vkguide.dev (Vulkan 1.3)** + **Official Vulkan Guide** | Dynamic rendering, `synchronization2`, Buffer Device Address (BDA), bindless descriptors, GPU-driven rendering. |
| **Specifications (Mandatory)** | **Vulkan Specification** (esp. Synchronization & **Vulkan Memory Model**) + **SPIR-V Spec** + **GLSL/HLSL Specs** + **Khronos Vulkan Samples** | Authoritative reference for memory scopes, availability/visibility, and shader ABI. |

## Tooling & Diagnostics
- **RenderDoc:** Frame capture, pipeline state inspection, shader debugging.
- **Tracy Profiler:** CPU/GPU frame timing and Vulkan zone instrumentation.
- **AMD RGP / NVIDIA Nsight:** Wavefront occupancy, barrier stalls, LDS/VGPR pressure.
- **Vulkan Configurator (`vkconfig`):** Validation layers + Synchronization Validation.

## Engineering Milestones
1. **Modern Vulkan 1.3 Renderer:** Implement a clean renderer using `VK_KHR_dynamic_rendering`, `VK_KHR_synchronization2`, BDA, and bindless textures—zero `VkRenderPass` or `VkFramebuffer` objects.
2. **GPU-Driven Culling Pipeline:** Compute shader frustum + Hi-Z occlusion culling feeding `vkCmdDrawIndexedIndirectCount`, verified with RenderDoc and synchronization validation.
