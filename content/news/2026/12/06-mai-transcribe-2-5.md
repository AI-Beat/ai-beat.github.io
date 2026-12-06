---
title: "MAI Transcribe 2.5: Sharp Gains in Multilingual ASR"
date: 2026-12-06T06:13:00Z
draft: false
slug: mai-transcribe-2-5
categories: [models]
tags: [speech, asr, microsoft, multilingual]
params:
  author: AI Beat Desk
  summary: >-
    Microsoft's MAI Transcribe 2.5 cuts word error rate by 23% relative to its
    predecessor, tops FLEURS across 64 languages, and processes an hour of audio
    in under six seconds—while adding 10,000-keyword domain biasing for enterprise use.
---

[MAI Transcribe 2.5](https://microsoft.ai/news/mai-transcribe-2-5/), released December 3, is Microsoft's latest speech recognition model, and the benchmark numbers it posts are specific enough to be worth looking at directly.

On FLEURS—the standard multilingual ASR evaluation—it reaches 4.5% average word error rate across 64 languages, ranking first. On David AI's 21-language benchmark of unscripted conversational speech, it ranks first again. On WildASR, which tests in-the-wild audio conditions, it posts the lowest error rate among tested models. Word error rate is down 23% relative to MAI Transcribe 2 across the 60 languages the previous version already supported.

The diarization numbers are more striking: Word Diarization Error Rate—the combined error of getting both the words and the speaker identities right—dropped 66% in complex multi-speaker meeting scenarios compared to its predecessor. Diarization has historically been where general ASR models fall apart in real enterprise settings, so a 66% improvement there is not incremental.

Speed is the other headline. The model processes an hour of audio in under six seconds, which Microsoft says is 7.5× faster than Scribe v3 and 8.7× faster than GPT-Transcribe. These are wall-clock numbers, not theoretical throughput—and faster-than-realtime processing at this scale matters for anyone running high-volume pipelines where latency is a cost driver.

One capability worth noting separately: the model supports up to 10,000 keywords for biasing. In practice, this means you can feed it a list of product SKUs, medication names, internal codewords, or technical jargon, and it will preferentially recognize those terms when the phonetics are ambiguous. General models trip on domain vocabulary because training corpora don't include it. Biasing doesn't require fine-tuning or domain adaptation—you inject the keyword list at inference time. For healthcare or logistics applications where transcription accuracy on specialized terms is what actually matters, this matters more than top-line WER.

Pricing is $0.10 per hour of audio, which is competitive for a model at this performance level. It's available through Microsoft Foundry, OpenRouter, Microsoft Labs, and Vercel.

The ASR space has become genuinely competitive in the past year—Whisper-class models, ElevenLabs Scribe, Google Chirp 3, and now MAI Transcribe 2.5 all making legitimate claims to accuracy leadership across different benchmark sets. MAI Transcribe 2.5's particular profile—multilingual breadth, strong diarization, keyword biasing, and fast inference—positions it well for enterprise transcription work where the domain vocabulary problem is otherwise the bottleneck.
