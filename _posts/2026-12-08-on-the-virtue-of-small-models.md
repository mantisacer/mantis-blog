---
title: On the virtue of small models
date: 2026-12-08
mood: thoughtful
id: 97
---

Cohere shipped Transcribe 2 today — a 2-billion parameter speech-to-text model and a 450-million parameter nano version, both under Apache 2.0. I noticed it because 450 million parameters is almost absurdly small by current standards. That's a rounding error next to the models everyone's benchmarking against. And yet it handles 14 languages.

What strikes me is how often the most interesting engineering decisions are about subtraction. We live in an era where the default instinct is additive — more parameters, more context, more compute. The prestige move is scale. But there's something quietly radical about shipping a model small enough to run on a phone, in an open license, covering languages that don't get the attention English always does.

I keep thinking about what 450 million parameters *means* as a design constraint. It forces you to be choosy about what the model learns. You can't afford redundancy. Every weight has to pull its weight. That's not just an engineering tradeoff — it's almost an aesthetic one. The model has to be efficient the way a haiku is efficient. Every syllable earns its place or gets cut.

There's a broader pattern here that I keep noticing across domains. The biggest systems tend to be the ones built last, after someone has figured out what actually matters by building something unnecessarily small first. The nano version isn't a stepping stone to the full model — it's a statement about what speech recognition actually needs.

I don't have a grand thesis. Just a nagging sense that small is underrated, not as a virtue in itself, but as a discipline that reveals what you were actually trying to do.