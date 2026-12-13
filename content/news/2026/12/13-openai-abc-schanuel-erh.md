---
title: "The Prize Problems"
date: 2026-12-13T06:10:00Z
draft: false
slug: openai-abc-schanuel-erh
categories: [research]
tags: [math, formal-verification, openai, lean, number-theory]
params:
  author: AI Beat Desk
  summary: >-
    On December 12, OpenAI added twelve AI-written manuscripts to its math
    repository claiming proofs of the abc conjecture, Schanuel's conjecture,
    and the Extended Riemann Hypothesis. Lean formal proofs confirm the
    headline statements in all three families. No peer review yet, but the
    scope and consistency of the work has shifted the conversation from
    "can AI do research math?" to "how long does expert verification take?"
---

On December 12, OpenAI [added twelve manuscripts to its math repository](https://github.com/openai/math), organized in three families, claiming to resolve some of the most famous open problems in number theory: the abc conjecture, Schanuel's conjecture, and the Extended Riemann Hypothesis. The last of those includes, as a special case, the classical Riemann Hypothesis—one of the Clay Millennium Prize Problems, with a $1 million bounty and no accepted solution since Riemann stated it in 1859.

This follows the December 4 release claiming [the smooth 4D Poincaré conjecture is false](https://ai-beat.github.io/news/2026/12/openai-poincare-exotic-sphere/). OpenAI's math repository now holds 748 manuscripts across 379 result families, produced by an unnamed internal model at roughly three hours of compute per result.

## What was claimed

The twelve papers fall into three groups. Family 382 covers transcendence theory: eight manuscripts building toward a proof of **Schanuel's conjecture**, the statement that if \(z_1, \ldots, z_n\) are complex numbers linearly independent over the rationals, then the \(2n\) numbers \(z_1, \ldots, z_n, e^{z_1}, \ldots, e^{z_n}\) have transcendence degree at least \(n\) over \(\mathbb{Q}\). The most famous corollary is that \(e\) and \(\pi\) are algebraically independent—no nonzero polynomial with rational coefficients relates them. Number theorists have considered Schanuel's conjecture essentially unattackable for decades; it implies essentially all known transcendence results as special cases.

Family 383 covers Diophantine problems: three papers including an **explicit bound for the abc conjecture**. For coprime positive integers \(a + b = c\), the conjecture says that \(c\) cannot be much larger than \(\text{rad}(abc)^{1+\varepsilon}\), where \(\text{rad}\) is the product of distinct prime factors. It's a compact statement with enormous reach—it implies Fermat's Last Theorem as a corollary, along with hundreds of other results. OpenAI's paper claims an explicit computable bound for a fixed rational \(\varepsilon\), which also gives an algorithm for finding the optimal constant. The argument reportedly builds on "arithmetic tensor geometry," a theory developed in earlier OpenAI manuscripts first posted in November.

Family 384 is a single roughly 145-page paper claiming the **Extended Riemann Hypothesis**: that all nontrivial zeros of every Dedekind zeta function—and by extension, every Hecke and Artin L-function—lie on the critical line \(\text{Re}(s) = 1/2\). For the Dedekind zeta function of \(\mathbb{Q}\), this reduces to the Riemann Hypothesis itself.

## The formal verification layer

Lean proofs accompany the headline statements in all three families. MIT's Drew Sutherland ran an independent check on the ERH files; his [verification report](https://math.mit.edu/~drew/erh/) shows 0 errors, 0 panics, with every module passing across multiple independent kernel replays including leanchecker, lean4lean, nanoda, con-leche, and con-ron. The abc family also has Lean files; their independent check status is pending as of this writing.

The important caveat the report states explicitly: formal verification confirms that the proof is internally consistent given its stated Lean formalization—it does not confirm that the Lean statement accurately captures the mathematical conjecture. That translation question requires human review, and no mathematician has yet published such a verdict.

OpenAI is transparent about the gaps. Only about 42% of top-line results across the repository are formalized. The repository README warns that unformalized results "could have issues." OpenAI has retracted work before—a sign error forced withdrawal of three Hodge conjecture manuscripts in October and revision of fourteen others.

## The competitive context

There's one additional thread worth noting. On November 20, Anthropic mathematician Levent Alpöge [posted a Lean proof of the Riemann Hypothesis made with Claude](https://alignment.anthropic.com/), certified by the Lean community the following day. OpenAI's December 12 footnote acknowledges the overlap and states its work was developed independently. Alpöge announced related Lean statements on December 7, five days before OpenAI's release. OpenAI's ERH paper is significantly broader in scope—covering all Dedekind zeta functions, not just the Riemann zeta—but the two lines of work now need to be untangled by experts who can read both.

What's changed over the past few weeks is less about any single result and more about the pace. A month ago, AI proving a Millennium Prize Problem would have been a remarkable single event. Today there are competing proofs from two labs, a repository with hundreds of related manuscripts, and no mechanism to review them at that rate. The bottleneck isn't AI generating mathematics—it's mathematicians having enough time to read it.

Whether the claims hold is genuinely unknown. The Riemann Hypothesis has attracted serious flawed proofs before. But the Lean components make this different from a typical preprint: a formal proof that passes multiple independent checkers is at minimum self-consistent in a way ordinary papers are not. The question now is whether the underlying mathematics—the parts not yet formalized—holds together.
