---
layout: post
title: "Sessions 27–28: Universal Constructions and a Stubborn Base Point"
date: 2026-12-20 08:24:17 -0500
intro: Changing the allowed maps can change the arithmetic of objects.
book: conceptual-mathematics
series: Conceptual Mathematics Part IV
permalink: /conceptual-mathematics/pointed-sets/
---

**Read alongside:** Sessions 27–28, printed pages 284–298, of the second edition of *Conceptual Mathematics*.

A universal construction specifies an object by how maps to or from it behave. That's why a product can be recognized by its projections and pairing property, whether its implementation looks like tuples or something else.

A **pointed set** is a set with one chosen element, its base point. A map of pointed sets must send the chosen point of the domain to the chosen point of the codomain. Other elements may also be sent there.

```ts
type Pointed<T> = { values: readonly T[]; base: T };
const preservesBase = <A, B>(a: Pointed<A>, b: Pointed<B>, f: (x: A) => B) =>
  f(a.base) === b.base;
```

This is a little test for a specific representation, not a proof that `values` contains `base` or that JavaScript equality matches the equality of an arbitrary mathematical set.

The one-element pointed set is both initial and terminal: every base-preserving map to it, and every base-preserving map from it, is forced. The empty set cannot be a pointed set because there is no element to choose.

The product uses ordinary pairs, with the pair of base points as its base. The coproduct instead takes a disjoint union and identifies the two base points. Both constructions must satisfy their universal properties *using base-preserving maps*.

## Distributivity can fail

Let $$A$$, $$B$$, and $$C$$ each have two elements, one of them the base point. Then $$A\times B$$ and $$A\times C$$ each have four elements. Their pointed coproduct has $$4+4-1=7$$ elements, because its two base points are identified. But $$B+C$$ has three elements, so $$A\times(B+C)$$ has $$2\cdot3=6$$.

The two results can't be isomorphic as pointed sets: their underlying sets have different sizes. Thus the usual distributive isomorphism fails here. The notation stayed familiar, but the category changed, and the base point has been quietly rearranging the furniture.
