---
layout: post
title: "Sessions 16–18: Graphs as Shapes for Questions"
date: 2026-12-20 08:24:13 -0500
intro: Follow paths, preserve endpoints, and ask whether a diagram commutes.
book: conceptual-mathematics
series: Conceptual Mathematics Part III
permalink: /conceptual-mathematics/graphs-and-diagrams/
---

**Read alongside:** Sessions 16–18, printed pages 187–212, of the second edition of *Conceptual Mathematics*.

An **involution** is an endomap $$v$$ satisfying $$v\circ v=1$$. Every involution is its own inverse. Compare an idempotent $$e$$, which satisfies $$e\circ e=e$$: repeating it changes nothing *after the first application*. An involution might still change the result on its second application, restoring the original instead.

```ts
type Side = "left" | "right";
const flip = (side: Side): Side => side === "left" ? "right" : "left";
```

`flip(flip(side))` returns `side`. A constant function on a two-element set is idempotent but not an involution. Same domain and codomain, quite different equations.

We can picture `flip` as an arrow looping from the set of sides back to itself. That shape lets us compare two routes: follow the loop twice, or stay where we are, which corresponds to the identity map. The involution question asks whether those routes always agree. The loop gives us the two routes to compare; the picture alone doesn't guarantee the answer.

## Paths and pictures

In a directed graph, a **path** is a sequence of edges where each edge's target is the next edge's source. A graph map takes vertices to vertices and edges to edges while respecting those endpoints. Consequently, it takes a path to a path of the same length, though distinct edges or vertices may collapse together.

A graph can also be the *shape* of a diagram in a category. Each vertex of the shape selects an object, and each edge selects a map with matching endpoints. The graph tells us which arrows can be followed; it doesn't automatically say that different routes agree.

For example, take $$f:A\to B$$, $$g:B\to D$$, $$h:A\to C$$, and $$k:C\to D$$. The square **commutes** when

$$g\circ f=k\circ h.$$

In TypeScript terms, `g(f(a))` and `k(h(a))` must agree for *every* valid `a`, under the equality appropriate to the model. Having matching signatures is necessary, but it doesn't prove the two functions return equal results.

## A square that asks a question

Suppose a service charges two cents per minute, and we need to add one extra minute to a bill. We could add the minute first and then calculate the cost, or calculate the original cost and then add two cents:

```text
original minutes --add one minute--> adjusted minutes
       |                                  |
 calculate cost                     calculate cost
       |                                  |
       v                                  v
 original cost ------add two cents----> adjusted cost
```

The square gives us two routes from original minutes to adjusted cost. It suggests a question: **do those routes always produce the same cost?**

```ts
// Use whole minutes and whole cents.
const addMinute = (minutes: bigint): bigint => minutes + 1n;
const calculateCost = (minutes: bigint): bigint => minutes * 2n;
const addTwoCents = (cents: bigint): bigint => cents + 2n;

const minutes = 3n;
calculateCost(addMinute(minutes)); // 8n cents
addTwoCents(calculateCost(minutes)); // 8n cents
```

For any whole number of minutes, the first route gives `(minutes + 1) * 2` cents, and the second gives `minutes * 2 + 2` cents. Those are equal, so this square commutes. If the extra minute had a different price, the same square shape could describe the two routes, but they might not agree. The graph shapes the question; the maps determine the answer.

Session 18 revisits these ideas through exercises. When checking your own picture, keep two questions separate: are the maps well-typed and structure-preserving, and do the particular paths asserted to be equal actually agree?
