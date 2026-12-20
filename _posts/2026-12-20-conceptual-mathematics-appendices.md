---
layout: post
title: "Appendices: Functors, Adjoints, and Where to Go Next"
date: 2026-12-20 08:24:22 -0500
intro: The appendices connect the book's examples to maps between whole categories.
book: conceptual-mathematics
series: Conceptual Mathematics Appendices
permalink: /conceptual-mathematics/appendices/
---

**Read alongside:** Appendices I–IV, printed pages 369–384, of the second edition of *Conceptual Mathematics*.

A **functor** sends objects to objects and maps to maps, preserving identities and composition. It is not just a function on object names: the arrows and their relationships have to come along for the ride.

For example, forgetting the step map of a dynamical system gives its underlying set of states. A structure-preserving map becomes its underlying function. Identities and composites are unchanged, so this is a functor from dynamical systems to sets.

An observer $$q:Y\to T$$ can be pulled back along a map $$f:X\to Y$$ by composing it with $$f$$, giving $$q\circ f:X\to T$$. The observer moves from $$Y$$ back to $$X$$. By contrast, a figure $$a:A\to X$$ can be pushed forward to $$f\circ a:A\to Y$$. Same composition, different direction of attention.

## Adjoint doesn't mean inverse

An **adjunction** between functors $$F:\mathcal A\to\mathcal B$$ and $$G:\mathcal B\to\mathcal A$$ provides a natural bijection

$$\operatorname{Hom}_{\mathcal B}(F(A),B)\cong\operatorname{Hom}_{\mathcal A}(A,G(B)).$$

“Natural” means the correspondence is compatible with maps in both variables. $$F$$ is the left adjoint and $$G$$ the right adjoint. Neither has to undo the other.

A concrete example: turn a set into a discrete reflexive graph by adding just the designated loop at each vertex. Maps from that graph to a reflexive graph $$G$$ correspond exactly to functions from the set to the vertices of $$G$$. The discrete-graph construction is left adjoint to the functor that takes vertices.

Currying gives another familiar-looking correspondence. In sets, maps $$Z\times X\to Y$$ correspond naturally to maps $$Z\to Y^X$$. In TypeScript-shaped pseudocode:

```ts
const curry = <Z, X, Y>(f: (z: Z, x: X) => Y) =>
  (z: Z) => (x: X) => f(z, x);
```

This illustrates one correspondence for pure, total functions. A general adjunction is a statement about *families* of mathematical maps and their naturality, not a programming-language conversion routine.

The remaining appendices offer historical context and a bibliography for further reading. They are a map of possible next journeys, not a prerequisite to understanding every earlier example.
