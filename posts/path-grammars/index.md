---
title: "Path Grammars: incremental syntax with phrase structure"
date: 2026-12-03
excerpt: People process sentences word by word, but phrase-structure grammars ignore the order in which a tree is built. Our new paper introduces Path Grammars, which derive trees in surface order.
categories: [Research]
---

# Path Grammars: incremental syntax with phrase structure

Stergios Chatzikyriakidis and I have a new preprint on arXiv: [Path Grammars: Separating Surface Order from Structure in Incremental Syntax](https://arxiv.org/abs/2612.06231).

## The question

People process sentences incrementally, word by word, building an interpretation as they go. Phrase-structure grammars, however, are usually given a semantics in which the order of rule applications does not matter: the same tree can be built in many orders. Can we keep phrase structure but make the derivation itself follow the order of the words?

## Path Grammars

Path Grammars are rewriting systems in which a derivation follows a path through a phrase-structure tree from left to right. At each branching node, one daughter is expanded at once while its right sister waits on a control stack. Words are produced in surface order, and the partial tree stays connected at every step.

The main results are as follows:

- Basic Path Grammars derive exactly the unlabelled derivation trees of context-free grammars.
- Adding slashed categories, which carry filler terms, and linked structures enriches the syntactic structures assigned to sentences while keeping the formalism context-free with cubic-time recognition.
- Letting a slashed category carry a stack of pending fillers makes the formalism mildly context-sensitive. Its languages are linear indexed languages, recognisable in polynomial time, and it generates cross-serial dependencies, as in Swiss German, with every argument in its canonical position. The crossing comes from the interaction of the filler stack and the control stack.

The central theorems and the cross-serial example are mechanised in the Rocq proof assistant.

[Paper](https://arxiv.org/abs/2612.06231) · [PDF](https://arxiv.org/pdf/2612.06231)
