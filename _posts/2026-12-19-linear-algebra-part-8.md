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

The length, or **norm**, of $$v$$ is:

$$\|v\|=\sqrt{\langle v,v\rangle}.$$

In two dimensions this is the Pythagorean formula. In any dimension, it measures the length using the coordinates.

For nonzero vectors, the inner product also determines their angle $$\theta$$:

$$\langle v,w\rangle=\|v\|\|w\|\cos(\theta).$$

In particular, two nonzero vectors are perpendicular exactly when their inner product is zero.

## Projection and Distance

To find the projection of <em>w</em> onto the line in the direction of a nonzero vector <em>v</em>, use:

$$\operatorname{proj}_v(w)=\frac{\langle v,w\rangle}{\|v\|^2}v.$$

Think of the projection as the **shadow** of <em>w</em> on the line spanned by <em>v</em>. Drop a perpendicular from the tip of <em>w</em> to the line; the vector from the origin to where it lands is the projection.

<figure>
  <img src="{{ '/images/vector-projection.svg' | relative_url }}" alt="From origin O, vector w points above a horizontal line in the direction of v. A dashed perpendicular drops from the tip of w to the line. The projection vector runs from O to the foot of that perpendicular.">
  <figcaption>The projection is the part of \(w\) that lies along the line. This sketch shows a positive projection; if the angle is obtuse, the projected vector points the other way along the line.</figcaption>
</figure>

The **rejection** is what is left over after taking away that shadow (a pretty interesting name for the part that isn't the projection):

$$\operatorname{rej}_v(w)=w-\operatorname{proj}_v(w).$$

It is the vector from the tip of the projection to the tip of <em>w</em>, so it is perpendicular to the line. Put the projection and rejection head-to-tail, and together they make <em>w</em> again:

<figure>
  <img src="{{ '/images/vector-rejection.svg' | relative_url }}" alt="Vector w is the diagonal from origin O to point W. Its projection runs along the v-line from O to point P. The rejection vector runs from P to W, perpendicular to the line, so the projection plus rejection equals w.">
  <figcaption>The rejection is the perpendicular leftover, from the end of the projection to the tip of \(w\). Its length is the distance from the tip of \(w\) to the line.</figcaption>
</figure>

The right triangle also reveals a cosine-and-sine connection. Let &theta; be the angle between <em>w</em> and <em>v</em>, and let <em>v</em>-hat be the unit vector pointing along <em>v</em>. Then:

$$\operatorname{proj}_v(w)=\|w\|\cos(\theta)\hat{v},\qquad \|\operatorname{rej}_v(w)\|=\|w\|\sin(\theta).$$

The cosine gives the signed amount along the line. For an obtuse angle it is negative, so the projection points opposite <em>v</em>. The sine gives the length of the perpendicular rejection.

If a subspace has a perpendicular basis, we can project onto each basis direction and add the results. The leftover vector is perpendicular to the whole subspace, and its length measures the distance to that subspace.

This gives us a way to define which line or plane best fits a collection of data points. The next note uses that geometric idea to introduce singular value decomposition.
