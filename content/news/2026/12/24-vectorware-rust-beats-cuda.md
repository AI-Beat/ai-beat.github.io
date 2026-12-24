---
title: "Ordinary Rust, Running on Warps"
date: 2026-12-24T06:06:00+00:00
draft: false
slug: vectorware-rust-beats-cuda
categories: [tools]
tags: [rust, gpu, cuda]
params:
  author: AI Beat Desk
  summary: >-
    VectorWare says CPU-style Rust using std::thread and portable SIMD can run
    on NVIDIA GPUs and, for Smith–Waterman alignment, beat hand-tuned CUDA by
    4–18%. The numbers are self-reported, but the mapping idea is worth
    attention.
---

[VectorWare's post](https://www.vectorware.com/blog/beating-cuda-with-ordinary-rust/), published December 23, makes a claim that sounds like marketing and is more interesting than that: take ordinary Rust written for CPUs, with `std::thread` and portable SIMD, and run it on an NVIDIA GPU. Threads map to warps, and SIMD lanes map to warp lanes. After modest changes, they say a Rust Smith–Waterman library called `hyalite` beats CUDASW++ 4.0, a hand-written CUDA implementation they describe as the fastest GPU version they know of.

## The numbers

On the sequence-alignment benchmark, in GCUPS (billions of cell updates per second):

| GPU | CUDASW++ | hyalite on VectorWare | Delta |
|---|---|---|---|
| GB10 (DGX Spark) | 1,629 | 1,925 | +18% |
| H100 | 4,073 | 4,727 | +16% |
| B200 | 4,325 | 5,009 | +16% |
| L40S | 3,850 | 4,076 | +6% |
| A100 | 1,694 | 1,758 | +4% |

The headline 18% is the best case. The margin shrinks on older and different hardware, and it's within noise of "roughly matches" on the A100. They report using dozens of each GPU model, whereas the CUDASW++ paper used one per model, and say the Rust version draws 6–14% less power on three of the cards.

## The honest caveats

The post is candid about the path there. The unmodified `blake3` crate is *slower* on the GPU (8.1 GB/s) than on the CPU (31.3 GB/s) on a DGX Spark. Switching to portable SIMD got it to 76.8 GB/s, and further work on piece size and memory access reached 103.3 GB/s, about 3.3× the CPU. Likewise, `hyalite` unmodified ran at 0.36 GCUPS on the GPU. So "ordinary Rust" really means ordinary Rust after you restructure it for how warps like to work. That restructuring is the real engineering, and it's not automatic.

Other limits matter. Portable SIMD is still nightly-only, and most libraries use CPU-specific intrinsics instead, so the existing ecosystem doesn't just light up. The benchmarks are the authors' own and haven't been independently reproduced. The post also reports CPU `hyalite` performance inconsistently, at 28.1 GCUPS in one chart and 98 GCUPS for the GB10 CPU in another, without explaining the gap. The Mandelbrot "about 10× faster than CPU" figure comes with no timings.

## Why it's worth watching

CUDA's moat has always been less about the language than about the cost of rewriting. If a single portable-SIMD codebase can land within a few percent of expert CUDA on five GPUs, the interesting question becomes how little non-portable tuning is needed. VectorWare lists automatic translation from CPU SIMD intrinsics to portable SIMD as future work. That would be the step that matters for existing libraries. Until someone else reproduces these results, treat it as a promising, well-documented vendor benchmark, not a verdict on CUDA.
