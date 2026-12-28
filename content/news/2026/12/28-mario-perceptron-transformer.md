---
title: "A Transformer Inside Super Mario Bros."
date: 2026-12-28T06:25:00+00:00
draft: false
slug: mario-perceptron-transformer
categories: [research]
tags: [speedrun, exploits, transformers, nes]
params:
  author: AI Beat Desk
  summary: >-
    A memory-corruption bug in World 1-2 lets controller inputs write 6502 code
    into RAM. Mikola Lysenko used it to run a perceptron that plays level 1-1
    and a tiny GPT-style Transformer inside the NES's 2 KB of memory.
---

Arbitrary code execution in a 1985 game is a classic speedrunning trick, but [Mikola Lysenko's writeup](https://echo.ls/smb1-ace/) pushes it somewhere new: the inputs don't just jump to the credits, they load a neural network.

## The setup

Lysenko was working on a mathematical lower bound for speedruns using ratnes, an NES emulator built in Anthropic's [Rattle language](/news/2026/12/19-rattle-verified-systems-language/), when he found a memory corruption bug in World 1-2. Controller inputs can write arbitrary 6502 instructions into RAM, so the running program changes without touching the ROM. The first payoff was a tool-assisted run of 0:56.839 across 3,416 frames, which jumps straight to the ending.

## Networks in 2 KB

The more interesting part is what else the exploit hosts. With help from Gemini 4 Neon, Lysenko built an input sequence that loads a tiny quantized 4-input perceptron into RAM. It reads the game's state live and plays World 1-1 on its own. A perceptron playing Mario is not remarkable; the point is that the policy runs on the console, written there by nothing but button presses.

Neon also implemented a small GPT-style Transformer in the same environment: one layer, one attention head, causal decoding, embedding width 4, FFN hidden width 12, a context window of 8, and a 32-token vocabulary. Its data takes 1,797 of the NES's 2,048 bytes of CPU RAM, scattered across eight non-contiguous segments, with W4A8 weights occupying 284 bytes. The same exploit has been used for Pong, Minesweeper, a calculator, and a TAS route from Mario to Doom.

## Why bother

It's a stunt, and the model is far too small to do anything useful. But it's a good constraint exercise. Fitting attention, a feed-forward block, and a vocabulary into a few hundred bytes of quantized weights, with memory fragmented across segments you have to route around, makes you confront what a Transformer minimally *is*. Strip the scale and you're left with a handful of matrix multiplies, a softmax, and a lot of bookkeeping.

It's also a reminder of how much of the current tooling story is about agents writing low-level code against hostile constraints. Generating a byte-exact input sequence that doubles as a loader for a quantized model is exactly the kind of task where the checker (an emulator) is cheap and unforgiving. That's the regime where model-assisted search works best, and the results here are verifiable by anyone with an emulator.
