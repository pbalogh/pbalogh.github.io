---
layout: post
title: 'Groups, Part 2'
date: 2026-12-19 20:51:29 -0500
intro: Homomorphisms preserve the structure of a group operation.
series: Groups
---

A function between groups can preserve more than membership. A **homomorphism** $$\phi:G\to H$$ satisfies

$$\phi(ab)=\phi(a)\phi(b).$$

It translates a combination in one group into the corresponding combination in another.

## A Familiar Example

Map the integers under addition to nonzero real numbers under multiplication by

$$\phi(n)=2^n.$$

Then

$$\phi(m+n)=2^{m+n}=2^m2^n=\phi(m)\phi(n).$$

The operation changes from addition to multiplication, but the combination rule is respected.

## Subgroups and Generators

A **subgroup** is a subset of a group that is itself a group under the same operation. The rotations of a square form a subgroup of all its symmetries.

One rotation by 90 degrees generates that subgroup: composing it with itself produces the other rotations, including the identity after four turns. If we add a reflection to the generators, we can produce every symmetry of the square.

Generators give a compact way to describe a group. Instead of listing every element, we specify a few operations from which all the others can be built.

## What Structure Survives?

Because a homomorphism preserves the operation, it also sends the identity to the identity and inverses to inverses. Some different elements may map to the same result. The elements that map to the identity form the **kernel**, which measures what the map forgets.

Homomorphisms help compare groups without requiring them to be literally the same set. They let us ask whether two systems share the same algebraic behavior, or whether one system can be represented inside another.

This is one reason the group interface is useful: once the operation and axioms are known, many conclusions do not depend on the elements' implementation.
