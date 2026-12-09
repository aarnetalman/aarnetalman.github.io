---
title: "Path Grammars: incremental syntax with phrase structure"
date: 2026-12-03
excerpt: People process sentences word by word, but phrase-structure grammars ignore the order in which a tree is built. Our new paper introduces Path Grammars, which build phrase-structure trees in the order the words are heard.
categories: [Research]
---

# Path Grammars: incremental syntax with phrase structure

Stergios Chatzikyriakidis and I have a new preprint on arXiv: [Path Grammars: Separating Surface Order from Structure in Incremental Syntax](https://arxiv.org/abs/2612.06231). The idea has a long history: the original formulation of Path Grammars goes back to 2006 and was developed in collaboration with Wilfried Meyer-Viol. In this paper we work out the theory in full, with machine-checked proofs.

## Two views of syntax

Human sentence processing is incremental. When we listen to someone, we do not wait for the end of a phrase before we start interpreting it: each word is integrated into a connected interpretation as soon as it is heard. Some grammar formalisms take this seriously and model syntax as the left-to-right growth of a tree.

Standard phrase-structure grammars take a different view. A context-free grammar tells you which trees are well-formed, but the order in which the rules are applied plays no role. The tree for *Bill likes Mary* can be built top-down, bottom-up, or in any other order, and the grammar does not care.

A second problem is that natural language routinely separates where a constituent is heard from where it is interpreted. In topicalisation, as in *Bill, Mary likes*, the object is heard first but interpreted after the verb. In a relative clause, as in *The man who Mary saw laughed*, the noun phrase *the man* is shared between two clauses. Phrase-structure grammars usually relate the two positions indirectly, through movement, empty traces or co-indexation, often with a separate step that reconstructs the displaced constituent in its canonical position.

Path Grammars sit between the two traditions. They keep the rules of a context-free grammar, but give them a derivational semantics in which words are produced in the order they are heard, and in which the structure that is built can differ from the surface order.

## How a Path Grammar works

A Path Grammar has the same rules as a context-free grammar in Chomsky normal form, but each binary rule is written with one daughter in brackets:

- S → [VP] NP
- VP → [NP] V

When S is rewritten, the left daughter (NP) is expanded immediately, and its right sister (VP) is put on a stack to wait. A derivation therefore follows a path from the root down to the leftmost word. When the left part is finished, the waiting sister is taken off the stack and expanded in the same way.

For *Bill likes Mary*, the derivation goes like this. S puts VP on the stack and moves to NP, which produces *Bill*. At this point we already have a connected partial tree: *Bill* is the subject, and a VP is predicted to its right. The VP is then taken off the stack, puts its object NP on the stack, and produces *likes*. Finally the object NP produces *Mary*, and the tree is complete: (Bill, (likes, Mary)).

Two things are true at every step. The words come out in surface order, and the words produced so far always form a connected piece of the final tree, with the stack recording exactly which constituents are still predicted.

## The first result: nothing lost, nothing gained

The first theorem is that this way of deriving trees changes nothing about what the grammar generates. A Path Grammar derives exactly the unlabelled derivation trees of the context-free grammar it is based on, and emits the words in surface order. So Path Grammars generate exactly the context-free languages.

That might sound like a modest result, but it is the foundation for everything else. The value of the formalism lies in its explicit item structure: the stack records which constituents are predicted, and the focus records how far the current path has got. This separation lets us state displacement and adjunction directly as local rewrite rules.

## Displacement without reconstruction

The first extension adds slashed categories, adapted from Generalised Phrase Structure Grammar. A category like VP/NP is a VP that is missing an NP. In our version, the slash also carries the actual term for the missing constituent.

For *Bill, Mary likes*, the derivation produces *Bill* first and carries it along in the slash annotation: S/NP[Bill], then VP/NP[Bill], and so on, until it reaches the object position, where *Bill* is placed. The words come out as *Bill Mary likes*, but the tree that is built is (Mary, (likes, Bill)), with *Bill* in the object position. The filler is built once, when it is heard, and no separate reconstruction step is needed.

This matters for phenomena that depend on the canonical position, such as binding. In *Himself, John likes*, the reflexive must be bound by *John*. The Path Grammar builds the term (John, (likes, himself)), where *John* c-commands the reflexive, so the binding condition can be checked directly on the term.

The second extension handles relative clauses with linked trees: an adjunct is built as a separate tree that contains a copy of its host. For *The man who Mary saw laughed*, the relative clause is built with a copy of *the man* in the object position of *saw*, and linked to the main clause.

The important result is that neither extension increases the formal power of the grammar. Extended Path Grammars still generate context-free languages, recognisable in cubic time. What changes is the structure assigned to the sentence, and we characterise exactly which structures the extensions build.

## Beyond context-free: Swiss German

Natural languages are not, in general, context-free. The classic evidence comes from the cross-serial dependencies of Dutch and Swiss German. In the Swiss German subordinate clause below (adapted from [Shieber 1985](https://doi.org/10.1007/BF00630917)), each verb requires a particular case on one of the preceding noun phrases, and the noun phrases appear in the same order as the verbs that select them:

> das mer d'chind em Hans es huus lönd hälfe aastriiche<br>
> that we the children Hans the house let help paint<br>
> 'that we let the children help Hans paint the house'

*lönd* ('let') goes with *d'chind*, *hälfe* ('help') with *em Hans*, and *aastriiche* ('paint') with *es huus*. The dependencies cross, and no context-free grammar can generate this pattern in general.

Our final extension lets a slashed category carry a stack of pending fillers instead of just one. This makes the formalism mildly context-sensitive: the languages it generates are linear indexed languages, recognisable in polynomial time, and it generates the Swiss German cross-serial dependencies with every noun phrase placed as the argument of its own verb. What I find most elegant about this is where the crossing comes from. It is not stipulated with extra indices. It arises from the interaction of two stacks: the filler stack and the control stack that drives the left-to-right derivation.

## A trade-off in one architecture

Put together, the depth of the filler stack offers a choice between efficiency and coverage within a single derivation architecture:

- **No fillers**: plain context-free derivation trees.
- **One pending filler per category**: richer structures for displacement and relative clauses, still with cubic-time recognition.
- **A stack of fillers**: cross-serial dependencies, at the cost of polynomial (O(n⁶)) recognition.

In every case, words are produced in surface order and fillers are placed in their canonical positions.

## Machine-checked

The correspondence theorems, the incrementality results, the linear indexed upper bound and the Swiss German example are all mechanised in the Rocq proof assistant, with no additional axioms. The development is [available on GitHub](https://github.com/StergiosCha/path-grammars-rocq).

## What's next?

Several questions remain open. Are the languages of stacked-slash Path Grammars exactly the linear indexed languages, or a proper subset? The terms built for verb clusters record which noun phrase belongs to which verb, but not how the clauses are embedded: how should a compositional semantics recover that? And can an incremental parser exploit the left-to-right derivation order to do better than the general O(n⁶) bound for grammars of practical interest?

I am also interested in two further directions. The terms built during a derivation are a natural interface to compositional semantics: interpreting them as they are built would produce meanings incrementally, word by word. And the depth of the control stack gives a measure of memory load during processing, which could be tested against other parsing strategies and against human reading-time data.

[Paper](https://arxiv.org/abs/2612.06231) · [PDF](https://arxiv.org/pdf/2612.06231)
