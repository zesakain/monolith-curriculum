# Revised Master Book & Reference Registry

This is the consolidated, de-duplicated, and tier-classified registry resulting from the 8-point audit and university benchmark comparison.

---

## Tier Legend
- **[CORE]** — Mandatory along the critical path.
- **[DEEP]** — Optional specialization / mathematical rigor deepening.
- **[REF]** — Encyclopedic handbook; consult on demand, do not read cover-to-cover.

---

## Phase 0: Mathematical Foundations
- **[CORE]** *Book of Proof* — Richard Hammack
- **[CORE]** *Calculus: Early Transcendentals* — James Stewart *(OR *Calculus* — Michael Spivak for pure-math rigor)*
- **[CORE]** *Introduction to Linear Algebra* — Gilbert Strang
- **[CORE]** *Linear Algebra Done Right* — Sheldon Axler
- **[CORE]** *Div, Grad, Curl, and All That* — H. M. Schey
- **[CORE]** *Vector Calculus, Linear Algebra, and Differential Forms* — John H. Hubbard & Barbara Burke Hubbard
- **[CORE]** *Discrete Mathematics and Its Applications* — Kenneth H. Rosen *(selected chapters)*
- **[DEEP]** *Basic Mathematics* — Serge Lang *(only if pre-calculus review is needed)*
- **[REF]** *Calculus, Vol. 1 & 2* — Tom M. Apostol

## Phase 1: Analysis, Differential Geometry & Numerics
- **[CORE]** *Understanding Analysis* — Stephen Abbott *(or Rudin — Principles of Mathematical Analysis)* **[ADDED]**
- **[CORE]** *Differential Geometry of Curves and Surfaces* — Manfredo P. do Carmo **[ADDED]**
- **[CORE]** *Discrete Differential Geometry: An Applied Introduction* — Keenan Crane **[ADDED]**
- **[CORE]** *Introduction to Probability* — Joseph K. Blitzstein & Jessica Hwang
- **[CORE]** *Monte Carlo theory, methods and examples* — Art B. Owen **[ADDED]**
- **[CORE]** *Numerical Linear Algebra* — Lloyd N. Trefethen & David Bau *(moved from Intro LA)*
- **[CORE]** *What Every Computer Scientist Should Know About Floating-Point Arithmetic* — David Goldberg **[ADDED]**
- **[CORE]** *Fourier Analysis: An Introduction* — Elias M. Stein & Rami Shakarchi
- **[DEEP]** *Calculus on Manifolds* — Michael Spivak *(gated after Real Analysis)*
- **[DEEP]** *Convex Optimization* — Stephen Boyd & Lieven Vandenberghe
- **[DEEP]** *Numerical Optimization* — Jorge Nocedal & Stephen J. Wright
- **[REF]** *Matrix Computations* — Gene H. Golub & Charles F. Van Loan
- **[REF]** *Scientific Computing: An Introductory Survey* — Michael T. Heath

## Phase 2: Systems, Algorithms & SSA Compilers
- **[CORE]** *Digital Design and Computer Architecture* — David Money Harris & Sarah L. Harris
- **[CORE]** *The Elements of Computing Systems* — Noam Nisan & Shimon Schocken
- **[CORE]** *Computer Systems: A Programmer's Perspective* — Randal E. Bryant & David R. O'Hallaron *(single canonical placement)*
- **[CORE]** *Introduction to Algorithms (CLRS)* — Thomas H. Cormen et al. *(promoted from Part IX)*
- **[CORE]** *Algorithms for Modern Hardware* — Sergey Slotin *(promoted from Part IX)*
- **[CORE]** *Modern C* — Jens Gustedt *(or K. N. King)* + *C Interfaces and Implementations* — David R. Hanson
- **[CORE]** *A Tour of C++ (3rd ed., C++20)* — Bjarne Stroustrup + *C++ Concurrency in Action* — Anthony Williams
- **[CORE]** *Operating Systems: Three Easy Pieces* — Remzi & Andrea Arpaci-Dusseau
- **[CORE]** *The Linux Programming Interface* — Michael Kerrisk *(single canonical placement)*
- **[CORE]** *Systems Performance* — Brendan Gregg
- **[CORE]** *Engineering a Compiler* — Keith D. Cooper & Linda Torczon
- **[CORE]** *SSA-Based Compiler Design* — Fabrice Rastello et al. **[ADDED]**
- **[DEEP]** *Computer Architecture: A Quantitative Approach* — John L. Hennessy & David A. Patterson
- **[DEEP]** *C++ Templates: The Complete Guide* — Vandevoorde, Josuttis & Gregor
- **[REF]** *The Art of Computer Programming, Vol. 1–3* — Donald Knuth

## Phase 3: Graphics Theory & Rendering
- **[CORE]** *Fundamentals of Computer Graphics* — Steve Marschner & Peter Shirley
- **[CORE]** *Ray Tracing in One Weekend (Books 1–3)* — Peter Shirley et al. **[ADDED]**
- **[CORE]** *Foundations of Game Engine Development, Vol. 1 & 2* — Eric Lengyel
- **[CORE]** *Physically Based Rendering (4th ed.)* — Matt Pharr, Wenzel Jakob & Greg Humphreys
- **[CORE]** *Robust Monte Carlo Methods for Light Transport Simulation* — Eric Veach (1997 PhD Thesis) **[ADDED]**
- **[CORE]** *Real-Time Rendering (4th ed.)* — Tomas Akenine-Möller, Eric Haines & Naty Hoffman
- **[CORE]** *Polygon Mesh Processing* — Mario Botsch et al. **[ADDED]**
- **[DEEP]** *Color Imaging* — Erik Reinhard et al. / *Optics* — Eugene Hecht (selected chapters) **[ADDED]**

## Phase 4: GPU Architecture & Modern Vulkan
- **[CORE]** *A Trip Through the Graphics Pipeline* — Fabian Giesen **[ADDED]**
- **[CORE]** *Programming Massively Parallel Processors (4th ed.)* — Kirk, Hwu & El Hajj
- **[CORE]** *Ray Tracing Gems I & II* — Eric Haines & Tomas Akenine-Möller (Eds.) **[ADDED]**
- **[CORE]** *3D Graphics Rendering Cookbook* — Sergey Kosarevsky & Viktor Latypov
- **[CORE]** **Vulkan Specification**, **Vulkan Guide**, **vkguide.dev (1.3)**, **SPIR-V Spec**, **Khronos Vulkan Samples**

## Phase 5: Mesa, NIR & Linux DRM Drivers
- **[CORE]** *Linux Kernel Development* — Robert Love *(single canonical placement)*
- **[CORE]** *Linux Device Drivers (LDD3)* — Corbet, Rubini & Kroah-Hartman *(selected chapters)*
- **[CORE]** **Linux Kernel DRM Documentation**, **Mesa Docs**, **NIR Docs**, **RADV / ACO / ANV / NVK Source**
- **[CORE]** **AMD RDNA ISA Reference Guide** & **Intel Xe/Gen PRMs** **[ADDED]**

---

## Summary of Removals from Original Registry
- **Removed (Unjustified):** Number Theory (Burton, Silverman, Hardy & Wright), Mathematical Logic (Kleene), Complexity Theory (Arora & Barak, Moore & Mertens), Analog Electronics (Horowitz & Hill, Malvino & Bates, Sedra & Smith), Operations Research (Hillier & Lieberman), von Neumann (*The Computer and the Brain*), 32-bit x86 Assembly (Bartlett, Blum).
- **Removed (Redundant / Superseded):** Jacobs, Lang & Murrow, Courant & Robbins, Fomin, Stewart Precalculus, Velleman, West, Lay, Hoffman & Kunze, Fitzpatrick, Burden & Faires, Chapra & Canale, Ross, Hogg/McKean/Craig, Smith/Oppenheim/Lyons (DSP), K&R, van der Linden, Stroustrup *TC++PL* & *PPP*, Silberschatz, Tanenbaum OS, Hughes et al., Dunn & Parberry, Van Verth & Bishop, Glassner, *GPU Gems 1–3*, Wilt, Cheng et al., Sellers & Kessenich (2016), Lapinski (2017), Bailey, Nystrom, Gallium3D (from Vulkan driver prerequisites).
