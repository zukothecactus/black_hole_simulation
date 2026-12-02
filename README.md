# 3D Kerr Black Hole Relativistic Raytracer

![C++](https://img.shields.io/badge/C%2B%2B-17-00599C?logo=cplusplus&logoColor=white)
![OpenGL](https://img.shields.io/badge/OpenGL-4.3%2B_Compute-5586A4?logo=opengl&logoColor=white)
![GLSL](https://img.shields.io/badge/GLSL-430_core-orange)
![SymPy](https://img.shields.io/badge/SymPy-Symbolic_CSE-3B5526?logo=sympy&logoColor=white)
![License](https://img.shields.io/badge/license-MIT-green)

> **A real-time, GPU-accelerated relativistic raytracer simulating photon geodesics in Kerr–Schild spacetime — combining symbolic Christoffel tensor code generation (SymPy) with adaptive RK4 integration in GLSL compute shaders.**

---

![Initial view of the black hole](Initial%20position%201.png)

*Real-time raytraced render of a rotating Kerr black hole with a volumetric accretion disk, exhibiting gravitational lensing, Einstein ring distortion, and relativistic Doppler beaming.*

---

## Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [Key Physics & Engineering Features](#2-key-physics--engineering-features)
3. [Visual Demonstrations](#3-visual-demonstrations)
4. [Architecture & Rendering Pipeline](#4-architecture--rendering-pipeline)
5. [Mathematical Formulation](#5-mathematical-formulation)
6. [Getting Started & Build Guide](#6-getting-started--build-guide)
7. [Controls](#7-controls)
8. [Project Structure](#8-project-structure)

---

## 1. Executive Summary

**3D Kerr Black Hole Relativistic Raytracer** is a high-performance graphics and computational physics engine written in C++ and OpenGL 4.3+. Rather than approximating gravitational lensing via thin-lens screen-space shaders, the engine integrates exact null geodesics backward from the observer's camera through curved four-dimensional spacetime governed by the **Kerr–Schild metric**.

To achieve interactive frame rates without sacrificing mathematical fidelity, the workload is split across an offline symbolic stage and an online GPU compute stage:

1. **Offline Symbolic Code Generation (`kerr_generator.py`):** Uses **SymPy** to symbolically derive the Kerr–Schild metric tensor (`g_μν`), invert it, compute all Christoffel symbols of the second kind (`Γ^λ_μν`), and emit Common Subexpression Eliminated (CSE) GLSL functions.
2. **Real-Time GPU Ray Integration (`raytrace.comp`):** Dispatches one compute shader thread per pixel, advancing photon trajectories via a **4th-order Runge–Kutta (RK4)** integrator with adaptive step-size control near the event horizon and volumetric radiative transfer across the accretion disk.

---

## 2. Key Physics & Engineering Features

- **Exact Kerr–Schild Spacetime Metric** — Models frame-dragging (Lense–Thirring effect) and ergosphere geometry around a rotating black hole without coordinate singularities at the event horizon.
- **Automated Symbolic Tensor Code-Gen (`SymPy` → `GLSL`)** — Derives exact analytical geodesic acceleration equations in Python and applies Common Subexpression Elimination (CSE) to minimize register pressure and floating-point operations per shader step.
- **Adaptive RK4 Null-Geodesic Integrator** — Dynamically scales integration step sizes (`Δλ`) based on radial proximity to the event horizon and vertical distance to the equatorial accretion plane, preserving trajectory accuracy in high-curvature regions while accelerating empty-space traversal.
- **Volumetric Accretion Disk Radiative Transfer** — Models an optically thin plasma disk with a Gaussian vertical density profile and smooth inner/outer radial falloff bounds.
- **Relativistic Doppler Shift & Asymmetric Beaming** — Computes frequency shift factor `g = ν_obs / ν_em` from the inner product of the photon four-momentum `k^μ` and local Keplerian plasma four-velocity `u^μ`, producing physically accurate blueshift/redshift and `I_obs ∝ g⁴` relativistic beaming.
- **Zero-Overhead Compute-to-Quad Pipeline** — Renders directly into a `GL_RGBA32F` floating-point image texture via `glDispatchCompute`, synchronized with `glMemoryBarrier(GL_SHADER_IMAGE_ACCESS_BARRIER_BIT)` before full-screen quad rasterization.

---

## 3. Visual Demonstrations

### 3.1 Relativistic Beaming & Gravitational Lensing

![Relativistic beaming and curvature](Curviture%20example%201.png)

*Primary and secondary lensed images of the accretion disk. Plasma orbiting toward the observer exhibits strong blueshift and intensity amplification, while receding plasma is redshifted and dimmed.*

### 3.2 Spacetime Coordinate Grid Distortion

![Spacetime grid distortion](Curviture%20example%202.png)

*Background celestial sphere grid illustrating severe light deflection and frame-dragging distortion in the strong-field regime near the photon sphere.*

### 3.3 Off-Equatorial Orbital Perspective

![Alternative angle of the black hole](Curviture%20example%203.png)

*Elevated observer inclination revealing the warped underside of the far accretion disk bent over the shadow of the event horizon.*

---

## 4. Architecture & Rendering Pipeline

```
┌──────────────────────────────────────────────────────────────────────┐
│  OFFLINE SYMBOLIC STAGE (Python / SymPy)                             │
│                                                                      │
│  kerr_generator.py                                                   │
│   ├── Construct Kerr-Schild metric tensor g_μν & inverse g^μν        │
│   ├── Derive Christoffel symbols Γ^λ_μν = ½ g^λσ (∂_μ g_σν + ...)   │
│   └── Apply SymPy CSE optimization ──► Emit optimized GLSL snippet   │
└──────────────────────────────────────────────────────────────────────┘
                                   │ (embedded into raytrace.comp)
                                   ▼
┌──────────────────────────────────────────────────────────────────────┐
│  ONLINE REAL-TIME STAGE (C++17 / OpenGL 4.3+)                        │
│                                                                      │
│  1. Initialization (Engine.cpp, BlackHole.cpp)                       │
│     └── Create GLFW context, load GLAD, allocate GL_RGBA32F texture  │
│                                                                      │
│  2. Compute Dispatch (Main.cpp ──► raytrace.comp)                    │
│     ├── Upload camera basis uniforms (pos, front, up, right)         │
│     ├── Dispatch 2D workgroups across viewport resolution            │
│     └── Per-thread loop:                                             │
│          ├── Initialize null 4-momentum k^μ from screen UV           │
│          ├── Integrate geodesic via adaptive RK4                     │
│          ├── Accumulate volumetric disk emission + Doppler shift     │
│          └── Terminate on event horizon capture or skybox escape     │
│                                                                      │
│  3. Synchronization & Rasterization                                  │
│     ├── glMemoryBarrier(GL_SHADER_IMAGE_ACCESS_BARRIER_BIT)          │
│     └── Sample output texture onto full-screen quad (default.frag)   │
└──────────────────────────────────────────────────────────────────────┘
```

---

## 5. Mathematical Formulation

In Kerr–Schild coordinates `(t, x, y, z)`, the spacetime metric is expressed as a linear perturbation of flat Minkowski space `η_μν`:

```
g_μν = η_μν + H · l_μ l_ν
```

where `H` is a scalar function of the black hole mass `M` and spin parameter `a = J / M`, and `l_μ` is a null vector field with respect to both `g_μν` and `η_μν`.

Photon trajectories follow null geodesics parameterized by an affine parameter `λ`:

```
d²x^λ / dλ² + Γ^λ_μν (dx^μ / dλ)(dx^ν / dλ) = 0
```

By reformulating this second-order system into eight coupled first-order ODEs for position `x^μ` and wavevector `k^μ = dx^μ / dλ`, `raytrace.comp` advances each ray using RK4 while evaluating the local relativistic Doppler shift factor `g`:

```
g = (k_μ u^μ)_obs / (k_ν u^ν)_em
```

to transform both emission frequency/color and bolometric intensity (`I_obs = g⁴ · I_em`) along the ray.

---

## 6. Getting Started & Build Guide

### Prerequisites

- **C++ Compiler:** C++17-compatible toolchain (`g++`, `clang++`, or MSVC)
- **Graphics Driver:** GPU and driver supporting **OpenGL 4.3+** (required for `GL_COMPUTE_SHADER` and `imageLoad`/`imageStore`)
- **Libraries:** `GLFW3`, `GLAD`, `GLM`
- **Python (Optional):** Python 3.10+ with `sympy` (only needed to regenerate the geodesic equations)

### Step 1: Clone the Repository

```bash
git clone https://github.com/zukothecactus/Black-Hole-Simulator.git
cd Black-Hole-Simulator
```

*(Update the repository URL above if your GitHub slug differs.)*

### Step 2: (Optional) Regenerate Geodesic Equations

To inspect or modify the symbolic Kerr–Schild derivation and emit fresh CSE-optimized GLSL expressions:

```bash
pip install sympy
python kerr_generator.py
```

### Step 3: Build & Run

#### Linux / macOS (`g++`)

```bash
g++ -std=c++17 -O3 \
    Main.cpp Engine.cpp Camera.cpp BlackHole.cpp \
    shaderClass.cpp VAO.cpp VBO.cpp glad.c \
    -Iinclude -lglfw -ldl -lGL -lpthread \
    -o black_hole_sim

./black_hole_sim
```

#### Windows (MinGW / MSVC)

Ensure `GLFW`, `GLAD`, and `GLM` include/lib paths are configured in your IDE or developer command prompt, link against `glfw3.lib` and `opengl32.lib`, and build in **Release** mode (`-O3` / `/O2`) for optimal host-side frame pacing.

---

## 7. Controls

Navigation is handled via a spherical orbital camera centered on the singularity:

| Input | Action |
|:---|:---|
| **Left Mouse Drag** | Orbit camera pitch and yaw around the black hole |
| **Mouse Scroll Wheel** | Smoothly zoom radial distance in and out |
| **ESC** | Close the simulation window |

---

## 8. Project Structure

```
Black-Hole-Simulator/
├── Main.cpp               # Application entry point, uniform binding, compute dispatch, quad draw
├── Engine.cpp / .h        # GLFW window initialization, OpenGL 4.3+ context & viewport management
├── Camera.cpp / .h        # Spherical orbital camera controller and view-basis calculation
├── BlackHole.cpp / .h     # Singularity physical parameters (mass, spin, position)
├── shaderClass.cpp / .h   # GLSL compute, vertex, and fragment shader compiler & linker
├── VAO.cpp / .h           # Vertex Array Object RAII wrapper
├── VBO.cpp / .h           # Vertex Buffer Object RAII wrapper
├── glad.c                 # OpenGL function pointer loader implementation
├── raytrace.comp          # GLSL 4.30 compute shader: adaptive RK4 geodesics & Doppler disk
├── default.vert           # Full-screen quad vertex shader
├── default.frag           # Post-compute floating-point texture sampling fragment shader
├── kerr_generator.py      # SymPy symbolic derivation & CSE GLSL generator for Christoffel symbols
└── README.md
```
