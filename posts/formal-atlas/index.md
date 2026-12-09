---
title: "The Formal Atlas: formalising formal semantics"
date: 2026-11-14
excerpt: What happens when semantic theories are implemented in a proof assistant? Our new paper presents the Formal Atlas, a system for formalising semantic accounts, checking their predictions and comparing them.
categories: [Research]
---

# The Formal Atlas: formalising formal semantics

Stergios Chatzikyriakidis and I have a new preprint on arXiv: [Formalizing Formal Semantics: The Formal Atlas](https://arxiv.org/abs/2611.19509). It presents the [Formal Atlas](https://github.com/StergiosCha/formal_atlas_of_semantics), a system for studying natural language semantics with proof assistants.

## Why formalise semantics?

Formal semantics is, in principle, the most precise part of linguistics. Theories are stated in logic, and their predictions are supposed to follow from their definitions. In practice, though, most semantic analyses live on paper. Their predictions are argued for by hand, assumptions are sometimes left implicit, and comparing two accounts of the same phenomenon means reading both carefully and hoping that the notation lines up.

Mathematics has faced the same problem, and part of it has moved to proof assistants. [Hales and colleagues](https://doi.org/10.1017/fmp.2017.1) verified the proof of the Kepler conjecture with them, and Lean's mathlib lets new work build directly on shared definitions and theorems. The idea behind the Atlas is to apply the same approach to semantics. This continues a programme with a long history: Ranta's type-theoretical grammar, the use of Coq (now Rocq) for natural language inference, and Stergios's earlier work with Zhaohui Luo on [proof assistants for natural language semantics](https://doi.org/10.1007/978-3-662-53826-5_6).

What makes this hard is that different semantic frameworks do not even build the same kind of objects. Some produce truth conditions, others information updates, dependent types or probability distributions. There is no single shared ontology to translate everything into. What we can do in every framework is spell out the definitions, the inferences an account gives rise to, and how accounts relate to each other, and have a machine check all three.

## What the Atlas is

The Atlas connects three things: records of the source papers, formal developments of their theories in Rocq, and an interactive web application. A reader can start from a source paper, a comparison or a guided example, and see the claim, its recorded assumptions and the full Rocq source side by side. There is no need to reconstruct a theorem from its prose description. A private-copy editor lets you change definitions or proofs, step through the goals and compile the file.

At the revision reported in the paper, 230 surveyed entries are linked to formal descriptions, comparisons and assessments, 43 of them with Rocq files. We are careful to keep two things apart: how explicit a source is, and how far its implementation has progressed. A surveyed paper is not the same as a completed formalisation, and even a compiled development still needs independent human review against the source.

## A classic puzzle, checked by machine

The main case study is Montague's PTQ, together with Gallin's reformulation of it. PTQ has three layers: grammar rules produce English analyses, a translation maps them to Intensional Logic, and meaning postulates restrict the admissible models. It is easy to check that a formula is interpreted correctly without checking its connection to the grammar or to those restrictions, so we keep the layers separate and prove that two independently defined routes to an interpretation agree.

Take Montague's famous temperature puzzle. Do these two sentences entail the third?

1. The temperature is ninety.
2. The temperature rises.
3. Ninety rises.

Intuitively not, and Montague's analysis explains why: *the temperature* denotes a concept whose value changes over time, while *ninety* is constant. The two agree at the present moment but are not the same concept, and *rises* is a predicate of concepts. In the Atlas this is not just an argument on paper. The countermodel theorem starts from the English syntax trees, proves the translated premises true and the conclusion false, and shows that the model satisfies all nine implemented families of meaning postulates. It is therefore a genuine countermodel for the interpretations PTQ allows.

Formalisation also keeps us honest. Our first encoding of PTQ got two clauses of the source wrong, and the proofs still went through in both cases. The errors only became apparent when we checked the development against Montague's text. This is a good illustration of why compiled proofs alone are not enough: a verified proof of the wrong definition answers the wrong question.

## Comparing theories: what is preserved?

Once theories are implemented, we can ask what it means for two of them to agree. Agreement on truth conditions? On discourse referents? On structured objects of a particular type? These are different questions, and the Atlas contains examples where mixing them up gives the wrong answer.

Consider *The king did not eat lunch* in Heim's file change semantics. If the presupposed king is accommodated locally, inside the negation, or globally, in the outer context, the resulting file can be true in the same model. But only global accommodation lets a later pronoun refer back to the king. Truth conditions alone cannot settle whether the two policies are the same.

The formalisations also find problems in printed claims. Our development of Dynamic Predicate Logic gives counterexamples to some claims as stated by Groenendijk and Stokhof: for example, disjunction is not idempotent for existential updates, because *φ or φ* tests whether *φ* can succeed but does not keep the new variable assignment. The law holds when restricted to tests, and we prove that version. Other modules compare type-theoretic frameworks (TTR, Modern Type Theories and Dependent Type Semantics) and Kratzer's modality.

## Beyond truth conditions

Semantic results do not have to be truth values. The Atlas also includes a finite Rational Speech Act (RSA) model, where a pragmatic listener reasons about a speaker who chooses between *none*, *some* and *all*. With exact rational arithmetic instead of sampling, we can prove the exact numbers. With two objects, a literal listener who hears *some* finds the world where one object has the property and the world where both do equally likely. The pragmatic listener, reasoning that a speaker in the second world would have said *all*, assigns them probabilities 3/4 and 1/4: the scalar implicature, computed and verified. There is also a DisCoCat fragment for distributional semantics, and, perhaps most surprisingly, a source-inspired formalisation of an idea from Derrida's *Signature Event Context*. The point of the last one is that useful ideas can be formalised and checked even when they come from traditions sceptical of formalisation.

## Language models, in both directions

Language models helped with building the Atlas: formulating definitions, searching for declarations, and constructing and repairing proofs. A resource of this scope would have been hard for a single developer to build otherwise. But the important design principle is the distinction between a proof and a description. A model can propose a Rocq fragment, and the proof assistant checks it, but a model's label does not show that the theorem it proved expresses the claim the user had in mind.

The connection also runs the other way, and this is where it meets my own research. My work on generalisation and data corruption in natural language inference asks whether benchmark success reflects the inference a model has actually learned (see my [previous post](/posts/shortcuts-or-memorisation.html)). Formal resources let us build controlled inference problems where a proof or a countermodel is available. We propose comparing model-only, retrieval-assisted and proof-supported systems on such problems, using changes that preserve the inference and changes that reverse it. Doing this properly requires measuring translation and proof search separately: a failure to find a proof shows neither that the conclusion is false nor that the pair is neutral.

## Research and teaching

The Atlas is also meant for teaching. Students can work out a prediction on paper, then inspect the formal development, change an assumption and look for a proof or a countermodel. Research students can continue a development directly. In each case, a successful check has to come with an explanation of the semantic result.

## What's next?

The immediate work is independent reviews of the formalised sources, more detailed comparisons, connections to Bayesian semantics, and wider coverage. We also want to compare the Atlas with Linglib, a related programme in Lean that builds a shared library of machine-checked linguistic analyses. And for my part, I am most interested in using these resources to build better evaluations of language models, where we know exactly what the right answer is and why.

[Paper](https://arxiv.org/abs/2611.19509) · [PDF](https://arxiv.org/pdf/2611.19509) · [Formal Atlas on GitHub](https://github.com/StergiosCha/formal_atlas_of_semantics)
