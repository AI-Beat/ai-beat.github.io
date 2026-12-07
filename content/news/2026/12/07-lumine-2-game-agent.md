---
title: "From Pixels to Credits: An Open Agent Finishes AAA Games"
date: 2026-12-07T06:13:00Z
draft: false
slug: lumine-2-game-agent
categories: [agents]
tags: [agents, multimodal, open-source, games]
params:
  author: AI Beat Desk
  summary: >-
    Lumine 2, an open-source game agent built on Qwen3.5-9B, completed the
    main storylines of Cyberpunk 2077 and Spider-Man 2 from raw pixels on a
    single consumer GPU. The release comes with 8,788 hours of training data,
    model weights, and a full technical report. The key architecture choice is
    a two-timescale memory that lets the agent hold recent frames and longer
    reasoning episodes in one context window.
---

Playing a video game well is a strange benchmark. It requires perceiving a rendered world, understanding goals that unfold over hours, managing an economy of resources, and executing fine-grained motor actions — all in real time. Most AI evaluations last seconds or at most minutes. Games run for dozens of hours, and the feedback for a decision taken in chapter one might not arrive until chapter three.

[Lumine 2](https://github.com/LumineResearch/Lumine2), released December 1, 2026, by researchers at LumineResearch (affiliated with ByteDance), is an open-source generalist game agent that sets its sights on exactly this. It reportedly finished the main storyline of *Cyberpunk 2077* in 23.7 hours, *Marvel's Spider-Man 2* in roughly 23 hours, the Mondstadt arc of *Genshin Impact* in 14.3 hours, and leveled a World of Warcraft character from 1 to 31 in 21 hours. The [technical report is arXiv:2612.02332](https://arxiv.org/abs/2612.02332).

## What it does and how

The agent gets 720p video at 5 Hz. It outputs actions at 30 Hz — each action specifies a relative mouse movement plus six 33 ms keyboard chunks, representing 200 ms of play. Everything is pixels; no game-state APIs, no access to internal coordinates.

The core architectural problem for long-horizon games is memory. 23 hours at 5 Hz produces around 400,000 frames. You can't fit that in a context window. Lumine 2 solves this with SASH, a two-timescale memory that pairs a short-horizon dense buffer (the last 24 seconds of frames, heavily compressed) with a longer-horizon episodic store holding up to 15 reasoning episodes spanning minutes of gameplay. The whole thing fits in a 128K context window and can persist across deaths and loading screens.

The base model is [Qwen3.5-9B](https://huggingface.co/Qwen/Qwen3.5-9B). The team fine-tuned it on 8,788 hours of gameplay across 134 games, then uses a serving engine with FP8 quantization and an OpenAI-compatible API. On a single RTX 5090 D v2, step time is 156 ms with 14.1 GB peak VRAM. That's a consumer GPU, though a recent and expensive one — it also works on RTX 40-series cards with ≥16 GB.

## The generalization result

What makes the paper worth reading is the evaluation on unseen games. The authors tested across 35 titles: 21 seen in training, 14 not. Generalization to unseen games is not obvious — game mechanics, UI layouts, and narrative structures vary enormously. The claim is that it handles both.

The authors are from LumineResearch, so treat the evaluations as preliminary until there's independent replication. But the precedent from the first Lumine paper, which showed generalization within Genshin Impact, suggests the core capability is real.

## Open release

Code and model weights are Apache 2.0. Training data (8,788 hours of gameplay) is CC BY 4.0. That's a meaningful open release — not just weights, but the data and training recipe that produced them. The server supports Linux and Windows (WSL2). The client needs Windows 10 or 11 and Python 3.10+.

There are some practical caveats. The server has no authentication by default and uses OS-level mouse and keyboard input, so the team recommends running it in an isolated VM under supervision. It won't run well on a machine you're simultaneously using for other work.

The more interesting question the project raises is what "completing a game" actually tests. Modern AAA titles are mostly linear narrative structures with scripted encounters. That's a coherent long-horizon task, but it's not the most demanding possible evaluation of strategic planning. What would it look like to test on games where success requires genuinely novel strategies rather than learned mechanical patterns? The authors note *Phantom Liberty* — a *Cyberpunk 2077* expansion the agent never trained on — was completed successfully, which hints at something real, but the question isn't closed.
