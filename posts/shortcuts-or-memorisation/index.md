---
title: Shortcuts or memorisation?
date: 2026-11-12
excerpt: Language models keep much of their accuracy on NLI benchmarks after the nouns are removed. Our new paper asks whether this is because they have seen the benchmarks, and finds that the answer lies in the data instead.
categories: [Research]
---

# Shortcuts or memorisation?

Stergios Chatzikyriakidis and I have a new preprint on arXiv: [Shortcuts or Memorisation? Revisiting Data Corruption in Natural Language Understanding with Large Language Models](https://arxiv.org/abs/2611.16843).

## The question

In my doctoral work we found that fine-tuned encoders keep a surprising share of their accuracy on natural language inference (NLI) when the input is corrupted, for example when every noun is removed or the words are shuffled. If a model can still label a premise and hypothesis without the words a human reader would need, what exactly is the benchmark measuring?

Large language models (LLMs) raise a further possibility. They have been trained on much of the web, so perhaps they are robust to corruption simply because they have seen the benchmarks before. In this paper we test that explanation.

## What we found

We repeated the corruption experiments with eight LLMs and fine-tuned encoders, on GLUE and on the three rounds of ANLI. Without nouns, every model that answers directly keeps 36–72% of its above-chance performance on MNLI, but only 14–29% on ANLI. The one exception is a model that reasons before answering.

We then looked for a link between exposure and robustness, including exact n-gram counts in the public pre-training data of two of the models, and found none. The strongest evidence comes from 368 new, human-validated items that no model can have seen. On these, all eight models keep more of their performance without nouns when the items are written in MNLI's style than when they are written without its cues. If we remove the function words that carry those cues instead, the advantage reverses.

## Why it matters

Our results suggest that robustness to corruption on familiar NLI benchmarks reflects shortcuts in the datasets rather than memorisation. Such robustness should therefore be read as a property of the benchmark, not as evidence about the model's understanding.

[Paper](https://arxiv.org/abs/2611.16843) · [PDF](https://arxiv.org/pdf/2611.16843)
