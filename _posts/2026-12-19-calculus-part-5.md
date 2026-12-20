---
layout: post
title: 'Calculus, Part 5'
date: 2026-12-19 13:47:07 -0500
intro: Using a remainder term to measure the error in a Taylor approximation.
series: Calculus
---

A Taylor polynomial matches a function and some of its derivatives at one input. That gives us a systematic way to build an approximation, but it does not yet tell us how accurate the approximation is.

For that, we need to account for what the polynomial leaves out.

## The Remainder

Let $$T_d$$ be the degree-$$d$$ Taylor polynomial for a function $$f$$ at the input $$a$$. If $$f$$ has $$d+1$$ derivatives between $$a$$ and $$x$$, Taylor's theorem says that for some point $$z$$ between them:

$$f(x)=T_d(x)+\frac{f^{(d+1)}(z)}{(d+1)!}(x-a)^{d+1}.$$

The second term is the **remainder**. It is the exact difference between the function and its Taylor polynomial at $$x$$.

We usually do not know the mysterious point $$z$$. But if we know that the size of the next derivative never exceeds $$M$$ between $$a$$ and $$x$$, then:

$$|f(x)-T_d(x)|\leq \frac{M|x-a|^{d+1}}{(d+1)!}.$$

This turns a formula with an unknown point into a useful bound on the error.

## A Numerical Bound

Suppose we use a degree-two Taylor polynomial and know that:

$$|f'''(z)|\leq 100$$

throughout the interval we care about. If $$x$$ is at most $$0.1$$ away from $$a$$, then:

$$|f(x)-T_2(x)|\leq \frac{100}{3!}(0.1)^3\approx 0.017.$$

We do not know the exact error, but we know it is no larger than about 0.017.

The bound becomes smaller when the interval is shorter, or when the next derivative is more tightly bounded. It also shows why the degree of the polynomial matters, the distance from the center is raised to the next power.

## Approximation Needs a Guarantee

Matching derivatives at one point does not guarantee that a Taylor polynomial is useful everywhere. A polynomial may be a good approximation close to $$a$$ and a poor one farther away. Some functions even have Taylor polynomials that fail to reveal how the function behaves near the chosen point.

The remainder theorem gives us a way to ask a more precise question: how large can the error be over the interval we actually care about?

That question leads to an application. If a function is difficult to solve with algebra, a controlled approximation may still help us find where it crosses zero.
