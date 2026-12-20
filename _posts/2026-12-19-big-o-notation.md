---
layout: post
title: 'Big-O Notation'
date: 2026-12-19 20:51:27 -0500
intro: Big-O describes an upper bound on growth after ignoring fixed-scale details.
series: Big-O
---

Big-O notation compares how functions grow. For functions that are eventually nonnegative, we say $$f(n)=O(g(n))$$ if there are constants $$C>0$$ and $$n_0$$ such that

$$f(n)\le Cg(n)\quad\text{for all }n\ge n_0.$$

The constants may depend on the functions, but not on $$n$$.

## A Simple Example

For $$n\ge1$$:

$$n^2+3n+10\le14n^2.$$

So $$n^2+3n+10=O(n^2)$$. The notation keeps the dominant growth rate and hides lower-order terms and constant factors.

This is useful when comparing algorithms at large input sizes. An algorithm that does roughly $$n^2$$ work may eventually take much longer than one that does roughly $$n\log n$$ work, even if the second has a larger constant cost on small examples.

## What the Bound Does Not Say

Big-O is an upper bound, not an exact runtime prediction. The statement $$f(n)=O(n^2)$$ does not say that $$f$$ grows quadratically, only that it is eventually bounded above by a constant multiple of $$n^2$$.

For a tight asymptotic description, $$\Theta(g(n))$$ means both an upper and a lower constant-factor bound. The notation is about growth as the input becomes large, it does not replace measurement when actual runtime matters.
