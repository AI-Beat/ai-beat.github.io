---
title: "Mistral 5 Is a Nemotron-Shaped Hybrid With a DeltaNet Twist"
date: 2026-12-21T06:12:00+00:00
draft: false
slug: mistral-5-hybrid-architecture
categories: [models]
tags: [models, architecture, open-weights, linear-attention]
params:
  author: AI Beat Desk
  summary: >-
    Sebastian Raschka's teardown of the Mistral 5 previews shows a 422B-A24B
    Flash and 95B-A7B Nano built from Gated DeltaProduct linear attention,
    sparse multi-query attention and a latent MoE, co-pretrained with
    Nemotron's team. Architecturally, the hybrid recipe keeps converging.
---

Sebastian Raschka's [architecture notes on Mistral 5](https://sebastianraschka.com/blog/2026/mistral-5-architecture-notes.html) are worth reading less for what is new than for what is no longer surprising. Mistral released two preview models, Flash (422B total, about 24B active) and Nano (95B total, about 7B active), and both are hybrids: most layers are linear-attention, a minority are sparse softmax attention, and the feed-forward side is a very sparse mixture of experts. Mistral says the models were pre-trained in partnership between its own and Nemotron's pretraining teams, with Mistral handling post-training, and Raschka sees strong similarities to Nemotron 3.5 Super VL.

## The recipe

Flash has 52 decoder blocks, 40 of them Gated DeltaProduct and 12 sparse multi-query attention. Nano has 40 blocks, 32 and 8 respectively. That is roughly a 3:1 ratio of linear to softmax layers, a ratio we've seen in Qwen3-Next and elsewhere.

Gated DeltaProduct is a variant of the Gated DeltaNet used in Qwen3-Next. It applies the delta-rule memory update three times per token before reading the state once, trading a bit of compute per token for a more expressive recurrent memory. Raschka also notes a small placement difference: RMSNorm is applied after the output gate rather than before it.

The softmax layers are the more aggressive part. All query heads share a single key head and a single value head (multi-query attention, the extreme end of GQA), and an indexer borrowed from DeepSeek Sparse Attention picks up to 2,048 token positions per query, shared across heads. At the full 1M-token context, each head touches about 0.2% of tokens. The KV cache still stores everything, so this saves compute and bandwidth rather than memory, though with only 8 to 12 such layers and a single KV head, the cache is already small.

The MoE has 512 routed experts per layer, 10 selected per token, plus a shared expert. The "shortcut latent MoE" detail is the neat bit: routed experts run in a lower-dimensional latent space and receive the block input from before attention, so 10 of the 11 active experts can run in parallel with the attention computation. Only the shared expert waits for attention's output. That is a hardware-scheduling decision baked into the architecture.

## How it performs

On Artificial Analysis's Intelligence Index (as of December 17), Flash scores 40.38 and Nano 35.64. Raschka notes Flash is nearly tied with DeepSeek V4.1 Flash 1214 (40.64), released three days earlier. On the Coding Agent Index Flash trails (43.07 against 48.99), though he cautions that the benchmark set changed and harness differences can't explain the gap alone. He also points out that DeepSeek ran out of context in about 41% of Terminal-Bench-Science attempts, which were counted as failures. Treat the leaderboard comparison as rough.

Locally, Nano in a 4-bit MXFP4-expert, BF16-backbone GGUF runs at about 22 tokens/sec on a DGX Spark under llama.cpp. Peak RAM is about 56 GiB at 8K context and 77.5 GiB at the full 1M. Raschka found Qwen4-35B-A3B about 2.5 times faster on the same machine with 34 GiB less peak RAM, even with its n-gram table offloaded to SSD. That is not a flattering comparison for Nano, though the two are different sizes, and he says he can't yet judge real-world quality.

## Why it matters

The interesting thread is convergence. Nemotron uses Mamba-2 where Mistral uses Gated DeltaProduct, GQA where Mistral uses MQA, and routes 22 experts where Mistral routes 10. These are variations on one template: mostly-recurrent layers, a few sparse-attention layers, huge sparse FFNs. Labs are no longer arguing about whether to go hybrid, only about which linear-attention flavor and how many experts. A shared pretraining effort between two labs is a practical sign of that, since a common stack makes this kind of cross-pollination cheap.

The post doesn't state a license, though it links Hugging Face repos and a community GGUF. Check the terms before building on either preview.
