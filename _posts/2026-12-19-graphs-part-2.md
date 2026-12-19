---
layout: post
title: 'Graphs, Part 2'
date: 2026-12-19 09:58:03 -0500
intro: Coloring vertices so that every connected pair gets different colors.
series: Graphs
---

Suppose vertices represent radio towers, and an edge connects two towers whose signals might interfere. We could assign each tower a frequency, with the rule that towers joined by an edge must use different frequencies.

That is a graph-coloring problem.

## A Coloring

A **coloring** assigns a color to every vertex. In this example, a color could stand for a frequency. The exact names of the colors do not matter, only whether two colors are the same or different.

A coloring is **proper** if the endpoints of every edge have different colors. If a graph has a proper coloring using at most $$k$$ colors, we say it is **k-colorable**.

For example, a triangle has three vertices, with an edge between every pair. Each vertex is connected to the other two, so all three need different colors. A square with edges only around its perimeter can use two colors, alternating around the cycle.

The smallest number of colors that can properly color a graph is its **chromatic number**, written $$\chi(G)$$.

The triangle has chromatic number 3. The square has chromatic number 2.

## A General Upper Bound

There is a straightforward way to color any finite graph. Put its vertices in any order. When you reach a vertex, give it a color that none of its already-colored neighbors has.

If the largest degree of any vertex is $$d$$, each vertex has at most $$d$$ neighbors. Those neighbors can rule out at most $$d$$ colors. So if we have $$d+1$$ colors available, at least one remains.

Therefore every finite graph with maximum degree $$d$$ can be colored with at most $$d+1$$ colors.

This is a guarantee, not always the smallest answer. A star graph can have one central vertex connected to many leaves. Its center may have a very large degree, but the graph can still be colored with just two colors, one for the center and one for all the leaves.

## Color Classes

All the vertices of one color form a group with no edges between its members. If two same-colored vertices had an edge between them, the coloring would not be proper.

So a coloring splits the vertices into groups that have no internal connections. Thinking of colors as groups can be useful when we try to build or improve a coloring.

Next, we will see how this model appears when a compiler assigns a limited supply of processor registers to a program's variables.
