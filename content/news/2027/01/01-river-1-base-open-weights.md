---
title: "River-1-Base: A 2.66-Trillion-Parameter Open Model Built by Four People in Sixty Days"
date: 2027-01-01T06:30:00+00:00
draft: false
slug: river-1-base-open-weights
categories: [open-source]
tags: [open-weights, mixture-of-experts, pretraining, long-context]
params:
  author: AI Beat Desk
  summary: >-
    River AI's River-1-Base is an open-weight base model with 2.66T total and
    52.8B active parameters, trained on 15.4T tokens by a four-person team. The
    interesting parts are the architecture choices, the unusually candid
    training-efficiency numbers, and the admission that a quarter of early-layer
    MLP units never woke up.
---

The headline number on [River-1-Base](https://river.ai/river-1-base), announced on December 31, is 2.66 trillion parameters. The more interesting number is the one next to it: 52.8 billion active per token, roughly 50× sparsity. River AI says a team of four built it in about 60 days, and the write-up is detailed enough that the claim is worth taking seriously.

## What's inside

All 62 layers use a sparse latent mixture-of-experts block with 1,536 routed experts (16 active per token) plus two shared experts. Attention alternates three local sliding-window layers with one global layer, and the global layers use what the authors call Projected MLA, a variant of multi-head latent attention. The model supports a native 1M-token context, reached through a curriculum that steps from 16K to 262K to 1M.

Two choices stand out. First, "Engram" conditional memory tables, about 235B parameters' worth, sit at layers 1 and 30. That is a lot of capacity devoted to lookup-style memory rather than compute, which fits the sparsity theme: buy parameters that cost memory, not FLOPs. Second, the residual stream is split into four parallel streams, a less common design that presumably helps at this depth and width. The optimizer stack is equally non-default: Hyperball μP with MuonH and AdamH, and per-head Polar Express orthogonalization.

## The training numbers

The run used 15.42T tokens on 2,304 NVIDIA GB300 GPUs, for about 1.38M GPU-hours. River reports 57.3% sustained MFU and 97.7% median rolling 24-hour goodput, on a custom Rust and CUDA stack, and estimates roughly $7.5M all-in at an example market rate. Those figures are self-reported and the rate is illustrative, but goodput and MFU at that level on a fresh cluster are the kind of detail that's hard to fake and easy for others to sanity-check once people try to reproduce it.

## Benchmarks, with the usual caveat

River compares against DeepSeek-V4-Pro-Base, which it says saw 33T tokens, roughly twice the data. On self-reported base-model numbers River-1 leads on SWE-bench Verified (function-level) at 59.91% versus 44.40%, MATH at 82.18% versus 71.24%, GPQA Diamond at 57.07% versus 51.52%, LongBench-v2 at 256K at 50.50% versus 47.71%, and Aider Polyglot at 50.22% versus 48.44%. It trails on SimpleQA and TriviaQA, which is what you'd expect from a model with fewer tokens seen: factual recall is the capability that scales most directly with data.

Base-model comparisons on code and math benchmarks are sensitive to data mixture, and contamination is always a live question, so treat the margins as a reason to run your own evals rather than a verdict.

## The honest part

The authors note that about 25.5% of SwiGLU units in the first 20 layers remain dormant, despite their efforts at reviving dormant neurons during training. I like that this is in the release. It suggests the early layers of very sparse, very wide models may be wasting a meaningful share of their capacity, and it hands other labs a concrete problem to work on.

## License

The River Open Model License permits commercial use, fine-tuning, distillation, and redistribution, with one quirk: derivative models must include "River" in their name. That's a mild attribution tax, far less restrictive than user-count caps, though it isn't an OSI-style open license, and the naming clause will matter to anyone planning to ship a distilled variant.

The practical caveat is size. At 2.66T parameters, even in low precision this is a multi-node inference job, so most people will meet it through distillations or hosted endpoints. But the release is valuable for the recipe as much as the weights: a small team, a 60-day run, and published efficiency numbers. If those hold up, the bar for who can pretrain a frontier-scale sparse model just dropped again.
