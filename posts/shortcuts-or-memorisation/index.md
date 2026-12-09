---
title: Shortcuts or memorisation?
date: 2026-11-12
excerpt: Language models keep much of their accuracy on NLI benchmarks after every noun is removed. Is that because they have seen the benchmarks before? Our new paper finds that the answer lies in the data, not in memorisation.
categories: [Research]
---

# Shortcuts or memorisation?

Stergios Chatzikyriakidis and I have a new preprint on arXiv: [Shortcuts or Memorisation? Revisiting Data Corruption in Natural Language Understanding with Large Language Models](https://arxiv.org/abs/2611.16843). It returns to a question from my PhD thesis and asks it again for the current generation of models.

## Where this started

A few years ago, in two papers ([Talman et al. 2021](https://aclanthology.org/2021.nodalida-main.28), [2022](https://aclanthology.org/2022.starsem-1.20)), we took fine-tuned encoders such as BERT and RoBERTa and tested them on corrupted versions of natural language inference (NLI) and other GLUE benchmarks. We removed entire word classes, for example every noun or every verb, or shuffled the words, and then checked how much of their accuracy the models kept.

The results were striking. On MNLI, the models kept much of their accuracy even when the input had lost the words a human reader would need to make sense of it. Let us take a simple example. Does the first sentence entail the second?

1. A man is playing his violin on the street.
2. A man is making music outside.

Most people would say yes. Now remove all the nouns:

1. A is playing his on the.
2. A is making.

It is no longer clear what the right answer is, and in our human study, readers found many such items difficult or impossible to label. Yet the models still did well above chance on them. If a model can answer without the words that carry the meaning, what exactly is the benchmark measuring?

## A new question for a new generation of models

Large language models (LLMs) bring a further complication. They are trained on web-scale corpora that may well contain the benchmarks themselves, and they are usually evaluated without any task-specific training. If an LLM keeps its accuracy on a corrupted MNLI item, there are two possible explanations:

1. **Memorisation**: the model recognises the item, even in its corrupted form, because it saw it during pre-training.
2. **Shortcuts**: the item can be solved from superficial cues that survive the corruption, such as negation words in the hypothesis. These annotation artefacts in crowdsourced NLI data have been known since the work of [Gururangan et al. (2018)](https://aclanthology.org/N18-2017/) and [Poliak et al. (2018)](https://aclanthology.org/S18-2023/).

The nice thing about these two explanations is that they make different predictions. If memorisation is the cause, items that appear in the pre-training data should be more robust than items that do not. If shortcuts are the cause, items that can be solved from the hypothesis alone should be more robust, whether or not the model has seen them, and that advantage should disappear when the words carrying the cues are themselves removed. So we tested both.

## What we did

We first reproduced our earlier encoder results, getting within a point of the published numbers on MNLI. We then ran the same corruption experiments on eight LLMs: four open-weight models (Qwen3.8-27B, Muse Glimmer 30B, and OLMo 3 7B and 32B, whose pre-training data are public), and four hosted models (GPT-4o, DeepSeek-V4-Pro, Mistral Large 3 and Grok 4.7). We evaluated them on GLUE and on the three rounds of ANLI, a benchmark built adversarially to remove the kind of cues MNLI is known for.

One technical detail turned out to matter. When you corrupt the input, LLMs do not only lose information, they also start preferring one answer. Without nouns, one of the models gave the same label to 96–99% of the items on some tasks. Raw accuracy therefore underestimates how much a model still knows, so we corrected for this answer bias before comparing systems.

## The gap is in the data, not the model

The first result is that every system that answers directly behaves in the same way. Without nouns, the LLMs keep 36–72% of their above-chance performance on MNLI, but only 14–29% on ANLI. A fine-tuned RoBERTa model shows exactly the same contrast (72% against 24%), and model size makes little difference: OLMo 3 7B and 32B, trained on the same data, keep 68% and 70% on MNLI without nouns. The only exception is Grok 4.7, the one model that reasons before answering, which keeps about as much on ANLI as on MNLI.

When models of very different kinds, sizes and training regimes all show the same gap between two benchmarks, the more likely explanation is that the gap lies in the benchmarks.

## No sign of memorisation

We then looked for contamination in three ways: asking a model to recover masked words from benchmark items, measuring how likely the models find the rarest tokens in each item, and, for OLMo, counting exact 13-gram matches in its public pre-training data.

The counts were revealing, though not in the way the memorisation account predicts. The source texts of ANLI are well represented in OLMo's pre-training data (about 70% of the premises in ANLI rounds 1 and 2, against 21% for MNLI), because ANLI is built from Wikipedia. The benchmark items themselves, however, rarely appear. And crucially, items whose text was found in the pre-training data lost just as much under corruption as items whose text was not. Of 80 comparisons, only 7 had confidence intervals excluding zero, with differences in both directions. Exposure does not buy robustness.

## The shortcuts are there

The shortcut account, in contrast, holds up. Following Gururangan et al., we trained a simple hypothesis-only classifier and split the MNLI items into those it gets right (easy items) and the rest (hard items). For the three open models most robust on MNLI, the easy items lose clearly less accuracy under corruption: for OLMo 3 32B, 7.5 points less without nouns, 10.2 points less with shuffled words and 18.1 points less when the premise is removed entirely.

The one corruption that reverses this pattern is the one that keeps only nouns and verbs. That is also the only corruption that removes function words, including *not*, *no* and *never*, which are the strongest hypothesis-only cues in MNLI. Take the cues away and the easy items lose their advantage.

## The strongest test: items no model has seen

Contamination checks can only go so far, especially for hosted models whose training data are unknown. So we built 368 new NLI items that no model could have seen. The premises come from Wikipedia articles and current-events pages written after 1 September 2026, and the hypotheses were written in two styles: following MNLI's original annotation instructions, or with instructions that rule out the best-known cues. Fourteen volunteers labelled the items, and we kept only those where everyone agreed with the intended label.

On these fresh items, all eight LLMs show the shortcut pattern. Without nouns, they keep more of their performance on the MNLI-style items (50–75%) than on the cue-free ones (37–57%), close to what they keep on MNLI itself. When only nouns and verbs remain, the order reverses in every model. And this time the hosted models and the reasoning model show the effect too, so they can clearly exploit the same cues.

The fresh items also tell us something important about the models: on the cue-free items, every LLM reaches 93–98% accuracy on clean input. The models can draw the inference when no cue is available.

## What this means

Our results point away from memorisation and towards dataset shortcuts as the reason why familiar NLI benchmarks survive corruption. Robustness to corruption on MNLI tells us more about how its annotators wrote hypotheses than about the models being tested.

This does not mean that the models fail to understand the sentence pairs. It means that on MNLI, understanding the pair is sufficient for a high score but not necessary, and a benchmark on which a cue-based and an inference-based solution score alike simply cannot tell the two apart. As I argued in my thesis, a benchmark score neither confirms nor refutes understanding, which is better seen as a matter of degree. Corruption experiments are most useful not as a test of the model, but as a test of what a benchmark can and cannot distinguish.

## What's next?

There are open questions we would like to answer. The hosted models and the reasoning model show the shortcut effect on the fresh items but not on MNLI itself, and without access to their training data we cannot say why. More broadly, this work feeds into a line of research I am pursuing on formally grounded evaluation: building test items where we know, by construction, what information is needed to solve them, so that we can separate shortcuts, memorisation and inference rather than inferring them after the fact.

Code and aggregate results are available on [GitHub](https://github.com/aarnetalman/shortcuts-or-memorisation), and the fresh items will be released on publication.

[Paper](https://arxiv.org/abs/2611.16843) · [PDF](https://arxiv.org/pdf/2611.16843)
