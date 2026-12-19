---
title: "Rattle Bets That Proofs Will Be Cheaper Than Tests"
date: 2026-12-19T06:30:00+00:00
draft: false
slug: rattle-verified-systems-language
categories: [formal-verification]
tags: [formal-verification, programming-languages, anthropic]
params:
  author: AI Beat Desk
  summary: >-
    Anthropic's Rattle is a Rust-like language whose functions carry proved
    contracts, compiled down to x86-64 against a formal model of the processor
    and Linux. It is an unmaintained research preview, but the design shows
    what the cost curve of AI-written proofs is starting to make thinkable.
---

Anthropic quietly put [Rattle](https://github.com/anthropics/rattle) on GitHub, and [EMSI's write-up](https://www.emsi.me/tech/ai-ml/forget-unit-tests-anthropics-new-language-rattle-wants-ai-code-proven-correct-down-to-the-machine-code/2026-12-18/153a46) from December 18 is a good entry point. The repo is blunt about its status: not maintained, not accepting contributions, not security audited. Read it as a research artifact, and as a statement about where the authors think AI-generated code should end up.

## The design

Rattle looks like Rust, but its functions can carry `requires` and `ensures` clauses written in AnTT, a dependent type theory and proof assistant also in the repo. The README's example is a `Vec` accessor with no runtime bounds check at all. Instead, every caller must prove the index is in range. The check moves from runtime to proof time, which is the usual dependent-types trade, applied to a systems language.

Below the contracts, semantics are defined on a mid-level IR. Verified backends lower that IR to x86-64 Linux executables while proving semantic preservation. The proofs bottom out in an executable formal model of x86 and Linux processes, written in Lean and AnTT. According to the README that model boots Linux to a shell on four processors and runs GCC, Python, Java with a JIT, nginx and Doom. So "verified" here means "verified against a model that has been exercised on real software", not just against a toy ISA.

## What's been demonstrated

Three artifacts carry the argument: a verified compiler for a small expression language, a verified zlib-style decompressor that the README says runs about 1.5× faster than libdeflate in a preliminary benchmark (with proved inline AVX-512 assembly), and a ray tracer verified from real-number physics down to floating point, SIMD and threads. On the proof-assistant side, AnTT reportedly translated and checked over 230,000 Mathlib theorems, plus 1.4 GB of proof terms for a Lean proof of the Generalized Riemann Hypothesis that has not been peer reviewed. I'd treat that last item as a scale stress test, not a mathematical claim.

## Where it's honest, and where to be careful

The limitations list is the most useful part. The source-to-IR frontend is trusted because the surface language has no formal semantics yet. AnTT and Rattle have known holes, and the proof checker itself isn't verified. The match between the x86 model and real silicon is tested, not proved, and the assumptions include no CPU or kernel bugs and no one poking memory through `/proc`. It targets only x86-64 Linux without glibc and assumes a Bazel monorepo with no package registry. Constant-time properties and liveness are open questions.

None of that is disqualifying for a preview, but it does mean the headline "proved down to the machine code" has a precise meaning: proved relative to a trusted frontend, an unverified checker, and a hardware model.

## Why it matters

The interesting claim isn't any single proof. Verification has always been expensive mostly because of the human hours spent writing proofs, and the premise behind Rattle is that a model can supply those hours. If that holds, the bottleneck shifts to writing specifications people can actually read, which the README lists as an open problem under "contract legibility". A proved-correct program against a wrong or vacuous spec is still a bug, just a better-documented one.

That is where I'd watch next: not whether models can produce 1.4 GB of proof terms, but whether a human reviewer can look at an `ensures` clause and know it says what they meant. Tests are cheap to read and weak. Proofs are strong and, so far, hard to audit. Rattle is a serious attempt to find out which side of that trade wins once the proof-writing is free.
