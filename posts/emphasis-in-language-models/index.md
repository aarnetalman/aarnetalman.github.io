---
title: Language models know more about emphasis than they tell
date: 2026-11-19
excerpt: How much do language models know about which words a speaker emphasises? Our new paper finds that they represent more than they report when asked, and that the rest has to be heard.
categories: [Research]
---

# Language models know more about emphasis than they tell

Stergios Chatzikyriakidis and I have a new preprint on arXiv: [Language models represent more about emphasis than they can tell you](https://arxiv.org/abs/2611.25808).

## The question

Which words in a sentence carry emphasis depends partly on the text and partly on how the speaker chooses to say it. In earlier work we showed that much of prosodic prominence can be predicted from text alone. That raises three further questions. How much do language models recover about emphasis from text? Can they report it when asked? And what does the speech signal add?

## What we found

We used English speech data with automatically derived word-level emphasis labels, and compared frozen and fine-tuned text models, prompted large language models (LLMs) and speech models on the same words.

The text models all end up within about one point of each other, at best 68.8% on the three-way task, and they tend to make the same errors. With the prompts we tested, the LLMs did no better than a baseline that predicts each word's most frequent label, even with 500 examples in the prompt. Their answers do carry some contextual information, but less than linear probes find in their internal representations, and the gap remains when we recalibrate the answers or ask the question differently. The best speech model reaches 84.7%.

## Why it matters

Our reading is that text determines only part of the emphasis, and the rest has to be heard. Language models encode what the text determines, but prompting reveals only part of it. This is also a caution for evaluation more generally: what a model says when asked is a lower bound on what it represents.

[Paper](https://arxiv.org/abs/2611.25808) · [PDF](https://arxiv.org/pdf/2611.25808)
