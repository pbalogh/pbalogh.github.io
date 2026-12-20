---
layout: post
title: 'Multivariable Calculus, Part 3'
date: 2026-12-19 20:51:26 -0500
intro: Automatic differentiation applies the chain rule through a computation.
series: Multivariable Calculus
---

A computation can be represented as a graph of simple operations. Each node takes inputs, performs an operation, and passes its output to later nodes. If the operations are differentiable, the chain rule lets us calculate how the final output changes when an input changes.

## A Small Computation

Suppose

$$z=(x+y)^2.$$

We can split the calculation into two steps: first $$u=x+y$$, then $$z=u^2$$. The local derivatives are

$$\frac{\partial u}{\partial x}=1,\qquad
\frac{\partial z}{\partial u}=2u.$$

So the chain rule gives

$$\frac{\partial z}{\partial x}
=\frac{\partial z}{\partial u}\frac{\partial u}{\partial x}
=2(x+y).$$

For a larger computation, the same process reuses local derivatives along the graph.

## Forward and Reverse Accumulation

Forward-mode differentiation propagates derivatives from inputs toward outputs. Reverse-mode starts from an output and propagates sensitivities backward. When there are many inputs but only a few outputs, reverse mode can compute all input derivatives efficiently.

This is why the method is useful for training models with many parameters and a scalar loss. The method differentiates the implemented computation by applying the chain rule; it is not the same as estimating derivatives by small finite differences.

The result is only as meaningful as the computation and model it differentiates. Automatic differentiation computes gradients, it does not decide whether the model is appropriate.
