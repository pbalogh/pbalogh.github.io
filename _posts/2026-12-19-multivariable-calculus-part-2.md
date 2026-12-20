---
layout: post
title: 'Multivariable Calculus, Part 2'
date: 2026-12-19 20:51:25 -0500
intro: Gradients describe the direction of steepest local increase.
series: Multivariable Calculus
---

For a scalar-valued function $$f:\mathbb{R}^n\to\mathbb{R}$$, the derivative is a linear map from input changes to changes in the output. With the usual dot product, we can represent that map by the **gradient**:

$$\nabla f(x)=\begin{bmatrix}\frac{\partial f}{\partial x_1}&\cdots&\frac{\partial f}{\partial x_n}\end{bmatrix}^{\mathsf T}.$$

For a direction $$u$$, the directional derivative is

$$Df(x)u=\langle\nabla f(x),u\rangle.$$

Among unit directions, this is largest when $$u$$ points along the gradient.

## Finding a Low Point

To minimize a function, one simple strategy is to step opposite the gradient:

$$x_{k+1}=x_k-\eta\nabla f(x_k),$$

where $$\eta>0$$ is the step size, or learning rate.

For a small enough step near a regular point, this tends to lower the function value. A step that is too large can overshoot or diverge. A step that is too small can make progress painfully slow.

## What the Gradient Does Not Promise

Setting the gradient to zero identifies a stationary point, but that point need not be a minimum. It could be a maximum or a saddle. A function can also have many local minima, and gradient descent does not in general find the global one.

The gradient gives local information. Optimization algorithms use it to make progress, but their behavior depends on the function, the starting point, and the step-size rule.
