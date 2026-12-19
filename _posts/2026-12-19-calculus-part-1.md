---
layout: post
title: 'Calculus, Part 1'
date: 2026-12-19 13:47:03 -0500
intro: Extending the slope of a straight line to the changing steepness of a curve.
series: Calculus
---

A line has the same steepness everywhere. A curve does not. To talk about how steep a curve is at one particular point, we can start with something we already know how to measure: the slope of a line.

## The Slope of a Line

Choose two different points on a nonvertical line, say $$(x_1,y_1)$$ and $$(x_2,y_2)$$. The vertical change is $$y_2-y_1$$, and the horizontal change is $$x_2-x_1$$. The slope is:

$$\frac{y_2-y_1}{x_2-x_1}.$$

For a straight line, this number does not depend on which two points we choose. It is a property of the line, not of our particular measurement.

If a line is described by a function $$y=f(x)$$, its slope between inputs $$x_1$$ and $$x_2$$ can be written:

$$\frac{f(x_2)-f(x_1)}{x_2-x_1}.$$

Not every line can be written as a function of $$x$$. A vertical line is one exception, so this way of measuring slope depends on how we choose the coordinates.

## A Curve Changes Its Steepness

For a curved graph, the steepness depends on where we measure. Pick a point on the curve, with coordinates $$(c,f(c))$$, and another nearby point $$(c+h,f(c+h))$$.

The line through those two points is called a **secant line**. Its slope is:

$$\frac{f(c+h)-f(c)}{h}, \qquad h\ne 0.$$

This gives us an estimate of the curve's steepness near $$c$$. If we move the second point closer, the estimate may improve.

We can try smaller and smaller values of $$h$$. If the secant slopes approach one number, that number is a natural candidate for the curve's steepness at $$c$$.

## The Question for Calculus

The second point can approach from the left or the right, and it can approach at different rates. A good definition should not depend on one arbitrary sequence of measurements. The estimate should settle on the same value no matter how the nearby point approaches the one we are studying.

The mathematical tool for describing this kind of settling is a **limit**. The limit of these secant slopes, when it exists, is the derivative. We will make the idea of a limit more precise next.
