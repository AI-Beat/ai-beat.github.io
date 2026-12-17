---
title: "Compressing Agent Logs with a Pruned LM"
date: 2026-12-16T06:11:00+00:00
draft: false
slug: ilogs-llm-lossless-compression
categories: [tools]
tags: [compression, llm, tools, infrastructure, open-source]
params:
  author: AI Beat Desk
  summary: >-
    Voyage AI published ilogs, a lossless compression package that pairs a pruned
    13-layer Qwen3-0.6B with arithmetic coding. It beats paq8px at 26x the speed
    with better compression ratios, using custom Triton kernels and speculative
    decoding to keep the entire pipeline on the GPU.
---

The idea of using language models for lossless compression is elegant and old. Arithmetic coding works by assigning short codes to probable symbols and long codes to improbable ones. If you have a good model for predicting the next token, you get shorter codes for likely text and longer codes for surprises — which is exactly what a well-trained LM provides. Information-theoretically, a perfect predictor gives you optimal compression.

The problem has always been speed. Neural compressors like Bellard's or Yan et al.'s can outperform classical tools, but only if you're willing to wait hours or weeks per gigabyte. That's fine for research benchmarks and nothing else.

Voyage AI's [`ilogs`](https://blog.voyageai.com/2026/12/15/way-faster-lossless-compression-with-llms/) package, published December 15, attacks the speed problem for a specific niche: agent logs. These are the verbose execution traces from multi-step AI pipelines — structured JSON, tool call results, context windows, natural-language reasoning interleaved with machine-formatted output. They compress reasonably well with classical tools, but Voyage's thesis is they compress much better with a model that actually understands them.

The core engineering is a pruned Qwen3-0.6B-Base, trimmed from 28 to 13 layers and fine-tuned on agent logs, system logs, and general web text. That gets the model small enough to run at useful speeds. Several more techniques layer on top:

**Custom Triton kernels** keep the arithmetic coder on the GPU throughout, avoiding the CPU roundtrip that dominates latency in naive implementations. **Speculative unzipping** takes advantage of the fact that agent logs have repetitive structure — command sequences that appear multiple times. The decoder speculatively drafts likely following tokens and verifies them in a single GPU pass. **Mixed-stream compression** routes timestamps, identifiers, and similar fields into an LZMA side stream while the LM focuses on semantic content, where it has the most prediction power. Long repeated spans get handled by reference copying.

Benchmarks, extrapolated from ~1 MB samples to 1 GB: approximately 26x faster than paq8px at 1.4x better compression. At a 10x compression ratio, 138x faster than the fastest neural compressor that reaches that ratio. The main model takes about 19 minutes for compress-plus-decompress per GB on an H100. On an Apple M5 Max it's about 11x slower, still faster than paq8px on the same machine. The package reports that archives made on an H100 unzip bit-identically on the M5 Max — integer-only arithmetic coding means no floating-point nondeterminism across hardware.

There are real limits. The model and token-pair table together cost about 400 MB upfront. That fixed cost makes ilogs impractical for anything where you're compressing small individual files; it's a batch tool for archival. It's also slower than gzip or zstd by a large margin for any use case where compression time matters. And on Loghub system logs (versus agent logs), dedicated log compressors beat it.

The niche is cold storage at scale. If you're an ML ops team archiving months of agent execution traces — something you compress once and hope never to read — the trade of a 20-minute compression job against 1.4x better compression than the best classical tool is real value. At sufficient volume, the storage savings compound.

What's notable technically is how much engineering went into keeping the GPU busy. Arithmetic coding has a reputation for being inherently sequential — each step depends on the previous probability distribution — and implementing it efficiently enough on GPU to justify the LM overhead required solving non-trivial parallelism problems. The custom Triton kernels and the batched 16K-segment approach are the result of actually doing that engineering rather than hoping the GPU handles it.

The [code is on GitHub](https://github.com/voyage-ai/ilogs) under an open-source license. For teams already running Voyage's embedding infrastructure, this slots in naturally; for everyone else, it's worth watching as a case study in what it takes to make LM-based compression practical.
