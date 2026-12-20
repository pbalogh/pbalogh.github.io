---
layout: post
title: 'Calculus, Part 6'
date: 2026-12-19 13:47:08 -0500
intro: Using tangent lines to improve a guess at a function's root.
series: Calculus
---

A **root** of a function is an input $$r$$ where $$f(r)=0$$. Some functions have roots that are hard to find exactly, even when we can easily compute the function and its derivative.

For example, consider:

$$f(x)=x^5-x-1.$$

Its derivative is:

$$f'(x)=5x^4-1.$$

The root is near 1.17, but the equation does not have a simple formula for it. We can still improve a numerical guess.

## Follow the Tangent

Suppose our current guess is $$x_n$$. The tangent line there is:

$$y=f(x_n)+f'(x_n)(x-x_n).$$

Where does this line meet the horizontal axis? Set $$y=0$$ and solve for $$x$$:

$$0=f(x_n)+f'(x_n)(x-x_n),$$

so, provided $$f'(x_n)\ne0$$:

$$x_{n+1}=x_n-\frac{f(x_n)}{f'(x_n)}.$$

This update rule is **Newton's method**. Each new guess is where the previous tangent line crosses the axis.

## A Few Steps

Start at $$x_1=1$$. Here, $$f(1)=-1$$ and $$f'(1)=4$$, so:

$$x_2=1-\frac{-1}{4}=1.25.$$

At $$x_2=1.25$$, the function is about 0.802 and the derivative is about 11.207. The next guess is:

$$x_3\approx1.25-\frac{0.802}{11.207}\approx1.1785.$$

The guesses are moving toward the root. When the function and its derivatives behave well and the starting point is suitable, Newton's method can converge very quickly. Taylor's theorem explains why: near the root, the error after one step is bounded by a constant times the square of the previous error.

## When It Can Go Wrong

Newton's method is not guaranteed to work from every starting point. If the derivative is zero, the update divides by zero. If it is very small, the next step can be enormous. A poor starting guess can also send the sequence away from the root or into a cycle.

In practice, we need a stopping condition, such as a small value of $$|f(x_n)|$$, and safeguards for steps that behave badly. The method is powerful, but its assumptions and its starting point matter.

## Looking Back at Calculus

The chapter has returned to a few themes: definitions should match the useful intuition while still handling edge cases, limits should not depend on an arbitrary way of approaching a point, and approximations become more useful when we can bound their error.

Next, we will turn to a different abstraction, one that lets us talk about mathematical objects with linear structure, even when those objects are not ordinary coordinate vectors.
