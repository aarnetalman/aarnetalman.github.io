---
title: "The Formal Atlas: formalising formal semantics"
date: 2026-11-14
excerpt: A new paper with Stergios Chatzikyriakidis presents the Formal Atlas, a system for formalising semantic theories, checking their predictions and comparing them.
categories: [Research]
---

# The Formal Atlas: formalising formal semantics

Stergios Chatzikyriakidis and I have a new preprint on arXiv: [Formalizing Formal Semantics: The Formal Atlas](https://arxiv.org/abs/2611.19509).

## The idea

Formal semantics is full of precise theories that are rarely checked mechanically. An analysis is stated in a paper, its predictions are argued for by hand, and comparing two accounts of the same phenomenon means reading both carefully side by side. What would change if these theories were implemented, so that their predictions could be checked and the theories compared directly?

The Formal Atlas is a step in that direction. It links the original sources to formal developments of the theories, and an interactive application lets researchers inspect the proofs and modify supported Rocq files.

## What the paper covers

Montague's PTQ and Gallin's reformulation are the main case studies. From there the paper moves to comparisons between dynamic and type-theoretic accounts, and to Rational Speech Act models and distributional semantics. We also discuss what it takes to formalise analyses that were never stated fully explicitly, and how AI can help, both in building these resources and in inference systems that use them.

For me this connects directly to evaluation. If we want to test whether language models handle a semantic phenomenon, a formalised theory of that phenomenon gives us a precise account of what the right answer is, and why.

[Paper](https://arxiv.org/abs/2611.19509) · [PDF](https://arxiv.org/pdf/2611.19509) · [Formal Atlas on GitHub](https://github.com/StergiosCha/formal_atlas_of_semantics)
