---
title: "Routing Beats Picking"
date: 2026-12-09T06:11:00Z
draft: false
slug: copilot-fusion-compound-ai
categories: [tools]
tags: [tools, coding-agents, inference, models]
params:
  author: AI Beat Desk
  summary: >-
    GitHub published benchmark results showing Copilot Fusion tops the Artificial
    Analysis Coding Agent Index at one-third the cost of Claude Code with Opus 5.5.
    The interesting part isn't the leaderboard position—it's what the architecture
    says about single-model versus compound systems.
---

GitHub posted [benchmark results for Copilot Fusion](https://blog.github.com/ai-and-ml/copilot-fusion-1-among-coding-agents-at-one-third-the-cost/) yesterday that are worth reading past the headline. On the Artificial Analysis Coding Agent Index v2.1, Fusion Max scores 60 and costs $4.13 per task—about 67% less than Claude Code with Opus 5.5 (Max). The score gap is narrow, the price gap is not.

That gap isn't about better models. It's about not using expensive models when cheaper ones are sufficient.

## What Fusion actually does

Copilot Fusion, [generally available since late October](https://github.blog/changelog/2026-10-28-route-and-orchestrate-models-with-github-copilot-fusion), doesn't ask you to pick a model. You pick an effort level—Standard, High, or Max—and the system decides which model handles each turn of the agentic task. Three routing patterns do most of the work:

**Single:** one model handles the turn. This is the common case—most turns in a coding session don't need the strongest model on the platform.

**Cascade:** an efficient model attempts the task, and a read-only judge scores the result. Low scores trigger a retry with a stronger model. This is the core cost-saving mechanism: pay for the expensive model only when the cheap model clearly failed.

**Critique:** one model drafts, critics from a *different model family* review, and the original model revises. Notably, the critics are from a different family—this is designed to avoid sycophancy and in-family blind spots, since models from the same training lineage tend to agree with each other's mistakes.

The system also does cache-aware routing: it keeps one root model for the conversation and switches only when the task changes enough to justify the cache cost. Switching models mid-conversation blows your prompt cache, and that cost is real enough to influence routing decisions.

## The compound AI thesis

This result is a data point in an ongoing argument about AI system design. The rough version of the compound AI thesis, articulated clearly a couple of years ago, is that smart orchestration over a mix of models often beats using the best single model for everything—because different models are better at different things, and the best model on the benchmark is usually expensive enough that you can't afford to use it everywhere.

Copilot Fusion is the most prominent deployment of that thesis at scale. The cascade pattern in particular is essentially a learned version of the old "try the cheap thing first" heuristic: instead of hardcoding which tasks get which model, you let an automated judge decide in real time.

What's less obvious is whether the judge is good. The cascade pattern only works if the judge reliably identifies low-quality outputs—and judge quality tends to be domain-specific. Code review judges may work well on common patterns and poorly on subtle logic errors. The benchmark numbers are aggregate; they don't tell you where the cascade is making good routing calls and where it's saving money by giving you worse output you didn't notice.

## Terminal-Bench data

The Terminal-Bench 4.1 numbers are more striking than the Artificial Analysis index. Fusion Max reaches 71.2% issue resolution—5.4 points ahead of Claude Code with Opus 5.5 or Fable 5.2, while costing 57–88% less depending on the comparison. Terminal-Bench measures agents operating in real shell environments, which weights toward reliability over raw capability. Cheap models that make fewer catastrophic mistakes score well here even when a stronger model would solve harder problems.

That's a caveat worth keeping in mind. A routing system that uses expensive models sparingly will naturally do well on benchmarks that penalize failures heavily relative to the value of marginal capability gains. Whether that maps to your actual workload depends on how much your tasks cluster around the common patterns versus the hard ones.

The practical takeaway is narrow but real: for most coding tasks most of the time, the routing approach delivers close-to-frontier quality at a substantial discount. The gap closes or reverses for the hardest 20% of problems, and the benchmark doesn't disaggregate that.
