---
layout: post
title: 'Session 1: Two Views of One Thing'
date: 2026-12-20 08:24:01 -0500
intro: Pairing two descriptions can let us recover a single object.
book: conceptual-mathematics
series: Conceptual Mathematics Preview
permalink: /conceptual-mathematics/session-1/
---

**Read alongside:** Session 1, printed pages 3–9, of the second edition of *Conceptual Mathematics*.

The book begins by looking at motion from two directions at once. If we know each part of the story, can we put them together to recover the whole thing?

That sounds like a question we might ask about a data structure. Let's try a smaller example before returning to the book.

## A pair and its projections

Say we have a set of colors $$A$$ and a set of shapes $$B$$. We want to make tiles, each with a color and a shape.

The Cartesian product $$A\times B$$ is the set of all the pairs we can make, one color and one shape at a time. Think of a TypeScript tuple type like `readonly [Color, Shape]`. Given a pair, we can ask for its color or its shape. These two maps are called **projections**, like functions that return `tile[0]` and `tile[1]`:

$$\pi_A(a,b)=a,\qquad \pi_B(a,b)=b.$$

If we have two colors and three shapes, there are six possible tiles. Here's a familiar way to picture the pairing in TypeScript:

```ts
type Color = "red" | "blue";
type Shape = "circle" | "square" | "triangle";
type Tile = readonly [Color, Shape];

const colorOf = ([color]: Tile): Color => color;
const shapeOf = ([, shape]: Tile): Shape => shape;
```

Those two little functions play the part of our projections: one gets the color, the other gets the shape.

## Descriptions that fit together

Now imagine a set $$X$$ of tile positions. One map, $$c:X\to A$$, picks the color at each position. Another, $$s:X\to B$$, picks the shape.

Put their answers together and we get a map $$p:X\to A\times B$$:

$$p(x)=(c(x),s(x)).$$

In other words, we can make a tile for a position by asking both functions about that same position and putting their answers into a tuple. If `c(position)` gives `"red"` and `s(position)` gives `"square"`, then `p(position)` gives `["red", "square"]`. Here the functions take a **position** as their input; the tuple they produce represents the tile at that position.

If we take the color back out, we get $$c$$. If we take the shape out, we get $$s$$. In symbols, $$\pi_A\circ p=c$$ and $$\pi_B\circ p=s$$.

And there's only one map into this product that gives us those two answers at every position. That's the interesting part: two maps with the same domain (functions with the same argument type) fit together into one map of pairs (`[element, element]` tuples), and the projections let us recover both maps.

Once you've specified the color and the shape, the pair can't quietly smuggle in a sandwich.

Back in the book's motion example, look for the same pieces. What are the two descriptions, and how do they let us recover the original motion? Two measurements aren't automatically enough just because they're convenient. They have to give us enough information to put the whole thing back together.
