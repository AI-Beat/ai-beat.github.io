---
title: "AMDA: CUDA Binaries on AMD GPUs, No ROCm Required"
date: 2026-12-16T06:11:00+00:00
draft: false
slug: amda-cuda-on-amd-without-rocm
categories: [open-source]
tags: [hardware, open-source, gpu, rust, cuda, amd]
params:
  author: AI Beat Desk
  summary: >-
    An independent Rust project is taking a fresh approach to AMD GPU compatibility:
    skip ROCm entirely, talk directly to the Linux kernel driver, and provide
    drop-in CUDA shims. Early benchmarks show it running faster than stock ROCm
    on small-to-mid model inference.
---

AMD's hardware case for ML workloads has been strong for a while. The MI300X stacks 192 GB of HBM3, the MI325X pushes memory bandwidth further, and on raw compute-per-dollar the CDNA line is a credible H100/H200 competitor. The software story has been the weak link: ROCm, AMD's answer to CUDA, is a large and complex stack — HIP translation layer, CLR compiler runtime, ROCr runtime — that has historically been difficult to install, prone to version mismatches, and slower than NVIDIA's toolchain at adopting new kernels and primitives.

[AMDA](https://github.com/cleett/amda) is a small indie project that takes a completely different approach. Rather than using the ROCm/HIP stack at all, it talks directly to `/dev/kfd` — the kernel fusion driver that ships with the Linux kernel — using HSA AQL queues and xGMI/PCIe peer-to-peer transfers. On top of that kernel interface, it provides drop-in shared libraries mimicking `libcuda.so`, `libcublas.so`/`libcublasLt.so`, `libnccl.so.2`, and `libnvml.so`. An existing CUDA binary just links against AMDA's shims instead of NVIDIA's.

The binary is 10 MB. For comparison, a minimal ROCm installation for inference is hundreds of megabytes before you count drivers.

The technical depth here is unusual for 39 commits. AMDA includes a pure-Rust native ISA JIT (Tier 0, no LLVM dependency) for fast startup, an LLVM-based path (Tier 1) for optimized kernel execution, a PTX parser, and an `amda-nvcc` wrapper that compiles `.cu` files through Clang to AMDGPU code objects. Supported hardware covers the hardware you'd actually care about: CDNA targets gfx942 and gfx950 (MI300X, MI325X) alongside older gfx908/gfx90a, and RDNA spans RDNA2 through RDNA4 including gfx1150/1151 (Strix Halo) and gfx1200/1201.

Benchmarks from the README — vendor-reported, treat accordingly — show `Qwen2.5-0.5B Q4_0` decode at 1,007 tok/s on MI300X versus 788 on stock ROCm (1.28×), and 20,214 versus 16,111 tok/s prefill. Larger model `Qwen2.5-7B Q4_0` shows 1.12× decode improvement and 1.19× prefill at pp512. BF16 and FP8 GEMMs on MI325X are within about 1% of hipBLASLt. The numbers are consistent enough across configurations that the approach isn't obviously losing to the existing stack.

The natural question is sustainability. ROCm tracks CUDA at the HIP level because that's literally what the project exists to do. AMDA is manually implementing CUDA API surface — every new CUDA operation, every new kernel, needs an equivalent implementation. The README mentions a roadmap with milestones M0–M9 and plans for an open-core/commercial split, which suggests someone is thinking about this as a long-term project rather than a weekend hack. But it's 39 commits with no releases yet.

Still: the kernel-bypass approach is conceptually cleaner than the ROCm translation layer. The HIP → CLR → ROCr path introduces multiple translation steps that add latency and debugging surface. Direct KFD access removes those layers. If you're deploying inference on AMD hardware and want to avoid the ROCm dependency chain entirely, AMDA is the only current option worth watching.

The project appeared on Hacker News yesterday evening and is picking up attention from the AMD ML community. The benchmarks and 10 MB footprint are what landed it there — both are the kind of concrete, surprising numbers that make people go read the README.
