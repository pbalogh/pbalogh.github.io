---
layout: post
title: 'Graphs, Part 6'
date: 2026-12-19 13:47:01 -0500
intro: Using a promise about a graph to guarantee a useful approximate coloring.
series: Graphs
---

We have seen two sides of graph coloring. A greedy algorithm gives a general upper bound based on the largest vertex degree, but finding the minimum number of colors for an arbitrary graph is hard.

What if we know something extra about the graph? Suppose we are promised that it can be colored with three colors. Can we use that promise to find a coloring with a reasonably small number of colors?

## Color a High-Degree Neighborhood

Let the graph have $$n$$ vertices. Look for a vertex $$v$$ that has at least $$\sqrt{n}$$ neighbors.

Because the graph can be colored with three colors, the neighbors of $$v$$ can use at most two colors. In any proper three-coloring, none of those neighbors can use the color assigned to $$v$$.

So we can color the neighborhood with two colors and give $$v$$ a third, using three fresh colors that have not been used for earlier groups. Then remove $$v$$ and its neighbors from the graph and repeat.

The three-colorability promise does not mean we already know a three-coloring. But the neighborhood must be two-colorable, which we can check and color using a bipartite-graph algorithm.

## Finish With a Greedy Coloring

Eventually, no remaining vertex has as many as $$\sqrt{n}$$ neighbors. The remaining graph has maximum degree at most $$\lceil\sqrt{n}\rceil - 1$$, so the greedy bound from Part 2 colors it with at most $$\lceil\sqrt{n}\rceil$$ additional colors.

Each earlier round removes a vertex with at least $$\sqrt{n}$$ neighbors, so it removes at least $$\sqrt{n}$$ vertices. There can be at most $$\sqrt{n}$$ such rounds. Each round uses three new colors, and the final greedy coloring uses at most $$\lceil\sqrt{n}\rceil$$ more.

The total is at most:

$$3\sqrt{n} + \lceil\sqrt{n}\rceil \leq 4\lceil\sqrt{n}\rceil.$$

This is a guarantee for every three-colorable graph, not a promise that the coloring will be optimal or that this is the best practical method. It shows how structural knowledge about an input can give a stronger worst-case guarantee than treating every graph the same way.

## Looking Back at Graphs

The graph chapter has used a few recurring ideas: define a structure precisely, find an invariant that survives changes in how we represent it, and use counting or induction to prove a claim.

Planarity gave us extra structure to use in coloring. A general coloring problem may be hard, but a restriction on the graph can make a theorem possible. Next, we will pause for a broader reflection on the different styles mathematicians bring to their work.
