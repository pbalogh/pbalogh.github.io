---
layout: post
title: 'Graphs, Part 1'
date: 2026-12-19 09:58:02 -0500
intro: Turning a collection of things and their connections into a mathematical object.
series: Graphs
---

We have been using sets to describe collections, and functions to describe relationships between collections. Now let's use those ideas to talk about connections.

Imagine a group of airports. We could draw one dot for each airport and a line between two dots when there is a direct flight between those airports. Or the dots could be people, with a line connecting two people who know each other.

Once we have described which dots are connected, the original story can fade into the background. We can study the pattern itself.

## Vertices and Edges

The dots are called **vertices**, or sometimes **nodes**. The connecting lines are called **edges**.

For this series, we will use finite, undirected graphs without loops or duplicate edges. That means an edge connects two different vertices, and an edge from $$u$$ to $$v$$ is the same edge as one from $$v$$ to $$u$$.

We can describe a graph as a pair:

$$G = (V, E)$$

Here, $$V$$ is the set of vertices, and $$E$$ is the set of edges. Each edge is an unordered pair of vertices from $$V$$.

For example, take four vertices:

$$V = \{A, B, C, D\}$$

and these edges:

$$E = \{\{A,B\}, \{B,C\}, \{C,D\}\}.$$

They make a chain from A through B and C to D. There is a path from A to D, but no direct edge from A to D.

## Neighbors, Paths, and Degrees

If an edge connects two vertices, they are **adjacent**. Each is a **neighbor** of the other. The **degree** of a vertex is the number of edges that touch it.

In the chain above, B and C each have degree 2. A and D each have degree 1.

A **path** is a way to travel from one vertex to another by following edges. A graph is **connected** if there is a path between every pair of vertices. If some vertices cannot be reached from others, the graph is disconnected.

A path that returns to where it started makes a **cycle**.

## Why Remove the Story?

The airport example is one way to make a graph, but the same graph structure might describe a social network, roads, or steps in a computation. The graph does not remember what the vertices represent. It only records which pairs are connected.

That separation is useful. We can prove something about the graph, then decide whether the result applies to the original situation.

Next, we will put colors on vertices, with the rule that connected neighbors must get different colors.
