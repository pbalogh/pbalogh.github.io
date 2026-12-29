---
layout: post
title: 'Linear Algebra, Part 9'
date: 2026-12-19 20:51:17 -0500
intro: Singular value decomposition finds low-dimensional subspaces that best fit data.
series: Linear Algebra
---

Suppose we have a collection of data vectors in $$\mathbb{R}^n$$. We can ask which line or plane comes closest to all of them. A precise version is to choose a $$k$$-dimensional subspace that minimizes the sum of the squared distances from the data vectors to the subspace.

Let's translate that before it gets away.

- A **data vector** is one list of measurements. In two dimensions, it has two numbers.
- A **subspace** is a flat place through the origin, like a line through zero or a plane through zero. The number $$k$$ tells us how many independent directions we have to move in that flat.
- For each data point, we measure the shortest distance to the flat. We square those distances and add them. A smaller total means a better fit by this particular rule.

Why square the gaps? For one thing, a gap of length 2 then contributes 4, while a gap of length 4 contributes 16. Bigger misses count more heavily. Other ways of scoring a fit are possible; this is the one we're studying here.

Let's make that concrete. Our data lives on a **two-dimensional plane**: each measurement has two coordinates, one for each direction on the plane.

We're looking for a **one-dimensional line** through that plane, specifically one that passes through the origin. The line needs only one direction to describe it, so this is what $$k=1$$ means. The data still has two coordinates; $$k$$ counts the directions in the line we're fitting, not the coordinates in the original data.

There are two different questions hiding here:

- **Which line?** A nonvertical line through the origin can be written $$y=mx$$. Once we choose the slope $$m$$, we've chosen the line. The vertical line is an exception, it has no ordinary slope.
- **Which point on that line?** Once we've chosen the line, one number tells us where to go along it. On the line $$y=x/2$$, every point can be written as $$t(2,1)$$. For example, $$t=3$$ gives us $$(6,3)$$.

It's the **second** question that explains why the line is one-dimensional: after choosing the line, we need just one coordinate, $$t$$, to pick a point on it. The slope helps us choose the line in the first place; it's doing a different job.

Even a line that misses the origin is one-dimensional: once we've chosen it, one number still locates a point along it. But it isn't a vector *subspace*, which is why this particular problem uses lines through the origin.

Imagine four measurements: $$(3,4), (7,1), (9,2), (9,7).$$ Treat each pair as a vector from the origin. Its endpoint is one of the dots below.

For the picture, let's try the line $$y=x/2$$. **A small spoiler:** this happens to be the winner for our data. We haven't shown how to find that out yet, we're borrowing the answer so we can see how to score a line. We'll come back and prove it really is the best one.

For each dot, the shortest distance to a candidate line is the perpendicular gap, the same leftover we called a **rejection** in the previous note. Square each gap and add them up. That total is the line's score:

<figure>
  <img src="{{ '/images/svd-best-fit-line.svg' | relative_url }}" alt="Four dots mark the tips of data vectors in two dimensions. A line through the origin, labeled y equals x over 2, passes through the cloud. Orange arrows from each line foot to a data point show the perpendicular rejections.">
  <figcaption>The dots are endpoints of the data vectors. Each orange arrow is one perpendicular leftover; together, their squared lengths add to 20.</figcaption>
</figure>

Here's what the score means. For the horizontal line $$y=0$$, the four perpendicular distances are 4, 1, 2, and 7, so their squares add to 70. For the line $$y=x/2$$, each perpendicular distance is $$\sqrt{5}$$, so the squares add to 20. That's better than 70, but comparing just **two** candidates can't tell us whether there's an even better line.

<figure>
  <img src="{{ '/images/svd-fit-comparison.svg' | relative_url }}" alt="The same four data points are compared against two lines through the origin. The horizontal line y equals zero has perpendicular distances whose squares total 70. The trial line y equals x over 2 has squared distances totaling 20.">
  <figcaption>The dots stay put; changing the line changes the perpendicular gaps. Squaring and adding gives the candidate line its score, lower is better.</figcaption>
</figure>

This is a way to compress data. Instead of storing every coordinate, we can project the data onto a smaller space that preserves the directions accounting for most of the data's variation.

There's a tradeoff: if we keep only a point's projection, we're treating its shadow on the line as an approximation of the original point. But the shadow doesn't tell us how far away from the line the original point was, or which side it was on. For example, $$(2,1)$$ and $$(2,-3)$$ both cast the same shadow, $$(2,0)$$, onto the horizontal line. Given only that shadow, we can't tell which original point it came from. We've thrown away the rejection, the perpendicular part, so this is a **lossy** approximation, not a way to recover every original point perfectly.

We're fitting a line **through the origin**. If we want a line through the middle of a cloud instead, we can subtract the average point first, fit the shifted data, and add the average back when interpreting the result. Without that centering step, the score measures distance from the origin-based line, not necessarily variation around the average.

## The Best-Fitting Line

Let the rows of a matrix $$A$$ be the data vectors $$w_1,\ldots,w_m$$, where $$m$$ is the number of data points. In other words, we're stacking the coordinates of our points, one point per row. For our four two-dimensional points, that looks like this:

$$
A=\begin{bmatrix}
3 & 4 \\
7 & 1 \\
9 & 2 \\
9 & 7
\end{bmatrix}.
$$

Now let's try a line and see how well it fits. We'll project every data point onto the line, find each perpendicular leftover, and use those leftovers to measure how far the points are from the line.

To pick a test line, we'll draw an arrow from the origin in the direction we want to try. Since its tail is always at $$(0,0)$$, we only need two numbers, the $$x$$ and $$y$$ coordinates of its tip, to describe it. We'll call this two-dimensional vector <em>v</em>. The line goes all the way through the arrow in both directions, it doesn't stop at the arrow's tip. The opposite arrow describes the same line.

To make the math simpler, we'll make sure <em>v</em> has length exactly 1. An arrow with length 1 is called a **unit vector**. We can make one by taking any nonzero arrow in our chosen direction and dividing it by its length. That changes its size, not the direction it points.

Remember the right triangle in the [previous note]({{ '/linear-algebra-part-8/' | relative_url }})? Each data vector <em>w<sub>i</sub></em> (in other words, row <em>i</em> of the matrix we just made) is the hypotenuse. Its projection onto the candidate line is one leg, and its rejection, the perpendicular leftover, is the other. The orange “error” lines in the pictures are just those same rejections, the sine-side partner to the projection.

Let's dust off **SOH CAH TOA**: sine is opposite over hypotenuse, cosine is adjacent over hypotenuse, and tangent is opposite over adjacent. We won't need tangent here. For an acute angle, the rejection is the opposite side and the projection is the adjacent side.

If &theta; is the angle between a nonzero data vector and the chosen direction, then, allowing the projection to be signed:

$$\cos(\theta)=\frac{\text{signed projection length}}{\text{vector length}},\qquad \sin(\theta)=\frac{\text{rejection length}}{\text{vector length}}.$$

The projection is signed: if the angle is obtuse, it points opposite the chosen direction. The rejection is a length, so it stays nonnegative.

A zero data vector has no direction to form an angle, but its projection and rejection are both zero. We can still include it in the later sums.

The picture also gives us a practical way to calculate the rejection. Since <em>v</em> is our unit direction arrow, its dot product with a data vector gives the signed projection length. Multiply <em>v</em> by that amount to get the projection vector, then subtract it from the original:

$$\operatorname{proj}_v(w_i)=\langle w_i,v\rangle v,\qquad \operatorname{rej}_v(w_i)=w_i-\operatorname{proj}_v(w_i).$$

There is no denominator here because <em>v</em> has length 1. With a direction arrow of any other length, the general projection formula divides by the arrow's squared length.

Remember Part 8's $$(3,4)$$ and the horizontal arrow $$(1,0)$$? Their dot product was 3, so the shadow was 3 copies of $$(1,0)$$, or $$(3,0)$$. Subtracting that left $$(0,4)$$. We're doing the same thing here, just with a tilted unit arrow and several data vectors.

By the Pythagorean theorem:

$$\|w_i\|^2=\|\operatorname{proj}_v(w_i)\|^2+\|\operatorname{rej}_v(w_i)\|^2.$$

In human words: square the length of the vector, and you get the sum of the squared lengths of its projection and rejection, because they are the hypotenuse and two legs of the same right triangle.

Let's check with the first point in our sketch. Its coordinates are $$(3,4)$$, and our trial line is $$y=x/2$$. First, we need a unit arrow along that line.

Let's pick a point on the line. We'll choose a nice even $$x$$, say $$x=2$$, and divide it by 2 to find $$y=1$$. So $$(2,1)$$ is on the line, and the arrow from the origin to $$(2,1)$$ points along it.

How long is that arrow? Pythagoras tells us to square its two coordinates, add them, and take the square root:

$$\sqrt{2^2+1^2}=\sqrt{5}.$$

Now divide the arrow by its own length. That shrinks it to length 1 without changing its direction, giving us our unit vector:

$$v=\frac{(2,1)}{\sqrt{5}}.$$

The dot product with the data vector gives the signed projection length. Let's work it out: multiply the matching coordinates and add them.

$$\langle(3,4),v\rangle=\frac{3\cdot2+4\cdot1}{\sqrt{5}}=\frac{10}{\sqrt{5}}=2\sqrt{5}.$$

That's how far along our unit arrow the shadow falls. To find the shadow's coordinates, multiply the arrow by that amount:

$$\operatorname{proj}_v\bigl((3,4)\bigr)=2\sqrt{5}\,\frac{(2,1)}{\sqrt{5}}=(4,2).$$

Now subtract the projection from the original to get the rejection:

$$\operatorname{rej}_v\bigl((3,4)\bigr)=(3,4)-(4,2)=(-1,2).$$

The original vector has length 5, the projection has length 2√5, and the rejection has length √5. So for this point, our triangle equation is:

$$5^2=(2\sqrt{5})^2+(\sqrt{5})^2=20+5=25.$$

Now imagine rotating our test line and choosing a new unit arrow along it. Our data points don't move, so the rows of the matrix stay the same. Each data vector keeps its original length, and our new direction arrow still has length 1.

Look at the first row, $$(3,4)$$. Its length stays 5 no matter which line we try. Pythagoras says its **squared projection length plus squared rejection length must always add up to 25**, the square of the *data vector's* length, not 1. The unit arrow has length 1, but the data vector doesn't.

For example, on the horizontal line, the projection is $$(3,0)$$ and the rejection is $$(0,4)$$, so we get $$9+16=25$$. On our sloped line, we just found $$20+5=25$$. The projection got longer, so the rejection had to get shorter.

The same tradeoff holds for every row, although rotating a line can make some individual projections longer and others shorter. Across all the rows, their squared lengths add up to a fixed total. So minimizing the total squared rejection length is equivalent to maximizing the total squared projection length:

$$\sum_{i=1}^{m}\langle w_i,v\rangle^2=\|Av\|^2.$$

Let's take that equation apart. Each $$w_i$$ is one row of our data, and $$v$$ is the direction we're trying. The dot product $$\langle w_i,v\rangle$$ tells us how far that row's shadow reaches along the direction. Square that number and add it for every row, that's the left side.

On the right, $$A$$ is just those rows stacked into a matrix. Multiplying $$A$$ by $$v$$ does all those dot products, one per row. The result is a list of shadow lengths. The double bars mean its length; squaring that length adds up the squares in the list. Same score, shorter notation.

For each fixed data vector, the squared shadow plus the squared leftover is the same total, no matter which direction we try. So, across the whole dataset, making the shadows' squared total as big as possible makes the leftovers' squared total as small as possible. We haven't switched goals behind your back.

In TypeScript, scoring **one** direction is a `map` followed by a `reduce`. Let's make that a function, and then actually use it to try different lines:

```ts
type Vec2 = readonly [number, number];

const rows: readonly Vec2[] = [
  [3, 4],
  [7, 1],
  [9, 2],
  [9, 7],
];
// The caller supplies a direction of length 1.
const scoreDirection = (direction: Vec2): number => {
  // Each dot product gives one signed projection length.
  const projectionLengths = rows.map(([x, y]) =>
    x * direction[0] + y * direction[1]
  );
  // Square and add those lengths to score this direction.
  return projectionLengths.reduce(
    (total, length) => total + length ** 2,
    0
  );
};

// Start with the horizontal line, then rotate one degree at a time.
let bestDegrees = 0;
let bestScore = scoreDirection([1, 0]);

for (let degrees = 1; degrees < 180; degrees++) {
  const angle = degrees * Math.PI / 180;
  const direction: Vec2 = [Math.cos(angle), Math.sin(angle)];
  const score = scoreDirection(direction);

  if (score > bestScore) {
    bestDegrees = degrees;
    bestScore = score;
  }
}

console.log(bestDegrees, bestScore); // 27, approximately 269.986
```

The `map` computes one dot product per data vector. The `reduce` squares and adds those numbers. That's the score for **one** direction, not a search by itself.

The loop does the searching: it tries a direction, scores it, and remembers it if it beats the best score so far. We stop before 180 degrees because a line points both ways: the direction at 180 degrees describes the same line as the direction at zero.

This search tries only whole-degree angles. It finds about 27 degrees and a score of about 269.986. That's the best of the angles it tried, not necessarily the best of **all** possible angles. There are plenty of angles between 26 and 27 degrees that we didn't check!

For comparison, our borrowed line $$y=x/2$$ has an angle of about 26.565 degrees, and its projection score is 270. We didn't find it by looking only at whole degrees. So how can we know nothing beats it?

## Can We Prove Which Line Wins?

For these four points, we can work it out without checking an endless list of angles. This is a special calculation for our small example, not the general SVD algorithm.

Call a trial unit direction $$(a,b)$$. Since its length is 1, $$a^2+b^2=1$$. Its score is the sum of the four squared dot products:

$$(3a+4b)^2+(7a+b)^2+(9a+2b)^2+(9a+7b)^2.$$

Multiply those out and collect like terms, just as we did with polynomials:

$$220a^2+200ab+70b^2.$$

That doesn't immediately shout “winning line” at me either. But we can rearrange the same expression as:

$$20(a^2+b^2)+50(2a+b)^2.$$

And here's the useful observation:

$$5(a^2+b^2)=(2a+b)^2+(a-2b)^2.$$

You can check it by expanding the two squares on the right. Since $$a^2+b^2=1$$, our score can therefore be written:

$$20+50\bigl(5-(a-2b)^2\bigr)=270-50(a-2b)^2.$$

A square can't be negative. So we're taking 270 and subtracting either zero or a positive amount. The score can never be greater than **270**.

When do we reach 270? Exactly when $$a-2b=0$$, or $$a=2b$$. That means our direction points along $$(2,1)$$ or the opposite way. Both arrows describe the same line, $$y=x/2$$.

There it is: not just “this line beat one other line,” but **no unit direction can score higher**. The squared gaps for our data add to 290 minus the projection score, so the smallest possible gap score is 290 - 270 = 20.

So the best-fitting line points in the direction of a unit vector $$v$$ that maximizes $$\|Av\|$$.

SVD gives us a way to find such directions for general matrices, without relying on this particular algebra trick. Call a best direction $$v_1$$. To find the best-fitting plane, choose the next unit vector $$v_2$$ perpendicular to $$v_1$$ that maximizes the same quantity. Continue by choosing each new direction perpendicular to the earlier ones. The resulting vectors are the **singular vectors**, and their corresponding values $$\sigma_i=\|Av_i\|$$ measure how much the data aligns with each direction.

Why insist on a *unit* vector? If we allowed arrows of arbitrary length, we could make the score larger just by stretching the arrow, without changing the line it points along. Length 1 keeps the contest about direction.

And why choose the next direction perpendicular to the first? We're looking for a new direction rather than counting the first one twice. Together, the two directions describe a plane. If several directions tie for a score, the choice needn't be unique.

## The Decomposition

The singular value decomposition writes a matrix as:

$$A=U\Sigma V^\mathsf{T}.$$

The columns of $$V$$ are the singular vectors in the input space, the diagonal entries of $$\Sigma$$ are the singular values, and the columns of $$U$$ describe their images in the output space. The largest singular values come first.

Those letters are a lot to meet at once. Think of the equation as three machines in a row, read from right to left:

1. **$$V^\mathsf{T}$$:** describe the input using the special perpendicular input directions. The superscript T means “transpose,” swap rows and columns. Since the columns of $$V$$ are perpendicular unit vectors, this transpose gives their coordinate amounts.
2. **$$\Sigma$$:** multiply those amounts by the corresponding singular values, placing them in the output-sized list. A singular value can be zero.
3. **$$U$$:** use those amounts with perpendicular unit directions in the output space to assemble the result.

Put all three machines together, and they produce exactly the same output as $$A$$. They don't change the data or invent a new transformation; they give us another way to describe the one we already have.

In our example, $$A$$ has four rows, one for each data vector, and two columns, one for each coordinate. It takes a direction in the plane as input, in $$\mathbb{R}^2$$, and returns four numbers, one for each data vector, in $$\mathbb{R}^4$$. The output space is the set of all four-number lists. An "image" means the output after applying $$A$$, not a picture.

A **right singular vector** is one of those special unit input directions chosen by the maximization process above. Its matching **left singular vector** is a unit output direction. Together with the matching singular value, they satisfy:

$$Av_i=\sigma_i u_i.$$

Here, $$v_i$$ is the input direction and $$\sigma_i$$ is the length of its output. When $$\sigma_i$$ is nonzero, $$u_i$$ points along that output (its image). So a **singular value** tells us how much $$A$$ stretches its matching singular vector. The output directions $$u_i$$ are perpendicular to one another.

If a singular value is zero, the input direction is sent to the zero vector. Zero has no direction, so in that case we can't find $$u_i$$ by dividing the output by its length. A suitable perpendicular unit output direction can still be chosen as part of the full decomposition.

For the best-fitting line, $$v_1=(2,1)/\sqrt{5}$$. Applying $$A$$ gives one signed projection length for each data vector:

$$Av_1=(2\sqrt{5},3\sqrt{5},4\sqrt{5},5\sqrt{5}).$$

Those four numbers are not a point on our original two-dimensional picture. They are the four signed shadow lengths, one for each row of data. For example, the first is $$(3,4)\cdot(2,1)/\sqrt{5}=10/\sqrt{5}=2\sqrt{5}$$.

The length of this output is $$\sqrt{270}$$, so the first singular value is $$\sigma_1=\sqrt{270}$$. The second is $$\sigma_2=\sqrt{20}$$. Since $$A$$ has four rows and two columns, $$\Sigma$$ is a rectangular $$4\times2$$ matrix. Its diagonal, running from the top left down to the right, holds the singular values:

Where did the 270 come from? Square the four shadow lengths and add: $$20+45+80+125=270$$. Their length is the square root of that total. The second value comes from the perpendicular direction $$v_2=(-1,2)/\sqrt{5}$$: its four signed shadow lengths are $$\sqrt{5},-\sqrt{5},-\sqrt{5},\sqrt{5}$$, whose squares add to 20.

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

For our first direction, dividing the four-number output by its length gives $$u_1=(2,3,4,5)/\sqrt{54}$$. So $$Av_1=\sqrt{270}\,u_1$$ says: take that unit output direction and stretch it by $$\sqrt{270}$$, and you get the four shadow lengths above. Nothing more mysterious than an arrow, its direction, and its length, even though this arrow has four coordinates.

### Follow one input through the three machines

Let's use the ordinary horizontal input $$(1,0)$$. Multiplying it directly by $$A$$ picks out the first column, so we should get $$(3,7,9,9)$$. Can the three-machine route get there too?

First, $$V^\mathsf{T}$$ asks how much of each special input direction we need. Our horizontal arrow is:

$$\frac{2}{\sqrt{5}}v_1-\frac{1}{\sqrt{5}}v_2=(1,0).$$

So the first machine outputs the two amounts $$(2/\sqrt{5},-1/\sqrt{5})$$. They're coordinates in the special basis, not the original horizontal-and-vertical coordinates.

Next, $$\Sigma$$ multiplies those two amounts by $$\sqrt{270}$$ and $$\sqrt{20}$$. The results are $$2\sqrt{54}$$ and $$-2$$. Since our output has four coordinates, the remaining two positions in the intermediate list are zero.

Finally, $$U$$ combines its output directions using those amounts. We already have $$u_1=(2,3,4,5)/\sqrt{54}$$; for our choice of $$v_2$$, the second is $$u_2=(1,-1,-1,1)/2$$. So:

$$2\sqrt{54}\,u_1-2u_2=(4,6,8,10)+(-1,1,1,-1)=(3,7,9,9).$$

That's exactly what $$A$$ gave us directly. The full $$U$$ has four perpendicular unit columns; the last two don't contribute here because their amounts are zero. We don't need to choose them explicitly to follow this example.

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

Here's the intuition, without pretending we've proved the convergence: imagine our starting arrow as a mixture of the perpendicular singular directions. Multiplying by $$A^\mathsf{T}A$$ scales each ingredient by the *square* of its singular value. If one is strictly largest, that ingredient gains ground on the others each time. Normalizing just rescales the whole result to length 1 so the numbers don't keep growing.

If we start with none of the leading ingredient at all, this process can't conjure it up. And if the largest values tie, there may not be one uniquely preferred direction. Those conditions are part of the recipe, not decorative fine print.

Singular value decomposition brings together the themes of this chapter: bases provide coordinates, matrices represent linear maps, and inner products turn coordinates into geometry. With those pieces in place, we can use linear algebra to find useful low-dimensional models for data.
