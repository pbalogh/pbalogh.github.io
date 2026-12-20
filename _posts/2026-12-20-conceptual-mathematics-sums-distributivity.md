---
layout: post
title: "Sessions 24–26: Sums, Products, and the Rules Between Them"
date: 2026-12-20 08:24:16 -0500
intro: Reverse the arrows in a product to get a sum, then ask what distributes.
book: conceptual-mathematics
series: Conceptual Mathematics Part IV
permalink: /conceptual-mathematics/sums-and-distributivity/
---

**Read alongside:** Sessions 24–26, printed pages 261–283, of the second edition of *Conceptual Mathematics*.

Suppose two proposed products of $$A$$ and $$B$$ both satisfy the product promise. Each gives a unique map to the other that respects the projections. Composing those maps must give the identity, by uniqueness. So products are unique **up to a unique isomorphism compatible with their projections**, not necessarily literally the same object.

## Turn the arrows around

A **coproduct**, often called a categorical sum, consists of an object $$A+B$$ and maps $$i:A\to A+B$$ and $$j:B\to A+B$$. Given $$f:A\to X$$ and $$g:B\to X$$, there must be exactly one $$h:A+B\to X$$ satisfying $$h\circ i=f$$ and $$h\circ j=g$$.

In sets, use a *disjoint* union, even if the original sets overlap. Tags keep the two entrances distinguishable:

```ts
type Choice<A, B> =
  | { kind: "left"; value: A }
  | { kind: "right"; value: B };

const fold = <A, B, X>(f: (a: A) => X, g: (b: B) => X) =>
  (item: Choice<A, B>): X =>
    item.kind === "left" ? f(item.value) : g(item.value);
```

Given a left or right value, `fold` knows which function to apply. In mathematics, uniqueness is about maps agreeing on the whole coproduct, not about two JavaScript objects having the same reference.

## Do the familiar laws survive?

In sets, $$A\times(B+C)$$ is isomorphic to $$(A\times B)+(A\times C)$$. A pair with a tagged choice can be rearranged into a tagged pair. In categories with suitable products and coproducts, there is a standard map in the other direction, but it need not be an isomorphism. **Distributivity** is an additional property, not a free gift from the notation.

For graph products, pair vertices with vertices and edges with edges; graph coproducts keep the two graphs disjoint. The same kind of distributive correspondence works there. In a linear category, the relationship between finite sums and products is different: under the relevant biproduct assumptions, maps can be arranged in matrices and composed by matrix multiplication. “Linear” here is a property of the category, not merely a claim that someone wrote a matrix on a napkin.
