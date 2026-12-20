---
layout: post
title: "Article VII and Sessions 34–35: Connectedness and Actions"
date: 2026-12-20 08:24:21 -0500
intro: Group points into connected pieces, then compare what different actions can do.
book: conceptual-mathematics
series: Conceptual Mathematics Part V
permalink: /conceptual-mathematics/connected-components/
---

**Read alongside:** Article VII and Sessions 34–35, printed pages 358–367, of the second edition of *Conceptual Mathematics*.

Imagine a graph of rooms and doors. Two rooms are in the same connected component if you can travel between them along a chain of doors, ignoring which way any arrows point. A room with no nontrivial doors is a component of its own. The empty graph has no components.

For a reflexive directed graph, send each vertex to its component. A graph map into a discrete reflexive graph must send the endpoints of every edge to the same vertex. Consequently it assigns the same label to all vertices in a component, and factors uniquely through the component map.

This is the universal property doing the heavy lifting: label components, or label vertices in a way that respects the discrete target, and you have the same information. A graph map also sends connected vertices to connected vertices, so it induces a function on components.

## An action is a collection of compatible moves

A right action of a monoid $$M$$ on a set $$X$$ assigns a state $$x\cdot m$$ to every state $$x$$ and operation $$m$$, satisfying

$$x\cdot 1=x,\qquad (x\cdot m)\cdot n=x\cdot(mn).$$

A map of actions must preserve every move. This resembles an interface with operations, but the laws are behavioral obligations, not something a TypeScript signature can enforce.

```ts
type Light = "off" | "on";
type Move = "stay" | "toggle";
const act = (light: Light, move: Move): Light =>
  move === "stay" ? light : light === "off" ? "on" : "off";
```

Here combining two toggles gives `stay`. The two states form one orbit: either is reachable from the other. Because every move has an inverse, these moves form a group.

## Groups, monoids, and different behavior

A **group** is a monoid in which every element has an inverse. For a group action, connected components are orbits, and a connected action is one orbit. Pick a state; its **stabilizer** is the subgroup of moves that leave that state fixed. For a fixed finite group, there are only finitely many isomorphism types of connected actions.

Without inverses, the picture changes. The book studies monoids with a **right constant** $$c$$ satisfying $$cm=c$$ for every $$m$$. Such elements help construct examples showing that non-group actions can have much richer families of connected objects. A constant is a property of the monoid's multiplication; it isn't automatically the same thing as a TypeScript constant declaration.

The book also contrasts components with points. For a dynamical system, a categorical point is a fixed state, while a component can contain many moving states and no fixed state at all. The two questions are genuinely different.
