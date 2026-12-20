---
layout: post
title: 'Multivariable Calculus, Part 1'
date: 2026-12-19 20:51:24 -0500
intro: The derivative of a multivariable function is its best local linear model.
series: Multivariable Calculus
---

For a function of one variable, the derivative gives the slope of a local linear approximation. The same idea works for a function

$$f:\mathbb{R}^n\to\mathbb{R}^m,$$

but the derivative is now a linear map from changes in the input to changes in the output.

If the input moves from $$x$$ to $$x+h$$, a differentiable function satisfies

$$f(x+h)\approx f(x)+Df(x)h,$$

where $$Df(x)$$ is the derivative at $$x$$. In coordinates, this linear map is represented by the **Jacobian matrix**.

## A Two-Input Example

Let $$f(x,y)=x^2+3y$$. Its partial derivatives are $$2x$$ and $$3$$, so the Jacobian at $$(a,b)$$ is the row matrix

$$Df(a,b)=\begin{bmatrix}2a&3\end{bmatrix}.$$

For a small change $$(u,v)$$, the predicted change in the output is approximately $$2au+3v$$.

The approximation improves as the input change gets smaller, provided the function is differentiable at the point.

## The Chain Rule

If one function feeds into another, their derivatives compose. For $$g\circ f$$:

$$D(g\circ f)(x)=Dg(f(x))Df(x).$$

The order matters, just as the order of the functions matters. In coordinates, this becomes matrix multiplication of Jacobians.

This formulation makes the multivariable chain rule a statement about composing linear maps, not a separate collection of memorized formulas.
