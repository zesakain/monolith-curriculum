# Phase 3: Computer Graphics Theory & Rendering

**Goal:** Master rasterization, physically based rendering, radiometry/colorimetry, and mesh geometry processing by building both a **CPU software rasterizer** and a **Monte Carlo path tracer** *before* touching GPU APIs.

## Core Curriculum

| Sub-Topic | Primary Resource | Role & Scope |
|---|---|---|
| **Graphics Foundations** | Steve Marschner & Peter Shirley — *Fundamentals of Computer Graphics* + Eric Lengyel — *Foundations of Game Engine Development, Vol. 1 & 2* | Viewing transforms, homogeneous clipping, barycentric interpolation, shading, quaternions. |
| **Practical Ray Tracing** | Peter Shirley et al. — *Ray Tracing in One Weekend* (Books 1–3) | Rapid end-to-end C++ path tracer warm-up before *PBRT*. |
| **Physically Based Rendering** | Matt Pharr, Wenzel Jakob & Greg Humphreys — *Physically Based Rendering (4th ed.)* | Radiometry, camera/film, sampling, BVH, microfacet BRDFs (GGX), volume scattering, wave-front architecture. |
| **Light Transport Theory** | Eric Veach — *Robust Monte Carlo Methods for Light Transport Simulation* (Ch. 1–10) | Path integral formulation, operator theory, Multiple Importance Sampling (MIS), bidirectional path tracing. |
| **Real-Time Rendering** | Tomas Akenine-Möller, Eric Haines & Naty Hoffman — *Real-Time Rendering (4th ed.)* | Shadow maps, PBR shading, deferred/clustered lighting, anti-aliasing, global illumination approximations. |
| **Colorimetry & Optics** | Erik Reinhard et al. — *Color Imaging* (or *PBRT* Ch. 5 + Eugene Hecht *Optics* selected chapters) | CIE XYZ, sRGB, ACEScg, spectral rendering, Fresnel equations. |
| **Geometry Processing** | Mario Botsch et al. — *Polygon Mesh Processing* | Half-edge data structures, smoothing, decimation, UV parameterization. |

## Engineering Milestones
1. **CPU Software Rasterizer:** Build a C++20 software rasterizer from scratch outputting PPM/PNG images: model-view-projection, homogeneous clipping, edge-function barycentric rasterization, perspective-correct attribute interpolation, Z-buffer, and tangent-space normal mapping.
2. **Monte Carlo Path Tracer:** Build a BVH-accelerated path tracer supporting GGX microfacet materials, environment map importance sampling, and Veach MIS (balance heuristic).
