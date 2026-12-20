---
layout: post
title: "Article IV and Sessions 19–20: One Point, Many Questions"
date: 2026-12-20 08:24:14 -0500
intro: Terminal objects and points let us describe familiar ideas using arrows.
book: conceptual-mathematics
series: Conceptual Mathematics Part IV
permalink: /conceptual-mathematics/terminal-objects-and-points/
---

**Read alongside:** Article IV and Sessions 19–20, printed pages 213–235, of the second edition of *Conceptual Mathematics*.

An object $$1$$ is **terminal** if, from every object $$X$$ in the category, there is exactly one map $$X\to1$$. The word “exactly” matters: a terminal object gives every object one and only one way to reach it.

In the category of sets, any one-element set works. In a category of dynamical systems, a one-state system whose state stays put works. In both cases the only possible map sends everything to that one state, and in the second case it respects the dynamics.

```ts
type Unit = "only";
const discard = <T>(_value: T): Unit => "only";
```

In a pure, total model this resembles the unique map from `T` to a singleton. Real TypeScript also permits throwing exceptions, nontermination, mutation, and other behavior, so the signature by itself doesn't establish mathematical uniqueness.

## What is a point?

Once we have a terminal object, a **point of** $$X$$ means a map $$1\to X$$. In sets, such a map picks out one element. In dynamical systems, it picks out a **fixed** state: the map must preserve the one-state system's step.

So “point” is a question we ask *inside a category*, and its answer depends on the allowed maps. A state that moves is still an underlying element, but it isn't a point of the dynamical system in this categorical sense.

An **initial object** reverses the arrows: there is exactly one map from it to every object. The empty set is initial in sets. It isn't the same as a singleton. In another category they can coincide, so names like “empty” and “one” shouldn't be substituted for the actual arrow conditions.

In sets, maps are determined by what they do to elements. This convenient fact is not automatic in every category. Some categories need more elaborate “test shapes” than the terminal object to distinguish their maps.
