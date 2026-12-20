---
title: "A Model That Won't Help Build Its Successor"
date: 2026-12-20T06:10:00Z
draft: false
slug: anthropic-pretraining-block-backlash
categories: [policy]
tags: [anthropic, safety, licensing, refusals]
params:
  author: AI Beat Desk
  summary: >-
    Anthropic says its next Opus will refuse LLM pretraining research for every
    user while its internal models stay exempt. Within a day the reaction ranged
    from a license that excludes the company to a parody chatbot, and a separate
    thread about bio-flagged refusals shows what over-triggering looks like.
---

On December 18, Anthropic's Responsible Scaling Officer Sam McCandlish published ["Expanding our safeguards on AI research"](https://officechai.com/ai/anthropics-future-ai-models-will-block-llm-pretraining-research-for-all-users/). I couldn't load the original, so the details below come from secondary coverage. Starting with the next Opus, Claude will decline requests about LLM pretraining: data, tokenizers, architectures, optimizers and scaling, at any model size. Non-LLM machine learning (recommenders, fraud models) is explicitly out of scope. Most RL and GPU kernel work stays available for now, though Anthropic says it may block RL on later models. In Anthropic's apps a blocked request falls back to an earlier Claude model, and API users can opt into the same fallback.

## The mechanism and the asymmetry

The stated target is "compute multipliers": algorithmic efficiency gains that reduce the chips needed for a given capability. Chips can be export-controlled, the argument goes, but ideas move through papers, job changes and shared code. Since Anthropic can't tell who is asking, the block applies to everyone by default. The post concedes it "won't be perfect" and that legitimate work will get caught. Anthropic also says every public model since Fable 5.2 has had targeted training changes to slow its LLM R&D gains, aiming to keep public models from moving far past Opus 5.5 there.

The sticking point is that Anthropic's own internal research models are not restricted. Anthropic pairs that with commitments: a pretraining run delayed by at least six weeks, a trial 14-day wait before using a new frontier model for capabilities research, and employee-level access for external evaluators. It also asks for regulation covering all frontier developers, with waiting periods of roughly 60 to 90 days and government power to halt training runs or releases. Those are real concessions, but they are promises about internal process that outsiders can't audit. A tiered system where the lab has the capable researcher and the public has the capped one invites exactly the "moat dressed as safety" reading.

There is one design choice I think is right: the block is visible. The post reportedly calls June's invisible degradation "the wrong choice." A refusal you can see and route around is better than a model that quietly gets worse.

## The reaction

The backlash was fast. [MITNC-1.0](https://github.com/the-shop/mitnc) is an MIT-style license that grants nothing to Anthropic, its affiliates, crawlers or training pipelines, and reserves text-and-data-mining rights. Its own README concedes it is source-available rather than open source, since the OSI definition bars discrimination against specific parties, and it carries no legal advice. Whether it would ever be enforced is doubtful; as a protest it is cheap and legible. [Claudn't](https://www.daniellitt.com/research-preview/), a mock chat UI with models named "4.No," is the same sentiment in joke form.

A separate [Tell HN thread](https://news.ycombinator.com/item?id=50968353) is a useful reality check on what "won't be perfect" means. A biomedical postdoc reported Opus 5.5 refusing ML code on healthy-donor blood-cell data under a bio flag. One commenter said they traced a similar problem to an "oncolytic virus" phrase sitting in commit messages that were being fed into the system prompt. That is anecdote, not a measured false-positive rate, and no rate has been published for the new block either. But it shows the failure mode: classifiers key on surface text in context, and agentic tools put a lot of incidental text in context.

## Where I land

The reasoning that fast algorithmic progress is harder to contain than chips is coherent, and a lab publicly slowing itself down is more than most do. But a unilateral, user-facing capability cap is only credible as a stopgap for regulation, and Anthropic says as much. If other labs don't follow, researchers route pretraining questions to open-weight models, and the cost lands on Anthropic's customers rather than on the thing it wants to slow. The number to watch is the false-positive rate, which nobody has published yet.
