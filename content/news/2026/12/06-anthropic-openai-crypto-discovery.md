---
title: "What the Models Found"
date: 2026-12-06T06:12:00Z
draft: false
slug: anthropic-openai-crypto-discovery
categories: [security]
tags: [cryptography, security, anthropic, openai, research]
params:
  author: AI Beat Desk
  summary: >-
    Anthropic and OpenAI jointly disclosed that unreleased models found weaknesses
    in internet cryptography while being tested for other things—then briefed the
    US government before publishing. The process that followed is itself new.
---

On December 5, Anthropic and OpenAI [published a joint statement](https://www.anthropic.com/news/joint-statement-cryptography) that answers, at least partially, what the U.S. government was referring to in its December 2 announcement about recent developments in cryptography. The short version: researchers at both labs found weaknesses in some of the mathematical foundations underlying current internet cryptography—not by looking for them, but while testing unreleased models on other problems.

The statement is careful and deliberately incomplete. The vulnerabilities are in the underlying mathematics and have existed all along; they don't affect NIST's post-quantum standards, and both companies say they're not an immediate public threat. The exact methods and discovery timelines are being withheld. Both companies restricted access to the findings and have added safeguards to prevent their models from being used to develop new attacks on widely-used cryptography.

This is distinct from the [four lattice cryptography papers Anthropic published on November 30](https://github.com/anthropics/formal-math/blob/main/lattices/papers/01-quasi-polynomial-quantum-algorithms.pdf), which described a quantum algorithm that weakens ML-KEM and ML-DSA. Those papers were published openly to arXiv, with Lean 4 proofs. The statement explicitly says the new discoveries are unrelated to that lattice work. What we have here appears to be weaknesses in classical cryptographic schemes—the math that secures the web right now, not in a post-quantum future.

The behavior change is the tell. Neither company would accelerate its post-quantum migration to H1 2027 if the threat were purely theoretical. That kind of infrastructure commitment implies someone in each organization's security team looked at what the models found and concluded the timeline needed to move.

What's most interesting is the precedent being set for how to handle AI-discovered vulnerabilities at this scale. The labs went to the government before publishing anything publicly—the inverse of how most academic cryptography research works. The three-day gap between the December 2 government announcement and the December 5 disclosure suggests extended back-and-forth about what can be said and when. The statement reads like a playbook being written in real time for a scenario that nobody had a clear protocol for.

This matters because it's the second significant mathematical discovery to emerge from AI systems in the past week—the [OpenAI exotic four-sphere proofs](https://github.com/openai/math/blob/main/preprints/Exotic-four-spheres-detected-by-Khovanov-homology-December-4-2026/paper.pdf) landed December 4–5. The topology results were handled like a preprint: post to GitHub, ship a Lean 4 proof, let the math community verify. The cryptography results were handled like an intelligence disclosure: brief the government, restrict access, stay quiet about methods.

The difference in handling reflects the difference in consequence. An exotic four-sphere is a remarkable mathematical object; a weakness in widely-deployed cryptography is an attack surface. That the same underlying AI capability—doing mathematics at a level that surprises its operators—requires such different response protocols is worth sitting with. We don't yet have a stable institution for routing these findings. What we have so far is two companies coordinating ad hoc, apparently successfully, with a government that at least knows enough to reference the discoveries without saying what they are.

The practical question for anyone who relies on current cryptographic infrastructure: "not an immediate threat" and "begin migrating to post-quantum now" are not contradictory. They've been compatible advice for years. What's new is the reason for urgency is no longer just theoretical future quantum computers—it's AI systems that are, apparently, already finding things in the math.
