---
layout: post
title: 'Calculus, Part 3'
date: 2026-12-19 13:47:05 -0500
intro: Defining the derivative as the limiting slope of nearby secant lines.
series: Calculus
---

We now have the two ingredients from the last notes: a secant line gives an estimate of a curve's slope, and a limit tells us whether those estimates settle on one value.

The **derivative** of $$f$$ at $$c$$ is that limiting slope, if it exists:

$$f'(c)=\lim_{x\to c}\frac{f(x)-f(c)}{x-c}.$$

The input $$x$$ approaches $$c$$, but is not equal to it, so the denominator is not zero.

## A Worked Example

Let:

$$f(x)=x^2-6x+1.$$

At $$c=3$$, first find the value of the function:

$$f(3)=9-18+1=-8.$$

Now put the function and this value into the derivative definition:

$$f'(3)=\lim_{x\to3}\frac{(x^2-6x+1)-(-8)}{x-3}.$$

Simplify the numerator:

$$f'(3)=\lim_{x\to3}\frac{x^2-6x+9}{x-3}.$$

Factor it:

$$f'(3)=\lim_{x\to3}\frac{(x-3)^2}{x-3}.$$

Because the limit considers inputs $$x\ne3$$, we can cancel one factor of $$x-3$$:

$$f'(3)=\lim_{x\to3}(x-3)=0.$$

At this point the curve has a horizontal tangent line. The derivative is zero.

## From One Point to a Rule

Repeating the limit calculation for $$f(x)=x^2$$ at a general input $$c$$ gives:

$$f'(c)=\lim_{x\to c}\frac{x^2-c^2}{x-c}
=\lim_{x\to c}\frac{(x-c)(x+c)}{x-c}
=\lim_{x\to c}(x+c)=2c.$$

So the derivative function is $$f'(x)=2x$$. Instead of recalculating the limit at every input, we have a formula that gives the slope anywhere on the curve.

For positive integer powers, the same factoring idea leads to:

$$\frac{d}{dx}x^n=nx^{n-1}.$$

The derivative is itself a function. It takes an input and returns the slope of the original function at that input. Next, we will use derivatives to build polynomial approximations of curves.
