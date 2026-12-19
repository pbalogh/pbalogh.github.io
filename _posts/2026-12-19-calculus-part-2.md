---
layout: post
title: 'Calculus, Part 2'
date: 2026-12-19 13:47:04 -0500
intro: Making “gets closer and closer” precise with limits.
series: Calculus
---

In the last note, we imagined taking better and better measurements of a curve's steepness. A limit gives us a precise way to say what those measurements are approaching.

## The Limit of a Sequence

Consider the sequence:

$$0,\ \frac12,\ \frac23,\ \frac34,\ \frac45,\ \ldots$$

Its $$n$$th term is:

$$a_n = 1 - \frac1n.$$

The terms get closer to 1. The formal definition captures the phrase “as close as we ask, eventually and from then on.” We say $$a_n$$ converges to $$L$$ if, for every positive tolerance $$\varepsilon$$, there is some index $$k$$ after which every term is within $$\varepsilon$$ of $$L$$:

$$\text{for every }\varepsilon>0,\text{ there is }k\text{ such that }n\ge k\text{ implies }|a_n-L|<\varepsilon.$$

For this example, the distance from $$a_n$$ to 1 is:

$$|a_n-1| = \frac1n.$$

Given any $$\varepsilon>0$$, choose an integer $$k>1/\varepsilon$$. Then whenever $$n\ge k$$, we have:

$$|a_n-1|=\frac1n\le\frac1k<\varepsilon.$$

So the sequence converges to 1.

The order of the quantifiers matters. We choose a new $$k$$ in response to each tolerance $$\varepsilon$$. We are not required to find one index that works for every possible tolerance.

## A Sequence Without a Limit

The sequence $$0,1,0,1,\ldots$$ does not converge. Its terms keep returning to both 0 and 1, so they cannot eventually stay within an arbitrarily small distance of one number.

The definition lets us distinguish “looks like it is settling down” from “does settle down,” even when the sequence has unusual behavior.

## Limits of Functions

We can use sequence limits to define a function's limit near a point. We say $$f(x)$$ approaches $$L$$ as $$x$$ approaches $$c$$ if, for every sequence of inputs approaching $$c$$ but not equal to $$c$$, the corresponding outputs approach $$L$$.

For example:

$$\lim_{x\to 2}(x^2-1)=3.$$

To see why, let $$x_n$$ be any sequence approaching 2, with $$x_n\ne2$$. Eventually $$x_n$$ is between 1 and 3, so $$|x_n+2|<5$$. Then:

$$|(x_n^2-1)-3| = |(x_n-2)(x_n+2)| < 5|x_n-2|.$$

Since $$x_n$$ approaches 2, the right side approaches zero. Thus the outputs approach 3.

This is why plugging in 2 works for this expression. Limits also let us analyze functions where direct substitution is not enough, or where the function's behavior changes sharply near the point.
