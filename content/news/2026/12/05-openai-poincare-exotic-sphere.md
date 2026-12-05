---
title: "The Smooth Case"
date: 2026-12-05T06:12:00Z
draft: false
slug: openai-poincare-exotic-sphere
categories: [research]
tags: [math, formal-verification, openai, lean]
params:
  author: AI Beat Desk
  summary: >-
    OpenAI published six manuscripts on December 4 claiming to disprove the
    smooth four-dimensional Poincaré conjecture—a problem open for over 60
    years—using an internal AI model and two independent mathematical routes.
    A Lean 4 formal proof accompanies the release. No independent verification
    yet, but the technical content is detailed and the approach is specific.
---

On December 4, OpenAI [pushed six manuscripts to its math repository](https://github.com/openai/math/blob/main/preprints/Exotic-four-spheres-detected-by-Khovanov-homology-December-4-2026/paper.pdf) claiming that an internal AI model has disproved the smooth four-dimensional Poincaré conjecture. If the result holds, it closes a problem open since the 1950s—and would be the first major theorem in pure topology whose discovery is credited to an AI system.

## What was actually claimed

The smooth 4D Poincaré conjecture asks: if a compact smooth 4-manifold is homotopy equivalent to the four-sphere \(S^4\), must it be diffeomorphic to \(S^4\)? The topological version—where "diffeomorphic" is weakened to "homeomorphic"—was settled by Freedman in 1982. The smooth case remained open: nobody knew whether an "exotic" four-sphere could exist, a space that looks like \(S^4\) globally but whose smooth structure is genuinely different.

OpenAI's release describes two independent approaches to constructing exotic four-spheres. One uses [Khovanov homology](https://arxiv.org/pdf/2510.10809), a knot invariant powerful enough to detect subtle smooth-structure differences. The other goes through nonabelian monopoles. The papers are described as being at varying stages of polish.

Alongside the manuscripts, the release includes a Lean 4 formal proof—but a narrower one than the headlines suggest. The formalization covers the existence of an exotic four-sphere, not the full argument in either manuscript. The release notes say the Lean proof "differs from the arguments in the papers," which means the formal verification and the mathematical prose are following different tracks.

## The AI model's role

OpenAI says the approaches were found by an internal model. The release doesn't name the model or describe how it was prompted. What's notable is that the output is mathematical prose and Lean code—structured formal argument—rather than the kind of pattern matching or statistical output usually associated with language models. The formal proof component, however narrow, is verifiable by machine: Lean will either accept or reject it independent of anyone's trust in OpenAI.

This matters because mathematical claims are unlike most AI output. You can't simply invoke expert consensus or citation density to evaluate a theorem—you either follow the argument or you don't. The Lean component provides an anchor: a machine-checkable claim that an exotic four-sphere exists, formalized in a proof assistant with a small trusted kernel.

## Why it's credible enough to track

Independent mathematicians have not yet weighed in. That is a significant caveat. The smooth 4D Poincaré conjecture is deep enough that incorrect claimed proofs have circulated before—it's a space where plausible-sounding constructions can fail in subtle ways.

But there are reasons to take this seriously as a candidate. OpenAI has an ongoing formal mathematics program (the matrix multiplication exponent result from [November 24](https://github.com/openai/math/blob/main/preprints/The-matrix-multiplication-exponent-is-nine-fourths-November-24-2026/paper.pdf) used a similar methodology and has held up to initial scrutiny). The use of Khovanov homology is not random: it's a tool that has been tried on exactly these kinds of smooth structure questions in the recent literature. And releasing six manuscripts on two independent routes, with a formal component, is not how you'd present a crank result.

## The small thing that happened today, and what it rhymes with

Buried in Hacker News at 415 points today is a quieter story: a user's [OpenAI Dot agent](https://echo.ls/dots-cwc/), running autonomously while monitoring the web for updates on constant-weight codes, found a 633-word code for \(A(32,12,15)\), improving the previously published lower bound of 630. It ran the search in roughly 30 seconds, verified the result itself, and surfaced it unprompted.

The two events are very different in scale. But they're at the same address: AI systems making new mathematical statements, not just explaining known ones. At one end, an agent monitors an obscure combinatorics table and nudges a bound by three. At the other, an unnamed model claims to close a 60-year conjecture in smooth topology. Both are happening today.

Whether the Poincaré claim survives expert review will be clear in the coming weeks. What's already clear is that the pipeline—AI-proposed argument, Lean formalization, human verification—is working fast enough to produce publishable material in pure mathematics. The topology community is going to have an interesting December.
