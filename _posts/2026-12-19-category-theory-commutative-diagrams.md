---
layout: post
title: 'Commutative Diagrams'
date: 2026-12-19 21:18:02 -0500
intro: A diagram commutes when different paths give the same map.
book: category-theory-for-the-sciences
series: The Category of Sets
permalink: /category-theory-for-the-sciences/commutative-diagrams/
---

A diagram is a picture of objects and arrows between them. A TypeScript developer can read it as a pair of typed pipelines. The picture becomes a mathematical statement when we ask whether both routes represent the same function for every valid input.

Consider:

$$
\begin{array}{ccc}
A & \xrightarrow{f} & B \\
\downarrow g & & \downarrow h \\
C & \xrightarrow{k} & D
\end{array}
$$

The diagram commutes when following either path from $$A$$ to $$D$$ gives the same function:

$$h\circ f=k\circ g.$$

The drawing is a compact way to state an equality of functions. In code-shaped notation, the comparison is between `h(f(value))` and `k(g(value))`.

## Checking a Data Pipeline

Imagine that $$A$$ is a set of library copies, $$B$$ a set of catalog records, $$C$$ a set of titles, and $$D$$ a set of publishers. One route might map a copy to its record and then to its publisher. Another route might map the record to its title and use a title-to-publisher function.

If both routes agree for every input, the diagram commutes. A unit test can check selected examples, but equality in the mathematical statement is about all elements of $$A$$. If the two routes disagree, the data model contains an inconsistency, or one of the arrows means something different than intended.

## A Reading Habit

When looking at a diagram, identify its starting and ending objects, then compare the composite maps along each path. The geometry of the drawing helps organize the information, but commutativity is about equality of functions, not about the arrows looking parallel or symmetrical. TypeScript makes the pipelines concrete; the mathematical claim is still the equality itself.
