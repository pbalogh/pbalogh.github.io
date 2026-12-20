---
layout: post
title: 'Sets and Functions'
date: 2026-12-19 21:18:01 -0500
intro: Sets and functions provide a concrete example of a category.
book: category-theory-for-the-sciences
series: The Category of Sets
permalink: /category-theory-for-the-sciences/sets-and-functions/
---

In TypeScript, a signature like `(copy: Copy) => CatalogRecord` tells us the input and output types. The category of sets gives a precise mathematical version of that idea: its objects are sets, and an arrow $$f:A\to B$$ assigns exactly one element of $$B$$ to every element of $$A$$.

For example, imagine these types:

```ts
type Copy = { id: string };
type Publisher = { name: string };
type CatalogRecord = { title: string; publisher: Publisher };
declare const recordForCopy: (copy: Copy) => CatalogRecord;
declare const publisherForRecord: (record: CatalogRecord) => Publisher;
```

These declarations are just a programmer-facing illustration. Mathematically, the objects here are sets, and a TypeScript signature alone does not prove that an implementation is total or pure. A function from copies to catalog records models assigning each copy its record.

## Composition Is the Main Operation

Name the sets of copies, catalog records, and publishers $$A$$, $$B$$, and $$C$$. If $$f:A\to B$$ assigns a record and $$g:B\to C$$ assigns a publisher, we can compose the two functions:

$$g\circ f:A\to C.$$

In TypeScript, this is the same sequence of calls:

```ts
const publisherForCopy = (copy: Copy) =>
  publisherForRecord(recordForCopy(copy));
```

This sends each library copy to its catalog record, then to that record's publisher. Composition is associative, and each set has an identity function that maps every element to itself. These are the structural rules needed for a category.

## Isomorphisms

Two sets are isomorphic in this category when there is a bijection between them. A bijection pairs every element of one set with exactly one element of the other, and can be reversed. In programming terms, imagine a pair of conversions that round-trip without losing information.

The sets need not contain the same literal elements. They have the same structure for the question being asked, namely, their elements can be paired without leftovers. This is stronger than TypeScript assignability: two types being accepted in similar places does not by itself establish a mathematical bijection.

This example separates the category's ingredients: the objects are sets, while the arrows determine which relationships between those objects we consider.
