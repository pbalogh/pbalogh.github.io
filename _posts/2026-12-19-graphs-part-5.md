---
layout: post
title: 'Graphs, Part 5'
date: 2026-12-19 09:58:06 -0500
intro: Why five colors are enough to color every planar graph.
series: Graphs
---

Every planar graph can be colored with five colors so that the endpoints of every edge have different colors.

The result is called the **five-color theorem**. The proof uses the counting ideas from last time, plus induction.

## First, Find a Vertex With Few Neighbors

For a connected simple planar graph with at least three vertices, we have:

$$|E| \leq 3|V| - 6.$$

In an undirected graph, every edge touches two vertices, so it contributes two to the sum of all the vertex degrees:

$$\sum_{v \in V} \deg(v) = 2|E|.$$

Suppose every vertex had degree at least 6. Then the sum of the degrees would be at least $$6|V|$$. But the edge bound says:

$$2|E| \leq 6|V| - 12.$$

Those statements cannot both hold. So every such planar graph has a vertex with degree at most 5. For a disconnected graph, we can apply the reasoning to its connected components.

## Remove One Vertex

We will prove the theorem by induction on the number of vertices.

If there are at most five vertices, give every vertex a different color. Now suppose the graph has more vertices. Choose a vertex $$v$$ with at most five neighbors and temporarily remove it.

By induction, the smaller planar graph can be colored with five colors.

If $$v$$ had at most four neighbors, at least one of the five colors is unused by those neighbors. Give that color to $$v$$.

The only difficult case is when $$v$$ has exactly five neighbors and they use all five colors.

## Merge Two Neighbors

Call the five neighbors $$w_1, w_2, w_3, w_4, w_5$$. They cannot all be connected to each other, because that would make a complete graph on five vertices inside a planar graph, which is impossible. So there are two neighbors that are not joined by an edge.

Remove $$v$$ and merge those two nonadjacent neighbors into one temporary vertex. The resulting graph is still planar: in the original drawing, the two edges from those neighbors to $$v$$ give a route along which they can be brought together without crossing another edge.

The merged graph is smaller, so by induction it has a proper coloring with five colors. Give both original neighbors the color of the merged vertex. They were not connected by an edge, so using the same color for them is allowed.

Now the five neighbors of $$v$$ use at most four colors, because the merged pair shares one color. There is a fifth color left for $$v$$.

That completes the inductive step, so every planar graph has a proper five-coloring.

## Why Five, Not Four?

The four-color theorem says that four colors always suffice, and it was proved with substantial computer assistance. The five-color theorem is weaker, but its proof is short enough to follow using the tools we have developed: counting edges, reasoning about planar drawings, and induction.

The proof is also constructive in spirit. It tells us how to find a low-degree vertex, reduce the graph, color the smaller graph, and then extend that coloring back to the original one.

Next, we will look at a different graph-coloring question, what can be guaranteed when we are given some information about the graph's chromatic number.
