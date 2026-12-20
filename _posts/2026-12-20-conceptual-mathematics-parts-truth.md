---
layout: post
title: "Article VI and Sessions 32–33: Parts, Predicates, and Truth"
date: 2026-12-20 08:24:20 -0500
intro: A subset can be described by a predicate, and categories ask how far that idea travels.
book: conceptual-mathematics
series: Conceptual Mathematics Part V
permalink: /conceptual-mathematics/parts-and-truth/
---

**Read alongside:** Article VI and Sessions 32–33, printed pages 335–357, of the second edition of *Conceptual Mathematics*.

Take a set of integers and the subset of even ones. We can describe the subset by listing its members, by an inclusion map, or by a yes/no question. Those descriptions are related, but they aren't identical pieces of notation.

```ts
const isEven = (n: number): boolean => n % 2 === 0;
const selected = [1, 2, 3, 4].filter(isEven); // [2, 4]
```

The array is a finite collection we're filtering, not the set of all integers. And a TypeScript predicate can have side effects or fail to return; here we're imagining an ordinary total mathematical function.

## Parts and inverse images

In a category, a **subobject** of $$X$$ is represented by a monomorphism into $$X$$, with equivalent representatives identified when they differ only by an isomorphism over $$X$$. A monomorphism is left-cancellable: if $$m\circ f=m\circ g$$, then $$f=g$$. For sets, subobjects correspond to subsets.

Given $$f:X\to Y$$ and a subset $$B$$ of $$Y$$, its **inverse image** is the subset of $$X$$ containing exactly those $$x$$ for which $$f(x)\in B$$. There's no claim that $$f$$ has an inverse function. We are pulling a *condition* back along a map:

$$f^{-1}(B)=\{x\in X\mid f(x)\in B\}.$$

For a map $$g:W\to X$$ and a subset $$A$$ of $$X$$, pulling back twice agrees with pulling back along the composite: $$(f\circ g)^{-1}(B)=g^{-1}(f^{-1}(B))$$. The direction reverses, which is why this parts construction is called **contravariant**.

## A truth-value object

For sets, every subset $$A\subseteq X$$ corresponds to a characteristic function $$\chi_A:X\to\{\text{false},\text{true}\}$$. Exactly the members of $$A$$ go to true.

A **subobject classifier** generalizes this: an object $$\Omega$$ with a distinguished true map lets each subobject be recovered, up to its usual equivalence, as a pullback of true along a unique map into $$\Omega$$. The precise pullback condition matters, a mere list of truth values isn't enough.

In other categories, $$\Omega$$ needn't be just two truth values, and the resulting logic needn't be classical. A **topos** packages properties including finite limits, exponentials, and a subobject classifier. The TypeScript word `boolean` is a helpful first picture for the set example, not a universal definition of truth.
