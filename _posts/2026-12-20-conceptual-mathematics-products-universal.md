---
layout: post
title: "Sessions 21–23: A Product Is a Promise"
date: 2026-12-20 08:24:15 -0500
intro: A product combines two objects by answering every compatible pairing request.
book: conceptual-mathematics
series: Conceptual Mathematics Part IV
permalink: /conceptual-mathematics/products-and-universal-properties/
---

**Read alongside:** Sessions 21–23, printed pages 236–260, of the second edition of *Conceptual Mathematics*.

In sets, a pair keeps two things together. If $$A$$ is a set of drinks and $$B$$ a set of snacks, $$A\times B$$ consists of pairs $$(a,b)$$. The projections retrieve the components.

```ts
type Pair<A, B> = readonly [A, B];
const first = <A, B>(pair: Pair<A, B>): A => pair[0];
const second = <A, B>(pair: Pair<A, B>): B => pair[1];
const pair = <X, A, B>(f: (x: X) => A, g: (x: X) => B) =>
  (x: X): Pair<A, B> => [f(x), g(x)];
```

The categorical definition doesn't start by insisting the product is made of tuples. A product of $$A$$ and $$B$$ is an object $$P$$ with projections $$p:P\to A$$ and $$q:P\to B$$ such that, for every object $$X$$ and maps $$f:X\to A$$ and $$g:X\to B$$, there is **exactly one** map $$u:X\to P$$ with

$$p\circ u=f,\qquad q\circ u=g.$$

Existence says a pairing is possible; uniqueness says the projections leave no room for a different pairing with the same results. The code illustrates the construction for pure, total functions between sets. TypeScript doesn't enforce the universal claim.

## Products of structured things

For dynamical systems $$(A,t)$$ and $$(B,u)$$, use pairs of states and step both components: $$(a,b)\mapsto(t(a),u(b))$$. The projections preserve the step, and pairing two structure-preserving maps is structure-preserving.

For directed graphs, a product has pairs of vertices *and* pairs of edges. An edge pair goes from the pair of sources to the pair of targets. This means that moving along a product edge requires an edge in each factor; it isn't a picture where you may always move in only one coordinate.

The book also uses small graphs as shapes for figures and incidence. A map from a one-edge shape picks an edge together with its endpoints; a map from a one-vertex shape picks a vertex. These test shapes can reveal structure that points from the terminal object alone might miss.

“Universal” doesn't mean a construction contains everything in the universe. It means its arrows solve a precisely stated problem for *every* object of the category.
