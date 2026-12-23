---
layout: post
title: 'Linear Algebra, Part 9'
date: 2026-12-19 20:51:17 -0500
intro: Singular value decomposition finds low-dimensional subspaces that best fit data.
series: Linear Algebra
---

Suppose we have a collection of data vectors in $$\mathbb{R}^n$$. We can ask which line or plane comes closest to all of them. A precise version is to choose a $$k$$-dimensional subspace that minimizes the sum of the squared distances from the data vectors to the subspace.

That sounds abstract, so let's make $$k=1$$ and work in two dimensions. Imagine four measurements, each with two coordinates: $$(3,4), (7,1), (9,2), (9,7).$$ Treat each pair as a vector from the origin. Its endpoint is one of the dots below.

A one-dimensional subspace is a line through the origin. For each dot, the shortest distance to a candidate line is the perpendicular gap, the same leftover we called a **rejection** in the previous note. Square each gap and add them up. That total is the line's score:

<figure>
  <img src="{{ '/images/svd-best-fit-line.svg' | relative_url }}" alt="Four dots mark the tips of data vectors in two dimensions. A line through the origin, labeled y equals x over 2, passes through the cloud. Orange arrows from each line foot to a data point show the perpendicular rejections.">
  <figcaption>The dots are endpoints of the data vectors. Each orange arrow is one perpendicular leftover; together, their squared lengths add to 20.</figcaption>
</figure>

Here's what the score means. For the horizontal line $$y=0$$, the four perpendicular distances are 4, 1, 2, and 7, so their squares add to 70. For the line $$y=x/2$$, each perpendicular distance is $$\sqrt{5}$$, so the squares add to 20. For this toy dataset, $$y=x/2$$ is the best-fitting line. The comparison below shows just these two candidates; singular value decomposition finds the best line among all possible directions.

<figure>
  <img src="{{ '/images/svd-fit-comparison.svg' | relative_url }}" alt="The same four data points are compared against two lines through the origin. The horizontal line y equals zero has perpendicular distances whose squares total 70. The best-fit line y equals x over 2 has squared distances totaling 20.">
  <figcaption>The dots stay put; changing the line changes the perpendicular gaps. Squaring and adding gives the candidate line its score, lower is better.</figcaption>
</figure>

This is a way to compress data. Instead of storing every coordinate, we can project the data onto a smaller space that preserves the directions accounting for most of the data's variation.

## The Best-Fitting Line

Let the rows of a matrix $$A$$ be the data vectors $$w_1,\ldots,w_m$$. A line through the origin is just a direction. Choose an arrow along it with length 1, and call it <em>v</em>. That one-unit arrow is called a **unit vector**. The line extends both ways, so the opposite arrow describes the same line. Using a unit vector makes the projection math simpler. Project each data vector onto that line.

Remember the right triangle in the [previous note]({{ '/linear-algebra-part-8/' | relative_url }})? Each data vector <em>w<sub>i</sub></em> is the hypotenuse. Its projection onto the candidate line is one leg, and its rejection, the perpendicular leftover, is the other. The orange “error” lines in the pictures are just those same rejections, the sine-side partner to the projection.

If &theta; is the angle between a data vector and the chosen direction, then:

$$\cos(\theta)=\frac{\text{signed projection length}}{\text{vector length}},\qquad \sin(\theta)=\frac{\text{rejection length}}{\text{vector length}}.$$

The projection is signed: if the angle is obtuse, it points opposite the chosen direction. The rejection is a length, so it stays nonnegative.

The picture also gives us a practical way to calculate the rejection. Since <em>v</em> is our unit direction arrow, its dot product with a data vector gives the signed projection length. Multiply <em>v</em> by that amount to get the projection vector, then subtract it from the original:

$$\operatorname{proj}_v(w_i)=\langle w_i,v\rangle v,\qquad \operatorname{rej}_v(w_i)=w_i-\operatorname{proj}_v(w_i).$$

There is no denominator here because <em>v</em> has length 1. With a direction arrow of any other length, the general projection formula divides by the arrow's squared length.

By the Pythagorean theorem:

$$\|w_i\|^2=\|\operatorname{proj}_v(w_i)\|^2+\|\operatorname{rej}_v(w_i)\|^2.$$

In human words: square the length of the vector, and you get the sum of the squared lengths of its projection and rejection, because they are the hypotenuse and two legs of the same right triangle.

Let's check with the first point in our sketch. Its coordinates are (3, 4), and the best-fitting line is y = x/2. A unit arrow along that line points in the direction (2, 1), scaled down to length one:

$$v=\frac{(2,1)}{\sqrt{5}}.$$

The dot product with the data vector gives the signed projection length. Scale the arrow by that amount to get the projection, then subtract to get the rejection:

$$\operatorname{proj}_v\bigl((3,4)\bigr)=\langle(3,4),v\rangle v=(4,2).$$

$$\operatorname{rej}_v\bigl((3,4)\bigr)=(3,4)-(4,2)=(-1,2).$$

The original vector has length 5, the projection has length 2√5, and the rejection has length √5. So for this point, our triangle equation is:

$$5^2=(2\sqrt{5})^2+(\sqrt{5})^2=20+5=25.$$

Rotating the line does not change the data vectors' lengths, so their total squared length stays fixed. The more of each vector lands in its projection, the less remains in its rejection. That is why minimizing the total squared rejection length is equivalent to maximizing the total squared projection length:

$$\sum_{i=1}^{m}\langle w_i,v\rangle^2=\|Av\|^2.$$

In TypeScript, that is a `map` followed by a `reduce`:

```ts
type Vec2 = readonly [number, number];

const rows: readonly Vec2[] = [
  [3, 4],
  [7, 1],
  [9, 2],
  [9, 7],
];
// This unit vector points along the best-fitting line, y = x / 2.
const unitDirection: Vec2 = [2 / Math.sqrt(5), 1 / Math.sqrt(5)];
// Each dot product gives a data row's signed projection length.
const projectionLengths = rows.map(([x, y]) =>
  x * unitDirection[0] + y * unitDirection[1]
);
// Square and add those lengths to score this direction.
const projectionScore = projectionLengths.reduce(
  (total, projectionLength) => total + projectionLength ** 2,
  0
);
```

The `map` computes one dot product per data vector, so `projectionLengths` is the result of `A * unitDirection`. The `reduce` squares and adds those numbers, which is the squared length of that result. The exact score for this dataset is 270; JavaScript's floating-point result is approximately 270. SVD searches for the unit direction that makes `projectionScore` as large as possible.

So the best-fitting line points in the direction of a unit vector $$v$$ that maximizes $$\|Av\|$$.

Call the best direction $$v_1$$. To find the best-fitting plane, choose the next unit vector $$v_2$$ perpendicular to $$v_1$$ that maximizes the same quantity. Continue by choosing each new direction perpendicular to the earlier ones. The resulting vectors are the **singular vectors**, and their corresponding values $$\sigma_i=\|Av_i\|$$ measure how much the data aligns with each direction.

## The Decomposition

The singular value decomposition writes a matrix as:

$$A=U\Sigma V^\mathsf{T}.$$

The columns of $$V$$ are the singular vectors in the input space, the diagonal entries of $$\Sigma$$ are the singular values, and the columns of $$U$$ describe their images in the output space. The largest singular values come first.

In our example, $$A$$ has four rows, one for each data vector, and two columns, one for each coordinate. It takes a direction in the plane as input, in $$\mathbb{R}^2$$, and returns four numbers, one for each data vector, in $$\mathbb{R}^4$$. The output space is the set of all four-number lists. An "image" means the output after applying $$A$$, not a picture.

A **singular vector** is one of the special unit directions that $$A$$ sends to a scaled unit direction in the output:

$$Av_i=\sigma_i u_i.$$

Here, $$v_i$$ is the input direction, $$u_i$$ points along its output (its image), and $$\sigma_i$$ is the length of that output. So a **singular value** tells us how much $$A$$ stretches its matching singular vector. The output directions $$u_i$$ are perpendicular to one another.

For the best-fitting line, $$v_1=(2,1)/\sqrt{5}$$. Applying $$A$$ gives one signed projection length for each data vector:

$$Av_1=(2\sqrt{5},3\sqrt{5},4\sqrt{5},5\sqrt{5}).$$

The length of this output is $$\sqrt{270}$$, so the first singular value is $$\sigma_1=\sqrt{270}$$. The second is $$\sigma_2=\sqrt{20}$$. Since $$A$$ has four rows and two columns, $$\Sigma$$ is a rectangular $$4\times2$$ matrix. Its diagonal, running from the top left down to the right, holds the singular values:

$$
\Sigma=
\begin{bmatrix}
\sqrt{270} & 0\\
0 & \sqrt{20}\\
0 & 0\\
0 & 0
\end{bmatrix}.
$$

The columns of $$U$$ are the matching unit output directions. For these nonzero singular values, $$u_i=Av_i/\sigma_i$$. The columns of $$V$$ are the unit input directions. In other words, $$V$$ tells us which directions to try, $$\Sigma$$ tells us how much each one stretches, and $$U$$ tells us which way each result points.

Remember the best-fitting line through the origin from our example? That's the $$k=1$$ case: one direction gives you a line. Add the next perpendicular direction, and the two arrows let you move around a plane, the $$k=2$$ case. To **span** means to take any amount of each arrow, including a negative amount, and add them. All the points you can make that way form the subspace.

That's why $$k$$ counts how many independent direction arrows describe the flat: one for a line through the origin, two for a plane through the origin, and so on. Our example finds the best-fitting line using two coordinates; SVD uses the same idea to fit a flat to data with many coordinates.

<figure>
  <img src="{{ '/images/svd-plane-span-3d.svg' | relative_url }}" alt="A plane through the origin contains two perpendicular direction arrows, v1 and v2. A third coordinate direction points out of the page. Scaling and adding v1 and v2 reaches every point on the plane.">
  <figcaption>In three dimensions, two independent directions describe a plane. SVD picks the pair that best fits the data.</figcaption>
</figure>

More generally, the first $$k$$ singular vectors are $$k$$ directions whose flat through the origin leaves the smallest total squared perpendicular distance to the data. In our two-coordinate example, $$k=2$$ gives the whole plane. With more coordinates, keeping just a few directions means describing each data vector by its projection amounts along those directions instead of all its original coordinates. This can make later computations faster and can reduce the influence of small, noisy directions, provided that this approximation is suitable for the data.

The interpretation depends on a modeling choice. In a movie-rating table, for instance, the coordinates encode ratings, not a literal definition of a movie or a person. The directions are useful because they fit the data's linear structure, not because they necessarily correspond to obvious real-world categories.

## Finding the First Direction

One iterative method starts with a vector that has some component in the direction of the leading singular vector. It repeatedly multiplies by $$A^\mathsf{T}A$$ and normalizes:

$$x\longmapsto\frac{A^\mathsf{T}Ax}{\|A^\mathsf{T}Ax\|}.$$

If the largest singular value is strictly bigger than the second largest, and the starting vector has a nonzero component in the leading direction, these steps converge toward the first singular vector. The leading direction grows faster than the others with each multiplication.

Singular value decomposition brings together the themes of this chapter: bases provide coordinates, matrices represent linear maps, and inner products turn coordinates into geometry. With those pieces in place, we can use linear algebra to find useful low-dimensional models for data.
