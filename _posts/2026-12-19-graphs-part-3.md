---
layout: post
title: 'Graphs, Part 3'
date: 2026-12-19 09:58:04 -0500
intro: Modeling register assignment as a graph-coloring problem.
series: Graphs
---

A program can use many logical variables, but a processor has only a limited number of fast storage locations called **registers**. A compiler has to decide which variables can share registers, and which values need to be kept elsewhere.

Graph coloring gives us a way to describe the conflicts.

## When Two Variables Conflict

Imagine two variables whose values are both needed at the same point in a program. They cannot use the same register at that point, because one value would overwrite the other.

In compiler terminology, a variable is **live** at a point if its current value will be used later. If two variables are live at the same time, their values overlap, so they interfere.

Build a graph like this:

- Make one vertex for each variable.
- Add an edge between two vertices if the corresponding variables are live at the same time somewhere in the program.

Now a proper coloring assigns different colors to variables connected by an edge. Let each color stand for a physical register. Variables that do not interfere can reuse the same register.

## The Ideal and the Constraint

The fewest colors needed for this graph is its chromatic number. In this simplified model, that is the smallest number of registers needed to keep every value in a register whenever it is live.

Real machines have a fixed number of registers. If the graph needs more colors than the machine has registers, the compiler has to store some values in memory and move them into registers when needed. This is often called **spilling**.

Finding the minimum number of colors for an arbitrary graph is an NP-hard problem. Informally, that means we should not expect a general algorithm that always finds the exact minimum quickly as the input grows. More precisely, a polynomial-time exact algorithm would imply that P equals NP.

This does not mean compilers cannot allocate registers. It means they use practical strategies that often find good allocations without always proving that the number of registers is minimal.

The useful modeling step is that a register conflict becomes an edge. Once the graph is built, the coloring rules make the constraints precise.
