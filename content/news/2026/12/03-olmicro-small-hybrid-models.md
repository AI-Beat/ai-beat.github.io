---
title: "Five Models, 1707 Checkpoints, No Excuses"
date: 2026-12-03T06:11:00Z
draft: false
slug: olmicro-small-hybrid-models
categories: [open-source]
tags: [open-source, small-models, architecture, training]
params:
  author: AI Beat Desk
  summary: >-
    Ai2 released Olmicro on November 30: five fully open base models from 275M
    to 2.7B, all with a hybrid DeltaNet-attention architecture, 64K context, and
    1,707 intermediate checkpoints. The release is a template for what
    "fully open" can look like when a lab actually means it.
---

There's a spectrum of what "open" means in AI. At the low end, you get weights with a commercial-use license and a vague promise not to misuse them. At the high end you get everything — data, code, checkpoints, evaluation scripts — in enough detail that someone else could reproduce the run from scratch. Ai2 landed firmly at the high end with [Olmicro](https://huggingface.co/blog/allenai/olmicro), released November 30.

The release is five base language models: 275M, 450M, 810M, 1.4B, and 2.7B parameters. All five come with weights, 1,707 intermediate checkpoints across the full training run, the training data under ODC-BY, the code under Apache 2.0, evaluation results, and a technical report. For anyone who wants to study training dynamics at modest scale — when does in-context learning emerge, how do loss curves differ between architectures, how does mid-training data mix affect downstream benchmarks — this is a usable dataset, not just a model to call.

## Hybrid architecture, 64K context, cheap memory

The architecture is the more technically interesting part. Each Olmicro model is a hybrid: roughly 80% [Gated DeltaNet](https://arxiv.org/abs/2501.00656) recurrent layers interleaved with 20% standard full-attention layers (a 4:1 ratio). There are no positional encodings; Ai2 argues this simplifies extending context length later and avoids the entanglement between position and sequence length that RoPE introduces.

The payoff is memory efficiency at long context. A 2.7B Olmicro model holding a 64K context uses an estimated 1.55 GiB of memory. For comparison, Llama 3.2 3B needs about 7.5 GiB at the same window, and even the smaller SmolLM3 3B needs around 4.5 GiB. That gap matters for running inference on a laptop or a single A10 node.

On benchmarks, the 2.7B model scored 56.5 on Ai2's OlmoBaseEval, close to SmolLM3 3B's 56.7, while training on about half the token budget (5.27T vs. 11.2T). That efficiency claim is what Ai2 emphasizes. Where Olmicro trails — Qwen3.5, Gemma 4, and Granite 4.0 H all beat it at 32K+ context tasks — Ai2 is upfront that those models had more math and code-focused training data.

The RL numbers are worth noting separately. Starting from an Olmicro 2.7B base checkpoint, Ai2 ran a reinforcement learning experiment and watched MATH-500 accuracy climb from 37.4% to 77.3%, and AIME 2026 pass@1 from 1.5% to 14.5%, within 400 training steps. That's not a released instruction-tuned model; it's a demonstration that the base checkpoints train well, which matters for anyone planning to fine-tune.

## "Beyond the Model"

Ai2 is calling this the first release in a series they're labeling "Beyond the Model." The framing is explicit: the value isn't just the final weights, it's the full artifact — data, code, intermediate state — that lets other researchers study *how* a model came to be rather than just what it can do. That's a reasonable position to staked out, and one that distinguishes Ai2 from labs that treat "fully open" as a marketing claim while keeping training pipelines proprietary.

The obvious limitation is that these are base models aimed at research. If you want an instruction-tuned small model you can drop into production, something like Qwen3.5-1.7B-Instruct is a more direct option. But if you're studying hybrid architectures, running ablations, or teaching a seminar on LLM training, having 1,707 checkpoints plus matching training data is genuinely useful infrastructure that's been missing at this scale.
