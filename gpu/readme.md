# GPU — What It Is, How It Works & Its Components

---

## What is a GPU?

A **GPU (Graphics Processing Unit)** is a specialized processor designed to handle thousands of small tasks *simultaneously*. Originally built for rendering graphics in games, GPUs are now used heavily in AI, machine learning, video processing, and scientific computing.

> Simple analogy: A **CPU** is like 8 very smart workers. A **GPU** is like 10,000 average workers. For big parallel jobs, 10,000 workers wins every time.

---

## CPU vs GPU — Quick Comparison

| Feature | CPU | GPU |
|---|---|---|
| Cores | 8–64 | Thousands (3,000–16,000+) |
| Designed for | Sequential tasks | Parallel tasks |
| Good at | Complex logic, OS, apps | Math, AI, graphics |
| Memory | RAM (system) | VRAM (dedicated) |

---

## How a GPU Works (Simply)

1. **You send a task** — e.g., train an AI model or render a frame
2. **GPU splits it into thousands of tiny sub-tasks**
3. **All CUDA cores process those sub-tasks at the same time** (in parallel)
4. **Results are combined and sent back**

This is called **parallel processing** — doing many things at once instead of one by one.

---

## Core Components of a GPU

### 1. CUDA Cores (Shader Processors)
- The basic computing units inside a GPU
- Each core handles simple math operations (add, multiply, etc.)
- A modern GPU has **thousands** of these
- More CUDA cores = more work done simultaneously
- *CUDA is NVIDIA's term; AMD calls them "Stream Processors"*

---

### 2. Streaming Multiprocessors (SMs)
- CUDA cores are grouped into clusters called SMs
- Each SM manages a group of ~128 CUDA cores
- SMs handle scheduling — deciding which cores work on what
- Think of an SM as a **team manager** for a group of workers

---

### 3. VRAM (Video RAM)
- Dedicated high-speed memory on the GPU itself
- Stores data the GPU is actively working with (textures, model weights, etc.)
- Much faster than system RAM for GPU tasks
- Common sizes: 8 GB, 16 GB, 24 GB, 80 GB (H100)
- **Running out of VRAM = out-of-memory error in AI training**

---

### 4. Memory Bus
- The highway between VRAM and the GPU cores
- Measured in bits (e.g., 256-bit, 384-bit)
- Wider bus = more data moved per second = faster GPU
- Works together with **memory bandwidth** (GB/s)

---

### 5. Tensor Cores
- Specialized cores added to modern NVIDIA GPUs (Volta and newer)
- Designed specifically for **matrix math** used in AI/ML
- Much faster than CUDA cores for neural network operations
- Example: A100 has 432 Tensor Cores on top of regular CUDA cores

---

### 6. RT Cores (Ray Tracing Cores)
- Specialized for calculating realistic light, shadows, and reflections
- Only relevant for graphics rendering
- Not used in AI/DevOps workloads — can ignore these for ML use

---

### 7. GPU Clock Speed
- How fast the GPU processes instructions (measured in MHz/GHz)
- Two types:
  - **Base clock** — minimum guaranteed speed
  - **Boost clock** — max speed under ideal conditions
- Higher clock = faster processing, but also more heat

---

### 8. TDP (Thermal Design Power)
- How much power (in Watts) the GPU needs
- Also tells you how much heat it generates
- Important for data center planning (cooling, power supply)
- Example: H100 SXM = 700W

---

### 9. NVLink / PCIe (Interconnects)
- How the GPU talks to the CPU and other GPUs
- **PCIe** — standard connection between GPU and motherboard
- **NVLink** — NVIDIA's fast GPU-to-GPU connection (used in multi-GPU servers)
- NVLink is ~10x faster than PCIe for GPU-to-GPU traffic

---

### 10. Driver & CUDA Stack
- Software layer that lets the OS and apps talk to the GPU hardware
- **NVIDIA Driver** — kernel module that controls the GPU
- **CUDA Toolkit** — libraries and tools for writing GPU programs
- **cuDNN / cuBLAS** — optimized math libraries for deep learning

---

## GPU Memory Hierarchy (Fastest → Slowest)

```
Registers         ← fastest, tiny, per-core
L1 Cache          ← per SM, very fast
L2 Cache          ← shared across SMs
VRAM (HBM/GDDR)   ← main GPU memory
System RAM        ← CPU-side, slower
NVMe / Disk       ← slowest
```

Data closer to the cores = faster to access. AI training performance depends heavily on keeping data in VRAM rather than fetching from RAM/disk.

---

## Popular GPU Families (for DevOps / ML)

| GPU | VRAM | Use Case |
|---|---|---|
| RTX 4090 | 24 GB | Developer workstation |
| A10G | 24 GB | AWS inference |
| A100 | 40/80 GB | Training large models |
| H100 | 80 GB | State-of-the-art training |
| T4 | 16 GB | Inference, cost-efficient |
| L4 | 24 GB | Inference, low power |

---

## Summary — One-Line Descriptions

| Component | What it does |
|---|---|
| CUDA Cores | Do the actual math, in parallel |
| Streaming Multiprocessors | Group and manage CUDA cores |
| VRAM | Fast memory for active GPU data |
| Memory Bus | Highway between memory and cores |
| Tensor Cores | Accelerate AI/matrix math |
| RT Cores | Accelerate ray tracing (graphics only) |
| Clock Speed | How fast the GPU ticks |
| TDP | Power & heat budget |
| NVLink / PCIe | How GPUs connect to CPU and each other |
| CUDA Stack | Software that makes it all usable |

---

*Last updated: 2026 | For DevOps & ML Engineering reference*
