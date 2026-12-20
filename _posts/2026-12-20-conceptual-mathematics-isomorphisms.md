---
layout: post
title: 'Article II and Session 4: The Round Trip'
date: 2026-12-20 08:24:04 -0500
intro: An isomorphism lets us go there and back without losing our place.
book: conceptual-mathematics
series: Conceptual Mathematics Part II
permalink: /conceptual-mathematics/isomorphisms/
---

**Read alongside:** Article II, especially sections 1 and 4, and Session 4, printed pages 39–45, 54–58, and 60–67, of the second edition of *Conceptual Mathematics*.

Suppose we've converted a value into another representation. Can we convert it back and get exactly what we started with? And can we start in the second representation, go the other way, and get *that* value back too?

Those are two questions, not one. A conversion can behave beautifully on the values it produces while leaving other possible values stranded at the bus stop.

## There and back again

For maps $$f:A\to B$$ and $$g:B\to A$$, the two round trips are:

$$g\circ f=1_A,\qquad f\circ g=1_B.$$

The first starts in $$A$$ and returns every element unchanged. The second does the same for $$B$$. When both hold, $$g$$ is an **inverse** of $$f$$, and $$f$$ is an **isomorphism**.

Here's a small TypeScript picture:

```ts
type Direction = "north" | "south";
type Signal = "on" | "off";

const encode = (direction: Direction): Signal =>
  direction === "north" ? "on" : "off";

const decode = (signal: Signal): Direction =>
  signal === "on" ? "north" : "south";
```

`decode(encode(direction))` gives us the original direction, and `encode(decode(signal))` gives us the original signal. Because both sets are tiny, we can check every possibility. The signatures alone don't promise either round trip, we have to look at what the functions do.

In the category of sets, an isomorphism is a **bijection**: every output has exactly one input. More generally, an isomorphism means an arrow with a two-sided inverse *in the category we're using*. Those arrows need not be ordinary functions.

## What do the arrows promise?

Seeing $$f:A\to B$$ and $$g:B\to A$$ tells us we can compose the maps in either order. It doesn't tell us that either round trip returns us to where we started. The two equations above are extra claims that we need to establish.

Even two bijections needn't be *each other's* inverses:

```ts
type Bit = 0 | 1;
const f = (x: Bit): Bit => x;
const g = (x: Bit): Bit => x === 0 ? 1 : 0;
```

Both functions are bijections from `Bit` to `Bit`, but `g(f(0))` is `1`, not `0`. In sets, a bijection has an inverse, but we still have to check that this particular `g` is it.

An external diagram can assert that a round trip equals the identity, for example by saying the diagram commutes. The arrows don't establish that equality by themselves.

## One object, rearranged

An **automorphism** is an isomorphism from an object back to itself. And yes, “object” here is a potentially confusing word for a TypeScript programmer!

In our category of sets, an object is a *set*, not a JavaScript object like `{ direction: "north" }`. A TypeScript type is a useful first picture of that set: `Direction` stands in for our set of two directions, while `"north"` and `"south"` stand in for its elements. Other categories can have different kinds of objects, so “object means type” isn't a general definition.

An automorphism of our directions looks like a reversible function from `Direction` back to `Direction`. For example:

```ts
const swap = (direction: Direction): Direction =>
  direction === "north" ? "south" : "north";
```

`swap(swap("north"))` is `"north"`, and the same round trip works for `"south"`. Here `swap` happens to be its own inverse. An automorphism doesn't have to be its own inverse, it just needs an inverse in the category. For example, a three-step cycle `a → b → c → a` is reversed by going around the cycle in the other direction.

## Same type, but can we get back?

A map from an object to itself is called an **endomorphism**. In our TypeScript picture, think of a function taking and returning `Direction`. Every automorphism is an endomorphism, but not every endomorphism is an automorphism. For example:

```ts
const alwaysNorth = (direction: Direction): Direction => "north";
```

`alwaysNorth` accepts and returns a `Direction`, but it sends both `"north"` and `"south"` to `"north"`. Given that result, there's no way to tell which input we started with. So this map has no inverse and isn't an automorphism.

An inverse is part of what makes a map an **isomorphism**, and an automorphism is an isomorphism back to the same object. Categories don't require *every* arrow to have an inverse.

The identity is an automorphism too, though it doesn't rearrange anything. Every collection has at least one friend who prefers to stay exactly where they are.

As you read Session 4, keep the two round trips in view. A single successful trip is useful, but it doesn't yet tell us that everything made the journey intact in both directions.
