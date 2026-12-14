# Phase 5: Mesa, NIR & Linux DRM Driver Internals

**Goal:** Transition from Vulkan *application* engineering to **open-source GPU driver and shader compiler engineering** in **Mesa** and **Linux DRM/KMS**—with accurate architectural scope (no Gallium3D confusion for hardware Vulkan drivers).

## Core Curriculum

| Sub-Topic | Primary Resource | Role & Scope |
|---|---|---|
| **Linux Kernel & Driver Basics** | Robert Love — *Linux Kernel Development* + Jonathan Corbet, Alessandro Rubini & Greg Kroah-Hartman — *Linux Device Drivers (LDD3)* (selected Ch.: char/ioctl/mmap/DMA) | Kernel synchronization, slab allocators, `ioctl` dispatch, DMA & scatter-gather lists. |
| **Linux DRM / KMS** | **Linux Kernel DRM Documentation** (`docs.kernel.org/gpu/`) | GEM/TTM memory management, `drm_syncobj`, timeline semaphores, atomic KMS, command submission ioctls. |
| **Mesa & NIR Architecture** | **Mesa Documentation** (`docs.mesa3d.org`) + **NIR Documentation** (`docs.mesa3d.org/nir/`) | NIR SSA IR, algebraic passes (`nir_opt_algebraic`), lowering passes, divergence analysis. |
| **Hardware Vulkan Drivers** | **RADV Source** (`src/amd/vulkan` + `src/amd/compiler` **ACO**) + **ANV Source** (`src/intel/vulkan`) + **NVK** (`src/nouveau/vulkan`) | Direct DRM communication, descriptor set lowering, pipeline compilation, WSI. *(Note: Hardware Vulkan drivers do NOT use Gallium3D.)* |
| **Vendor Hardware ISAs** | **AMD RDNA ISA Reference Guide** + **Intel Xe / Gen PRMs** | SGPR vs. VGPR, `EXEC` mask, Wave32/Wave64, LDS, hardware descriptor formats. |

## Engineering Milestones
1. **Build & Instrument Mesa:** Compile Mesa from source (`meson setup` with `radv`, `anv`, `lavapipe`), run a Vulkan app via `VK_ICD_FILENAMES`, and capture/analyze **NIR** and **ACO** disassembly using `RADV_DEBUG=nir,shaders`.
2. **Minimal DRM/KMS Userspace Program:** Write a C program using `libdrm` to open `/dev/dri/card0`, allocate a dumb buffer via `DRM_IOCTL_MODE_CREATE_DUMB`, `mmap` it, and display a frame via KMS.
3. **First Mesa Contribution / Pass:** Implement or modify a small NIR algebraic/lowering pass or `vk_meta` helper and verify it against **Vulkan CTS** / Piglit / Crucible.
