---
layout: post
title: "Article V and Sessions 30–31: A Space of Maps"
date: 2026-12-20 08:24:19 -0500
intro: Currying turns a map of two inputs into a map that produces maps.
book: conceptual-mathematics
series: Conceptual Mathematics Part V
permalink: /conceptual-mathematics/map-objects/
---

**Read alongside:** Article V and Sessions 30–31, printed pages 313–334, of the second edition of *Conceptual Mathematics*.

In sets, $$Y^X$$ means the set of all functions from $$X$$ to $$Y$$. If $$X$$ has two elements and $$Y$$ has three, there are $$3^2=9$$ such functions. But a categorical **map object**, also called an **exponential object**, is defined by a property, not simply by counting functions.

For objects $$X$$ and $$Y$$, an exponential $$Y^X$$ comes with an **evaluation** map

$$\operatorname{eval}:Y^X\times X\to Y.$$

For every $$f:Z\times X\to Y$$, there must be exactly one $$\widehat f:Z\to Y^X$$ such that evaluating $$\widehat f(z)$$ at $$x$$ gives $$f(z,x)$$. The informal element language illustrates the set case; the universal property itself is an equation of arrows.

```ts
const curry = <Z, X, Y>(f: (z: Z, x: X) => Y) =>
  (z: Z) => (x: X) => f(z, x);

const evaluate = <X, Y>(f: (x: X) => Y, x: X): Y => f(x);
```

In the pure, total model, `evaluate(curry(f)(z), x)` agrees with `f(z, x)`. JavaScript functions can capture mutable state, throw, or fail to terminate, and function identity isn't mathematical extensional equality. Treat the code as a useful sketch, not a proof that TypeScript forms the category of sets.

## Product versus map object

A product packages *two incoming maps* into one map. An exponential packages a map *out of a product* into a map whose result is itself a map. Both are defined by a unique correspondence, but their arrows face different ways.

Not every category with products has exponentials. A category with a terminal object, binary products, and the required exponential objects is **cartesian closed**. In such a category, the currying correspondence is natural and supports familiar-looking exponent laws, interpreted up to the appropriate isomorphism.

In structured categories, a map object may need extra structure of its own. Don't assume its underlying values are simply all structure-preserving maps in the same way they are for sets. The universal property is the reliable starting point.
