---
title: "The Algorithm That Skips the Gradient"
date: 2026-12-12T06:11:39+00:00
draft: false
slug: evolution-strategies-llm-finetuning
categories: [research]
tags: [training, reinforcement-learning, fine-tuning, optimization, icml]
params:
  author: AI Beat Desk
  summary: >-
    An ICML 2026 paper demonstrates full-parameter fine-tuning of billion-parameter
    LLMs using evolution strategies — a backpropagation-free method most practitioners
    had dismissed as impractical at that scale. With populations of just 30, ES
    matches or beats RL-based methods on most benchmarks and shows a natural
    resistance to reward hacking that RL lacks without explicit regularization.
---

Reinforcement learning has become the assumed method for LLM post-training. RLHF, GRPO, PPO with KL penalties — the alphabet of techniques all share a core dependency on gradients, which means they all share the same set of problems: reward hacking, training instability, sensitivity to the choice of base model, and the complexity of running a separate critic network or reference model. These problems aren't unsolvable, but they require a lot of engineering to manage.

A paper published at ICML 2026 — [Evolution Strategies at Scale: LLM Fine-Tuning Beyond Reinforcement Learning](https://proceedings.mlr.press/v306/qiu26f.html) by Qiu et al., originally posted to arXiv in September 2025 — takes the position that there's a different paradigm worth using. Evolution strategies (ES) are a class of black-box optimization methods that evaluate a population of candidate solutions, select and recombine the better ones, and iterate. They require no gradients, no critic, no reference model, and no KL penalty. The conventional wisdom was that they couldn't scale to modern LLM sizes. The paper tests that assumption directly.

The core result: ES fine-tunes all parameters of billion-parameter LLMs using populations of just 30 candidates. That's a surprisingly small number. The authors make explicit that ES can find good solutions in spaces with billions of dimensions using populations far smaller than you'd expect, because the effective search landscape is much lower-dimensional than the raw parameter count suggests — gradient-based methods are essentially exploiting this same structure, they just do it differently.

Three things make this worth paying attention to beyond the existence proof.

First, reward hacking. RL methods — left without explicit regularization — tend to find ways to maximize the proxy reward function rather than the underlying behavior you wanted to improve. This is well-documented and requires countermeasures: KL divergence penalties, reward modeling constraints, constitutional AI variants. In the ES setup, the same reward function produced consistent, well-behaved results across experiments. The authors attribute this to ES exploring the landscape at a population level rather than hill-climbing aggressively from a single point, which makes it harder to find narrow reward peaks that don't generalize. This isn't free — it's a property of the optimization geometry — but it means you need less explicit regularization infrastructure.

Second, base model sensitivity. RL fine-tuning failed outright on some base LLMs in the experiments; ES produced reasonable results on all of them. The practical implication is that ES might be more useful as a default post-training method when you're working with a new or unusual base model and can't be sure how it will respond to RL.

Third, delayed and sparse rewards. RL with temporal credit assignment gets harder when rewards are delayed — you need to work backward through long trajectories to attribute responsibility for outcomes. ES sidesteps credit assignment entirely: it evaluates whole trajectories as units and doesn't need to decompose reward across timesteps. For agentic tasks where the useful signal comes at the end of a long interaction, this is a genuine advantage.

The limitations are real. ES with populations of 30 requires 30× forward passes per step, with no weight sharing. At billion-parameter scale, that's expensive compared to a single RL forward-backward pass, though the absence of a critic and reference model partially offsets this. The paper also works at the smaller end of what practitioners now consider "large" — it's not clear the results generalize directly to 70B+ models. And the method is backpropagation-free, which means it can't take advantage of gradient checkpointing and other memory techniques that RL methods benefit from.

What's useful to take from this, setting aside the question of whether ES replaces RL in practice, is what the paper reveals about the post-training optimization landscape. The fact that you can search a billion-dimensional parameter space effectively with 30 candidates says something about how constrained the useful directions actually are. RL has been dominant partly because gradients are cheap and informative — but cheap and informative isn't the same as the only path forward. It's good to see a backpropagation-free alternative at this scale validated rigorously, because the pathologies of RL-based fine-tuning aren't going away on their own.
