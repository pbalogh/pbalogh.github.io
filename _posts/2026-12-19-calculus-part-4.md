---
layout: post
title: 'Calculus, Part 4'
date: 2026-12-19 13:47:06 -0500
intro: Building polynomial approximations by matching a function and its derivatives.
series: Calculus
---

A derivative tells us the slope of a curve at a point. That gives us a line that matches the curve there, but a line may stop being a good approximation once we move away from that point.

Can we improve the approximation by using a polynomial with more terms?

## Start With the Tangent Line

At an input $$a$$, the function has value $$f(a)$$ and slope $$f'(a)$$. The line that matches both is:

$$T_1(x)=f(a)+f'(a)(x-a).$$

It passes through $$(a,f(a))$$, and its slope is the derivative at $$a$$. Close to $$a$$, this tangent line is a good first approximation of the curve.

## Match More Than the Slope

A degree-two polynomial gives us another coefficient to choose:

$$T_2(x)=f(a)+f'(a)(x-a)+q(x-a)^2.$$

The constant term makes the polynomial's value at $$a$$ match $$f(a)$$. The linear term makes its slope at $$a$$ match $$f'(a)$$. We can choose $$q$$ so that the second derivative also matches. That gives:

$$q=\frac{f''(a)}{2},$$

so:

$$T_2(x)=f(a)+f'(a)(x-a)+\frac{f''(a)}{2!}(x-a)^2.$$

The same pattern continues. When $$f$$ has derivatives through order $$k$$ at $$a$$, its degree-$$k$$ **Taylor polynomial** at $$a$$ is:

$$T_k(x)=\sum_{j=0}^{k}\frac{f^{(j)}(a)}{j!}(x-a)^j.$$

Here, $$f^{(j)}$$ means the $$j$$th derivative, with $$f^{(0)}=f$$. The factorial $$j!$$ is $$j(j-1)\cdots1$$ for positive $$j$$, and $$0!=1$$. Each term is chosen so that the polynomial's derivatives at $$a$$ match those of $$f$$ through order $$k$$.

## An Example With $$e^x$$

The function $$e^x$$, where $$e$$ is approximately 2.718, has a useful pattern: each of its derivatives is also $$e^x$$. At $$a=0$$, each derivative has value 1. Its degree-four Taylor polynomial is therefore:

$$1+x+\frac{x^2}{2!}+\frac{x^3}{3!}+\frac{x^4}{4!}.$$

Near zero, this polynomial approximates $$e^x$$ well. Farther away, the approximation can become poor. More terms do not automatically mean a good approximation everywhere.

If we keep adding terms, we get a **Taylor series**. Whether that infinite series converges to the function, and how close a finite polynomial gets, are separate questions. Next, we will look more closely at the error left over by an approximation.
