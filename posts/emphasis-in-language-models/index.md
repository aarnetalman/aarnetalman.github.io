---
title: Language models know more about emphasis than they tell
date: 2026-11-19
excerpt: How much do language models know about which words a speaker emphasises? Our new paper finds that they represent more than they report when asked, and that the rest has to be heard.
categories: [Research]
---

# Language models know more about emphasis than they tell

Stergios Chatzikyriakidis and I have a new preprint on arXiv: [Language models represent more about emphasis than they can tell you](https://arxiv.org/abs/2611.25808). It brings together two of my long-standing interests: prosody, and the gap between what a language model represents and what we can find out by asking it.

## Some words stand out

When a sentence is read aloud, some words stand out more than others. Linguists call this prosodic prominence. Much of it is predictable from the text: content words are usually more prominent than function words, new information more than given information, and the last content word of a phrase tends to carry the main accent. But not all of it. The same sentence can be read in different ways depending on what the speaker wants to convey. Compare:

- *I didn't say she took the money.*
- *I didn't say **she** took the money.* (someone else did)
- *I didn't say she took the **money**.* (she took something else)

Dwight Bolinger put it memorably: accent is predictable only if you are a mind-reader. And in our data, two people reading the same text agree on only 77% of the words on a two-way prominent/non-prominent task.

## Where this comes from

In 2019 we released a large dataset of prominence labels for [LibriTTS](https://aclanthology.org/W19-6129), a corpus of English audiobooks, and showed that a fine-tuned BERT model could predict prominence from text better than earlier approaches. The labels were computed automatically from the recordings, by combining pitch, energy and word duration into one signal with the Wavelet Prosody Toolkit.

That design turns out to be very useful now. Because the labels come from the audio, we can evaluate text models, prompted large language models (LLMs) and speech models on exactly the same words and the same labels. And LLMs are now being used to decide which words to emphasise in speech synthesis, so it matters how much they actually know about prominence. Two questions follow. Do their representations encode where the emphasis falls? And if they do, can they tell us?

## What we did

We compared four kinds of systems on the three-way task (non-prominent, prominent, very prominent):

- **Fine-tuned encoders**: BERT, ModernBERT and XLM-R models trained on the task.
- **Probed text models**: seven frozen encoders and eight decoder LLMs from 0.8B to 30B parameters, with classifiers trained on their internal representations.
- **Prompted LLMs**: GPT-4o, DeepSeek-V4-Pro, Mistral Large 3 and Qwen3.8 27B, asked to label every word, with up to 500 examples in the prompt.
- **Speech models**: WavLM, HuBERT, the Whisper encoder and Qwen2-Audio, which hear the recording.

As a sanity check, our reproduction of the 2019 BERT model landed within 0.2 points of the published result.

## One ceiling for all text models

The first finding is that text models hit the same ceiling. If more text and more parameters taught models more about prominence, the largest LLMs should come out ahead. They barely do. Fine-tuned encoders of different sizes and designs end up between 68.5% and 68.8% on the three-way task. Scaling Qwen from 0.8B to 27B parameters moves a linear probe from 65.7% to 66.7%. More training data does not help much either: a probe trained on 5,000 utterances does nearly as well as one trained on all 116,263.

The models also make the same mistakes. For 8.1% of the test words, every text system picks the same wrong label. And a classifier trained on random word vectors, with no pre-trained model at all, reaches 66.6%. Most of what text models learn about prominence can be learned from word identity and the labels alone. Our reading is that the limit lies in the text, not in the models: the text determines only part of the emphasis.

## The model knows more than it says

The second finding is the one that gives the paper its title. A linear probe on Qwen3.8 27B's hidden states reaches 66.7%. The same probe on the model's embedding layer, which sees each word without context, reaches 62.9%. So the contextual representations contain information about prominence beyond the identity of the word.

But when we prompt the same model, it does not report that information. With no examples it reaches 58.6%, and with 500 examples (about 146,000 tokens of prompt) 62.0%, no better than a baseline that simply gives each word the label it most often has in the training data. The commercial models do no better: 60.5% at best on the three-way task.

Is the model simply wrong about where the boundaries between the levels lie? We tried recalibrating its own label probabilities on development data. Accuracy moved from 62.0% to 62.3%. We tried asking differently, which words would be read longest and loudest, or which of two words is more emphasised. Neither beat the original question.

Its answers are not blind to context. Within words that are prominent in some sentences and not others, the prompted model separates the two better than chance, and examples help. But it does so less well than the probe on its own representations, closing only about 63% of the distance between a context-blind baseline and the probe.

What do the prompted models do instead? They seem to apply a rule of thumb about where the main accent goes. GPT-4o gives the highest level to the last word of the sentence 81% of the time, against 32% in the actual readings. A classifier on the model's representations, in contrast, reproduces the proportions of the real labels almost exactly.

A note of caution about what "represents" means here: a linear classifier trained on labelled data can recover the information from the hidden states. That does not mean the model has a concept of prominence that it can use when generating text. The probe is a measuring instrument; the prompt asks the model to report.

## The rest has to be heard

The third finding concerns speech. The best speech model, a classifier on the Whisper encoder, reaches 84.7% on the three-way task, 16.5 points above the best text model on the same words. The gain is largest on content words and on the last word of the utterance, exactly where the speaker has the most freedom. When two speakers read the same text, the speech model follows the speaker it hears.

There is an interesting twist here too. Qwen2-Audio's audio encoder represents prominence better than any text model, but when the instruction-tuned model is prompted with the recording, it reaches only 39.2%, below the majority class. It mostly repeats the words without labels, or marks almost everything as non-prominent. The same pattern again, in a stronger form: represented, but not reported.

How far could a speech model go? Since the labels are a deterministic function of the recording, we re-ran the labelling procedure on public word alignments and recovered the original labels for 91.4% of the words. The best speech model is still 6.9 points below that.

## What this means

The argument of the paper is that text determines only part of the emphasis, and the rest has to be heard. LLMs encode what the text determines, but prompting reveals only part of it.

This connects to a broader point I keep coming back to in my work on evaluation. What a model says when you ask it is a lower bound on what it represents, and how we access a model can matter as much as the model itself. Similar gaps have been found for grammaticality judgements and for truthfulness, and our results add evidence from prosody. For practical applications such as speech synthesis, it also suggests that asking an LLM which words to emphasise is not the best way to use what it knows.

## What's next?

There is more to do on both sides of the gap. On the text side, the interesting question is why the information in the representations does not make it into the answers, and whether other ways of asking could recover it. On the speech side, the labels themselves are an operational definition of prominence; there is no universally accepted definition, and how word-level and phrase-level prominence relate is still debated. Better labels, and more languages, would make the comparison sharper.

The code, the results of every run and the commands that reproduce them are on [GitHub](https://github.com/aarnetalman/prosody-llms).

[Paper](https://arxiv.org/abs/2611.25808) · [PDF](https://arxiv.org/pdf/2611.25808)
