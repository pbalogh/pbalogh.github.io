---
layout: post
title: "Session 29: A Diagonal That Escapes the List"
date: 2026-12-20 08:24:18 -0500
intro: A binary operation combines two inputs, and a diagonal argument changes the question.
book: conceptual-mathematics
series: Conceptual Mathematics Part IV
permalink: /conceptual-mathematics/diagonal-arguments/
---

**Read alongside:** Session 29, printed pages 302–312, of the second edition of *Conceptual Mathematics*.

A **binary operation** on a set $$X$$ is a map $$X\times X\to X$$. Addition on the integers is one example. A map $$X\times A\to X$$ is instead an action-shaped operation: an element of $$A$$ acts on an element of $$X$$. It becomes a monoid action only if the appropriate identity and associativity laws hold.

```ts
const add = (a: number, b: number): number => a + b;
const diagonal = <T>(x: T): readonly [T, T] => [x, x];
```

The **diagonal map** sends $$x$$ to $$(x,x)$$. In a pure mathematical model, composing an operation with the diagonal feeds it the same input twice. JavaScript `number` is not the mathematical set of integers, and floating-point addition has its own rules.

## A list of subsets can't catch them all

Suppose we try to name every subset of a set $$X$$ using elements of $$X$$. For each $$x\in X$$, write $$S_x$$ for the subset named by $$x$$. Now define a new subset:

$$D=\{x\in X\mid x\notin S_x\}.$$

Could $$D$$ be on our list, say $$D=S_d$$? Ask whether $$d$$ is in $$D$$. By the definition of $$D$$, it is there exactly when it is *not* in $$S_d$$. But $$S_d$$ is supposedly $$D$$. Either answer contradicts itself.

So no function $$X\to\mathcal P(X)$$ can be surjective. This works even for an infinite $$X$$, and doesn't require us to finish inspecting a list. The argument constructs a subset that differs from every named subset at its own index.

The move is worth noticing: take a proposed all-inclusive naming scheme, look along the diagonal, and systematically differ there. The code analogy can make the construction feel familiar, but TypeScript's type system and runtime are not a model of *all* mathematical subsets or functions.
