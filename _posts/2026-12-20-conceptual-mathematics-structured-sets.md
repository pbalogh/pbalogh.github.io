---
layout: post
title: "Article III and Sessions 11–12: Sets With Jobs"
date: 2026-12-20 08:24:11 -0500
intro: Add structure to a set, and the maps have new responsibilities.
book: conceptual-mathematics
series: Conceptual Mathematics Part III
permalink: /conceptual-mathematics/structured-sets/
---

**Read alongside:** Article III and Sessions 11–12, printed pages 135–165, of the second edition of *Conceptual Mathematics*.

A set of states is useful. A set of states *plus a rule for what happens next* tells a story. A discrete dynamical system is a set $$X$$ with an endomap $$t:X\to X$$. Apply $$t$$ once for one step, twice for two steps, and so on.

```ts
type State = "idle" | "working" | "done";
const next = (state: State): State =>
  state === "idle" ? "working" : "done";
```

An object in this category is the whole pair $$(X,t)$$, not just the set $$X$$. A map $$h:(X,t)\to(Y,u)$$ must respect both systems:

$$h\circ t=u\circ h.$$

Translate a state after one step, or translate first and then take a step, either way must give the same answer. The compiler can check the input and output types of `h`, but this equation is a separate promise about its behavior.

## Graphs have structure, too

A directed graph has a set of vertices, a set of edges, and source and target maps from edges to vertices. A graph map sends vertices to vertices and edges to edges, preserving both endpoints. Parallel edges and loops are allowed in this model.

```ts
type Graph<V, E> = {
  vertices: readonly V[];
  edges: readonly E[];
  source: (edge: E) => V;
  target: (edge: E) => V;
};
```

That type describes some data, not the mathematical guarantees that every listed edge has endpoints among the listed vertices. In a **reflexive** graph, each vertex also has a specified identity loop, and maps must preserve those loops.

A **diagram** is a collection of objects and maps arranged according to a shape. For example, a family with two parent maps has one set of people and two endomaps; a map between two such diagrams must commute with *both* parent maps. The same principle handles a state machine, a graph, or another pattern: choose the structure first, then ask which functions preserve it.

The point isn't that every structured set is secretly the same thing. It's that categories let us keep asking the same questions while changing what counts as an object and a valid map.

Suppose two programs represent the same light switch differently: one uses `"off" | "on"`, the other uses `0 | 1`. A translator should do more than return the right *type*: flipping the switch before translating should give the same result as translating first and then flipping.

TypeScript can check the inputs and outputs, but it won't generally prove that this behavioral promise holds. In this example, mathematicians call a function that keeps the promise a **map** between the two systems. That's not a JavaScript `Map`.
