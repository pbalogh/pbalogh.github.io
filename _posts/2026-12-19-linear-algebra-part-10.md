---
layout: post
title: 'Linear Algebra, Part 10'
date: 2026-12-19 20:51:18 -0500
intro: A few different viewpoints make linear algebra easier to use.
series: Linear Algebra
---

The ideas in this chapter can be viewed from several angles. A vector space describes which objects can be added and scaled. A basis gives coordinates for those objects. A linear map describes a transformation that respects the operations, and a matrix records that map after we choose bases.

These are not separate topics. They are different descriptions of the same structure.

That's a lot of nouns for one paragraph, so let's give them jobs:

- The **vector space** tells us what we're allowed to add and scale.
- A **basis** gives us building blocks and coordinates.
- A **linear map** tells us how to transform the vectors while respecting addition and scaling.
- A **matrix** writes that transformation down using chosen coordinates.

Different questions call for different parts of the story. We don't have to use every tool in the toolbox every time we hang a picture.

## Coordinates Are a Choice

A vector does not have to be a list of numbers. A polynomial can be represented by its coefficients, and a function can sometimes be represented by its values on a useful basis. Coordinates make calculations possible, but the object and its coordinate list are not the same thing.

Changing the basis changes the coordinate description without changing the underlying vector. This is similar to describing the same location using different coordinate systems.

Remember $$(3,1)$$ from Part 3? In the diagonal basis $$(1,1),(1,-1)$$, its coordinates were $$(2,1)$$. The arrow didn't wander off while we changed its name. We just changed the instructions for building it.

## Geometry Needs More Structure

Addition and scaling alone do not define lengths or angles. To talk about those, we add an inner product or another suitable notion of distance. Then questions about orthogonality, projection, and best approximation become available.

This distinction helps keep arguments honest. A statement about linear combinations may need only vector-space rules. A statement about distance needs extra assumptions.

For example, asking whether two arrows can build a third uses addition and scaling. Asking which arrow is *closest* needs a way to measure distance. In Parts 8 and 9, the dot product gave us the lengths and perpendicular gaps needed for that second question.

## When the Viewpoints Help

Use the abstract definition when a result should apply to many kinds of objects. Use coordinates when a computation is the clearest route. Use geometry when lengths, angles, or approximation are central.

The useful skill is moving between these viewpoints while keeping track of which facts come from the structure and which depend on the chosen coordinates or inner product.

If a calculation feels mysterious, try asking: “Am I changing the actual vector, or just its coordinates? Am I talking about a transformation, or the matrix describing it? Did I choose a way to measure distance?” Those questions give us a place to start untangling it.
