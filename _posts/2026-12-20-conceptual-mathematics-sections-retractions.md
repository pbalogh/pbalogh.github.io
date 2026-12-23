---
layout: post
title: 'Article II and Session 5: Half a Round Trip'
date: 2026-12-20 08:24:06 -0500
intro: Sections and retractions let one direction of a round trip work without requiring both.
book: conceptual-mathematics
series: Conceptual Mathematics Part II
permalink: /conceptual-mathematics/sections-and-retractions/
---

**Read alongside:** Article II, section 3, and Session 5, printed pages 49–54 and 68–80, of the second edition of *Conceptual Mathematics*.

An isomorphism passes both round-trip checks. What if only one succeeds? That isn't a consolation prize, it gives us two useful ideas with names of their own.

## A retraction

Given $$f:A\to B$$, a **retraction for** $$f$$ is a map $$r:B\to A$$ satisfying $$r\circ f=1_A$$. Start in $$A$$, apply `f`, then `r`, and you get the original value back.

That makes a retraction a **one-sided inverse**: `r(f(a))` equals `a` for every value in $$A$$. A full inverse also needs the other round trip, `f(r(b))` equals `b` for every value in $$B$$. A retraction might satisfy that second condition, but it doesn't have to.

```ts
type Small = "red" | "blue";
type Wide = Small | "green";

const include = (color: Small): Wide => color;
const retract = (color: Wide): Small =>
  color === "green" ? "red" : color;
```

`retract(include(color))` returns the original `Small` value. But `include(retract("green"))` is `"red"`, not `"green"`. The reverse trip fails. Green went out for a walk and came back wearing a red coat.

For functions between sets, a map with a retraction can't merge two different inputs. In TypeScript terms, if a function returns the same value for two different arguments, you can't recover which argument was used from that output alone. A function might save extra information somewhere, but that's no longer reversing it from the output alone.

## A section

*The thing you undo.*

Given $$f:A\to B$$, a **section for** $$f$$ is a map $$s:B\to A$$ satisfying $$f\circ s=1_B$$. Now we start in $$B$$, choose something in $$A$$, and apply `f` to return to our starting point.

Exponentiation and logarithms give a familiar round trip: write a real number as a power of $$e$$, then take its natural logarithm to get the exponent back:

$$\ln(e^x)=x.$$

We all know a logarithm 'undoes' an exponent. That means the natural logarithm is a retraction for exponentiation. To say the same thing from the other direction, exponentiation is a section for the natural logarithm. This pair is especially neat because the reverse trip works too: $$e^{\ln y}=y$$ for $$y>0$$. In general, a section and retraction promise just one round trip, not both.

```ts
type Fruit = "apple" | "strawberry" | "blueberry";
type Color = "red" | "blue";

const classify = (fruit: Fruit): Color =>
  fruit === "blueberry" ? "blue" : "red";
const choose = (color: Color): Fruit =>
  color === "blue" ? "blueberry" : "apple";
```

`classify(choose(color))` returns the original color. But `choose(classify("strawberry"))` returns `"apple"`. Choosing *a* fruit of the right color isn't the same as recovering the fruit we started with.

The words depend on which map we're discussing: `choose` is a section **for** `classify`, and `classify` is a retraction **for** `choose`. They're two names for the same relationship, viewed from opposite sides: `classify(choose(color))` returns the original `color`.

More generally, if $$s$$ is a section for $$f$$, then $$f$$ is a retraction for $$s$$. Neither name promises that the other round trip works.

For a section to exist, every element of the codomain must be reached. In this example, there are two possible choices for red, so there is more than one section.

In either direction, the equation is the safest way to remember which round trip is promised. TypeScript signatures can make the calls fit together, but they don't prove the equality.
