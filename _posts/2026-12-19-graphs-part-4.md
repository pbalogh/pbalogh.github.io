---
layout: post
title: 'Graphs, Part 4'
date: 2026-12-19 09:58:05 -0500
intro: Planar drawings, faces, and a count that stays the same.
series: Graphs
---

Some graphs have an extra structure that makes coloring easier: they can be drawn on a flat surface without any edges crossing.

Such a graph is called **planar**. A graph might have a messy drawing with crossings and still be planar, if there is another way to draw it without crossings. Planarity is a property of the graph, not of one particular picture.

## Faces

A crossing-free drawing of a connected planar graph divides the plane into regions called **faces**. The unbounded region around the outside counts as a face too.

For a triangle, there are three vertices, three edges, and two faces: the inside of the triangle and the outside. In symbols:

$$|V| - |E| + |F| = 3 - 3 + 2 = 2.$$

This is not an accident. For any connected planar graph with at least one vertex, the number of vertices minus the number of edges plus the number of faces is 2:

$$|V| - |E| + |F| = 2.$$

This relationship is called **Euler's formula** for planar graphs.

## Why the Count Stays at Two

Start with one isolated vertex. It has one face, the outside region, so the expression is:

$$1 - 0 + 1 = 2.$$

Now build a connected planar graph by adding edges and vertices while keeping the drawing free of crossings.

If we add a new vertex with one edge connecting it to the existing graph, the vertex count and edge count each increase by one. The number of faces stays the same, so the expression does not change.

If we add an edge between two vertices that are already connected by another route, the edge splits one face into two. The edge count and face count each increase by one, so again the expression does not change.

The drawing changes, but this count does not. A quantity that stays unchanged through such transformations is called an **invariant**.

## A Consequence

For a connected simple planar graph with at least three vertices, each face boundary walk uses at least three edge-sides. A bridge can appear twice in the boundary walk of one face, and each edge contributes at most two sides overall. Counting these sides gives $$3|F| \leq 2|E|$$.

Combine that with Euler's formula:

$$|E| \leq 3|V| - 6.$$

This bound can show that a graph is not planar. The complete graph on five vertices has five vertices and ten edges, but a simple planar graph with five vertices can have at most nine edges. So the complete five-vertex graph cannot be planar.

Next, we will use this kind of counting to prove a surprising fact about coloring planar graphs.
