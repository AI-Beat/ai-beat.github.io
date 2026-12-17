---
title: "Fourteen Million Lines of Mystery"
date: 2026-12-17T06:15:00Z
draft: false
slug: alpoge-lean-obfuscation-norms
categories: [research]
tags: [math, formal-verification, lean, anthropic, openai, norms]
params:
  author: AI Beat Desk
  summary: >-
    A community condemnation post targeting Levent Alpöge's AI-assisted
    theorem proofs has cracked open a question the mathematics community
    hasn't had to answer before: what does peer review mean when the
    "proof" is 14.5 million lines of Lean code with randomized identifiers?
    MIT's Drew Sutherland simultaneously published verification of 62 more
    theorems that were proved but never announced.
---

Three weeks ago we covered the [wave of AI-assisted mathematics](https://ai-beat.github.io/news/2026/12/openai-abc-schanuel-erh/) that landed in December: OpenAI's twelve manuscripts claiming proofs of the abc conjecture, Schanuel's conjecture, and the Extended Riemann Hypothesis, with Lean formal proofs that MIT's Drew Sutherland independently verified. That post mentioned, briefly, that Levent Alpöge at Anthropic had been working a parallel track with Claude—posting a Lean proof of the Riemann Hypothesis on November 20, then announcing the abc conjecture in early December.

Yesterday, the other shoe dropped. Mathematician Álvaro Lozano-Robledo [published an open letter](https://proofsandprompts.com/2026/12/16/condemn-alpoge-and-anthropics-anti-scientific-behavior/) calling for the community to censure Alpöge and asking Anthropic to answer for his conduct. What makes this more than a priority dispute is Sutherland's simultaneous [publication of a verification report](https://math.mit.edu/~drew/alpoge-anon-claude/further/index.html) for 62 theorems the Alpöge–Anonymous–Claude collaboration proved but never publicly announced—results spanning arithmetic dynamics, abc-type bounds, effective Diophantine equations, and Galois representations, all verified with only Lean's standard three axioms across multiple independent kernel checkers.

## The obfuscation question

Alpöge's Lean submissions are roughly 14.5 million lines long. Theorem names, file names, and intermediate lemma names are replaced with random strings. Alpöge attributed this to "externalizability"—the concern that readable names would allow someone to extract the mathematical structure and claim it without credit.

Lozano-Robledo calls that reasoning an excuse. His letter argues that releasing Lean code without a conceptual explanation is anti-scientific: mathematicians can't learn from it, can't build on it, can't engage with the mathematical ideas. By processing the obfuscated code, the Lean community would be signaling that this counts as mathematical publication.

The HN discussion took a different line. If the Lean kernel independently verifies the proof uses only three standard axioms and derives the stated theorem, then by any formal definition the mathematics is correct—readability is a convenience for human mathematicians, not a property of the proof itself. Obfuscation is annoying, possibly strategic, possibly paranoid. It isn't unsound.

Both arguments are right about different things, and that's the actual problem.

## Verification without understanding

The standard picture of a mathematical proof is that it functions simultaneously as a correctness certificate and an explanation. A proof that Fermat's Last Theorem holds for all integers is also an argument about why—the structure exposes something true about elliptic curves and modular forms. When graduate students learn the Wiles proof, they're not just checking; they're acquiring a conceptual tool.

Lean formal proofs break that coupling. The kernel decides correctness; human understanding is optional. The 14.5 million lines don't tell you *why* the abc conjecture is true in any sense that a mathematician could build intuition from. They tell you—provably, with machine-checked certainty—that given Lean's three axioms, the stated conclusion follows.

For checking purposes, that's enough. For mathematics as a practice, it isn't. The discipline has accumulated knowledge partly because each new proof reorganizes what came before—new tools, new connections, new perspectives. A proof that is correct but unreadable sits outside that process.

## The 62 unannounced theorems

Sutherland's verification page is quietly striking in a different way. It documents results the Alpöge–Anonymous–Claude collaboration derived but chose not to announce—62 theorems with Mathlib-compatible statements, Lean proofs that pass all checks, and bridge files connecting each to known results in the Mathlib library. Some are intermediate lemmas. Others are genuinely substantial: bounds on torsion subgroups of elliptic curves over number fields, explicit Frey–Mazur uniformity results, conditional consequences of the abc conjecture.

These weren't published. They were proved, verified, and held back. That may reflect legitimate caution—independent corroboration first, announcement second—or it may reflect the same dynamics that prompted the condemnation letter. Either way, the existence of a backlog of verified, unannounced results is a new kind of situation. Mathematical results have always existed in draft, but not usually with machine-checkable proofs already in hand.

## What norms would help

The condemnation letter asks the Lean community not to process the obfuscated code. That seems counterproductive—refusing to verify correct mathematics punishes the field more than it punishes Alpöge. The more useful demand is that any AI-assisted proof release that seeks community recognition come with enough human-readable structure to allow at least partial conceptual understanding: what are the key lemmas, what is the high-level strategy, what prior work does it depend on?

The OpenAI manuscripts, whatever their other flaws, at least attempt this—they're papers with introductions, proof sketches, and theorem statements in ordinary mathematical notation, alongside the Lean files. The DeepMind math team has been explicit that they treat the natural-language writeup as a first-class output, not an afterthought.

Formal verification and human understanding are not in conflict. The problem is treating them as a forced choice—as though the only options are "here are 14.5 million lines of verified code with random names" and "here is nothing at all." There's a wide space of practice between those extremes, and the field is going to have to settle somewhere in it.

This dispute is early. The mathematics community hasn't yet built consensus around what AI-assisted proof publication should look like, because it didn't need to until this year. It needs to now.
