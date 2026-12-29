---
layout: post
title: 'Linear Algebra, Part 8'
date: 2026-12-19 20:51:16 -0500
intro: The dot product connects coordinates to lengths, angles, and projections.
series: Linear Algebra
---

Vector spaces give us addition and scaling, but those operations alone do not tell us how long a vector is or what angle lies between two vectors. To talk about geometry, we need an additional operation: an **inner product**.

## The Dot Product

For vectors $$v=(\alpha_1,\ldots,\alpha_n)$$ and $$w=(\beta_1,\ldots,\beta_n)$$ in $$\mathbb{R}^n$$, the standard inner product is:

$$\langle v,w\rangle=\alpha_1\beta_1+\cdots+\alpha_n\beta_n.$$

Those angle brackets mean “take the dot product.” To do it, multiply the first coordinates together, then the second coordinates, and so on. Add the results.

For example, the dot product of $$(3,4)$$ and $$(1,0)$$ is $$3(1)+4(0)=3$$. The dot product takes **two vectors** and gives us **one number**.

The length, or **norm**, of $$v$$ is:

$$\|v\|=\sqrt{\langle v,v\rangle}.$$

In two dimensions this is the Pythagorean formula. In any dimension, it measures the length using the coordinates.

For $$(3,4)$$, dotting the vector with itself gives $$3^2+4^2=25$$. The square root is 5, so its length is 5. The double bars around a vector mean “its length.”

For nonzero vectors, the inner product also determines their angle $$\theta$$:

$$\langle v,w\rangle=\|v\|\|w\|\cos(\theta).$$

In particular, two nonzero vectors are perpendicular exactly when their inner product is zero.

For a quick check, $$(1,0)$$ and $$(0,1)$$ have dot product $$1(0)+0(1)=0$$. They point along the horizontal and vertical axes, which meet at a right angle. We say “nonzero” because a zero-length arrow doesn't have a direction or an angle to compare.

## Projection and Distance

To find the projection of <em>w</em> onto the line in the direction of a nonzero vector <em>v</em>, use:

$$\operatorname{proj}_v(w)=\frac{\langle v,w\rangle}{\|v\|^2}v.$$

Think of the projection as the **shadow** of <em>w</em> on the line spanned by <em>v</em>. Drop a perpendicular from the tip of <em>w</em> to the line; the vector from the origin to where it lands is the projection.

For a friendly calculation, let $$w=(3,4)$$ and let $$v=(1,0)$$ point along the horizontal axis. The dot product is 3, and $$v$$ has length 1, so the projection is $$3(1,0)=(3,0)$$. The original arrow went three across and four up; its horizontal shadow goes three across.

<figure>
  <img src="{{ '/images/vector-projection.svg' | relative_url }}" alt="From origin O, vector w points above a horizontal line in the direction of v. A dashed perpendicular drops from the tip of w to the line. The projection vector runs from O to the foot of that perpendicular.">
  <figcaption>The projection is the part of \(w\) that lies along the line. This sketch shows a positive projection; if the angle is obtuse, the projected vector points the other way along the line.</figcaption>
</figure>

The **rejection** is what is left over after taking away that shadow (a pretty interesting name for the part that isn't the projection):

$$\operatorname{rej}_v(w)=w-\operatorname{proj}_v(w).$$

It is the vector from the tip of the projection to the tip of <em>w</em>, so it is perpendicular to the line. Put the projection and rejection head-to-tail, and together they make <em>w</em> again:

In our example, the leftover is $$(3,4)-(3,0)=(0,4)$$. Put the horizontal part $$(3,0)$$ and the vertical leftover $$(0,4)$$ together, and we're back at $$(3,4)$$.

<figure>
  <img src="{{ '/images/vector-rejection.svg' | relative_url }}" alt="Vector w is the diagonal from origin O to point W. Its projection runs along the v-line from O to point P. The rejection vector runs from P to W, perpendicular to the line, so the projection plus rejection equals w.">
  <figcaption>The rejection is the perpendicular leftover, from the end of the projection to the tip of \(w\). Its length is the distance from the tip of \(w\) to the line.</figcaption>
</figure>

The right triangle also reveals a cosine-and-sine connection. For nonzero <em>w</em> and <em>v</em>, let &theta; be the angle between them, and let <em>v</em>-hat be the unit vector pointing along <em>v</em>. Then:

$$\operatorname{proj}_v(w)=\|w\|\cos(\theta)\hat{v},\qquad \|\operatorname{rej}_v(w)\|=\|w\|\sin(\theta).$$

The cosine gives the signed amount along the line. For an obtuse angle it is negative, so the projection points opposite <em>v</em>. The sine gives the length of the perpendicular rejection.

“Signed” means the amount can be negative: a shadow pointing opposite our chosen arrow gets a minus sign. Length itself can't be negative. A unit vector, meanwhile, is simply an arrow of length 1, so $$\hat v$$ tells us a direction without adding extra stretch.

If a subspace has a perpendicular basis, we can project onto each basis direction and add the results. The leftover vector is perpendicular to the whole subspace, and its length measures the distance to that subspace.

This gives us a way to define which line or plane best fits a collection of data points. The next note uses that geometric idea to introduce singular value decomposition.
