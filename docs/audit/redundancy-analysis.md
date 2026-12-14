# 5. Redundant Topics & Book Bloat Audit

The original registry lists **over 105 books**—many covering the exact same introductory material 3 to 6 times, plus direct duplicates across sections. No engineer needs to read five 900-page Calculus textbooks or three introductory OS textbooks.

## 5.1 Cross-Section Duplicates
These books appeared multiple times in the original list without clear role separation:
- *Numerical Linear Algebra* (Trefethen & Bau) — listed in **Part I.C** and **Part I.H**.
- *Computer Systems: A Programmer's Perspective* (Bryant & O'Hallaron) — listed in **Part III.A**, **Part IV**, and **Part VIII**.
- *Computer Architecture: A Quantitative Approach* (Hennessy & Patterson) — listed in **Part II.C** and **Part VI**.
- *Linux Kernel Development* (Robert Love) — listed in **Part IV** and **Part VIII**.
- *The Linux Programming Interface* (Michael Kerrisk) — listed in **Part IV** and **Part VIII**.

## 5.2 Intra-Section Redundancy & Consolidation Plan

| Section | Original Count | Redundant Overlap | Consolidated Selection |
|---|---|---|---|
| **I.A Basic Math** | 7 books | Lang, Jacobs, Lang & Murrow, Courant & Robbins, Hammack, Stewart, Fomin. Massive pre-calculus duplication. | **Hammack** (*Book of Proof*) + **Lang** (*Basic Mathematics*, only if needing algebra/trig review). |
| **I.B Calculus** | 5 books | Spivak + Apostol Vol 1 & 2 + Stewart + Vince. Reading both Spivak *and* Apostol Vol 1–2 is redundant. | **Stewart** (computational fluency) **OR** **Spivak** (rigor); Apostol Vol 2 only as reference. |
| **I.C Linear Algebra** | 5 books | Lay duplicates Strang (at lower quality); Hoffman & Kunze duplicates Axler. | **Strang** (geometric/applied) + **Axler** (abstract/proofs). Move Trefethen & Bau to Numerical Analysis. |
| **I.D Multivariable** | 4 books | Hubbard & Hubbard + Spivak + Schey + Fitzpatrick. | **Schey** (quick vector calc intuition) + **Hubbard & Hubbard** (unifies LinAlg + Calc + Forms). Spivak optional. |
| **I.E Discrete Math** | 6 books | Rosen + Concrete Math + Velleman + Kleene + West + Diestel. Two proof books (Hammack + Velleman) and two graph theory books (West + Diestel). | **Rosen** (or *Mathematics for CS* by Lehman/Leighton/Meyer) + **Diestel** (selected chapters). |
| **I.H Numerical Analysis** | 5 books | Burden & Faires + Chapra & Canale + Heath. Three general survey texts. | **Heath** (*Scientific Computing*) + **Trefethen & Bau** (*Numerical Linear Algebra*). |
| **I.I Probability** | 3 books | Blitzstein & Hwang + Ross (both intro probability). | **Blitzstein & Hwang** (primary) + **Owen** (Monte Carlo). |
| **I.K Fourier & DSP** | 4 books | Smith + Oppenheim & Schafer + Lyons. Three EE DSP textbooks. | **Stein & Shakarchi** (*Fourier Analysis*) + **PBRT Ch. 7** (2D sampling/reconstruction). |
| **III.B C Programming** | 4 books | K&R (1988, C89) + King (C99) + van der Linden + Hanson. | **King** (or **Gustedt *Modern C***) + **Hanson** (*C Interfaces and Implementations*). |
| **III.C C++** | 6 books | *TC++PL* + *Tour* + *PPP* + *Effective Modern C++* + *Templates* + *Concurrency*. Three Stroustrup intros! | **A Tour of C++ (3rd ed., C++20)** + **Vandevoorde** (reference) + **Williams** (concurrency). |
| **IV Operating Systems** | 6 books | OSTEP + Silberschatz + Tanenbaum (three intro OS texts!). | **OSTEP** (primary OS) + **Kerrisk** (*TLPI*) + **Love** (kernel concepts) + **Gregg** (performance). |
| **V Graphics Math/Theory** | 9 books | Marschner & Shirley + Hughes + Lengyel (*Math for 3D*) + Dunn & Parberry + Van Verth & Bishop. Three overlapping 3D game math books. | **Marschner & Shirley** + **Lengyel (*FGED Vol 1 & 2*)** + **Real-Time Rendering** + **PBRT**. |
| **VI GPU / CUDA** | 7 books | Kirk/Hwu + Wilt + Cheng/Grossman/McKercher + 3x *GPU Gems*. | **Kirk/Hwu (*PMPP* 4th ed.)** + **Ray Tracing Gems I & II**. |
| **VII Vulkan Books** | 4 books | Sellers & Kessenich (2016, obsolete) + Lapinski (2017, obsolete) + Bailey + Kosarevsky. | **Kosarevsky & Latypov** (*3D Graphics Rendering Cookbook*) + **Vulkan Guide / Spec / vkguide.dev**. |
