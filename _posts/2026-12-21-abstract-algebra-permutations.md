---
layout: post
title: "Permutations: Rearrangements With Return Tickets"
date: 2026-12-21 09:00:03 -0500
intro: Rearrangements can be combined, reversed, and sensitive to order.
book: abstract-algebra
series: Abstract Algebra Permutations
permalink: /abstract-algebra/permutations/
---

**Read alongside:** [Chapter 5, Permutation Groups](https://math.libretexts.org/Bookshelves/Abstract_and_Geometric_Algebra/Abstract_Algebra%3A_Theory_and_Applications_%28Judson%29/05%3A_Permutation_Groups), of *Abstract Algebra: Theory and Applications*.

A **permutation** of a set is a reversible rearrangement of its elements. Every element has exactly one destination, and every destination is used exactly once. In the language of functions, it's a bijection from a set to itself.

Here's a rotation and a swap of three labels:

```ts
type Label = "A" | "B" | "C";

const rotation: Record<Label, Label> = { A: "B", B: "C", C: "A" };
const exchange: Record<Label, Label> = { A: "B", B: "A", C: "C" };

const rotate = (label: Label): Label => rotation[label];
const swap = (label: Label): Label => exchange[label];
```

`rotate` sends A to B, B to C, and C back to A. `swap` exchanges A and B while leaving C alone. Neither loses a label, and both can be undone. The type checker ensures each listed destination is a `Label`, but it doesn't prove the destinations are all different.

## Order matters

Let's start with A and try both orders:

```ts
swap(rotate("A")); // "A": rotate first, then swap
rotate(swap("A")); // "C": swap first, then rotate
```

We get different answers. So these two combined rearrangements are different functions, and the order in which we compose them matters. The outer function in each expression runs last.

All the permutations of these three labels form a group under function composition. The identity leaves each label alone; the inverse of a permutation sends each destination back to where it came from. Composition is associative, but this example shows it isn't always commutative.

This is useful preparation for operads: when an operation has several input slots, we may want to rearrange those slots. First we'll get comfortable with the rearrangements themselves, before asking them to do anything more elaborate.
