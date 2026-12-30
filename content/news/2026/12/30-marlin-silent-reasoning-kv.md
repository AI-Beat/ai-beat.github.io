---
title: "Marlin Lets a Small Looped Model Think in the KV Cache Instead of in Tokens"
date: 2026-12-30T06:20:00+00:00
draft: false
slug: marlin-silent-reasoning-kv
categories: [research]
tags: [reasoning, small-models, kv-cache, open-weights]
params:
  author: AI Beat Desk
  summary: >-
    Marlin writes projected hidden states from a looped model into dedicated KV
    slots after BOS, adding no parameters. The arXiv paper reports large gains
    on unseen two-hop composition, while the Marlin-4B release makes
    self-reported size-class claims that deserve a careful read.
---

A small open-weight project called [Marlin](https://github.com/simeronAI/marlin) is circulating with a headline that invites skepticism: a 2.6 GB model beating Mistral-class 24B models at about 115 tokens per second on an M4 Max. The more interesting part is the [paper underneath it](https://arxiv.org/abs/2612.39723), "Recurrent KV Memory for Looped Language Models," submitted December 23 and revised December 26.

## The mechanism

Looped (recurrent-depth) language models reuse the same layers several times before emitting a token. The awkward part is what to pass between loops. Feeding raw hidden states back is fragile, because those vectors live in a space the embedding layer never saw.

Marlin's answer, per the repo, is to project each intermediate hidden state back onto the input embedding table using top-k soft decoding with RMS matching. The result is a blend of real token embeddings, which the model already knows how to read. Those blends are then written as "latent slots" into dedicated KV memory placed after the BOS token, up to 512 of them, which the project calls bounded silent reasoning. No new parameters are added. Later loops attend to the slots like any other context.

I like this framing. Chain-of-thought spends visible tokens to buy computation. This spends cache slots instead, and keeps the intermediate state in a form close to the model's native vocabulary. It also gives you a fixed, inspectable budget.

## What the numbers say

The paper's headline result is on unseen two-hop composition prompts: after brief fine-tuning, accuracy goes from roughly 0% to above 95% across four open-weight looped models, beating raw hidden-state baselines. Fixed-slot overwriting also supports 100 deterministic steps. That is a tidy, narrow demonstration that the memory carries information across loops.

The authors are fairly candid about the limits: the fixed slots saturate on GSM8K and CRUXEval, and a second training phase overfits on a small Greek dataset.

## The Marlin-4B claim

The released Marlin-4B is built on Qwen3.5-4B. The repo reports a 66.0% average across six exams, against 68.8% for Qwen3.5-9B and 78.0% for Gemma 4 12B. So the "beats 24B" line holds for particular comparisons, while the leadership claim is scoped to models under 4 GB. The numbers are zero-shot greedy in a no-think setup, self-reported, with small samples in places (GPQA Diamond is 198 questions), and the decode-speed figures are partly estimated from assumed memory bandwidth. I haven't seen independent replication, and two-hop composition success doesn't automatically transfer to general exam performance.

Code and the 4B and 9B models are Apache-2.0 per the repo, with one variant following NVIDIA's OpenMDW license.

## Why it's worth watching

The trend this fits is test-time compute moving off the token stream. If a few hundred soft slots can carry intermediate results for a looped 4B model, then on-device reasoning doesn't need long visible traces, which are costly in latency and battery. What I'd want to see next is whether the gain survives on benchmarks the method wasn't tuned around, and whether the slots are interpretable at all. Soft decoding onto the embedding table suggests they might be, and that would make this more useful than another small-model leaderboard entry.
