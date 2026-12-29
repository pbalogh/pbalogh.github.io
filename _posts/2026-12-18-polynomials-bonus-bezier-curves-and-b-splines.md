---
layout: post
title: 'Polynomials, Bonus: Bézier Curves and B-Splines'
date: 2026-12-18 09:37:00 -0500
intro: How a handful of points and some familiar polynomials can draw a curve.
series: Polynomials
---

We've spent a lot of time asking a polynomial to pass through points we chose. Now let's ask a slightly different question:

**What if we want a few points to help us *shape* a curve?**

That's what Bézier curves do. They're used for things like drawing paths and letter shapes. And they're made out of, you guessed it, polynomials.

We'll build one from scratch, then meet its more flexible cousin, the B-spline.

## First, Slide Between Two Points

Imagine two points, $$(0,0)$$ and $$(4,0)$$. We want to travel along the straight line between them.

Let's use a number called $$t$$ to say how far along the trip we are:

- When $$t=0$$, we're at the first point.
- When $$t=1$$, we're at the second point.
- When $$t=1/2$$, we're halfway between them.

Here's a recipe for a point on that line:

$$\text{point}=(1-t)(0,0)+t(4,0).$$

We're multiplying and adding coordinates separately. So when $$t=1/2$$, we get:

$$\frac12(0,0)+\frac12(4,0)=(0,0)+(2,0)=(2,0).$$

Halfway! And as $$t$$ moves from 0 to 1, our point slides from the start to the finish.

The numbers $$1-t$$ and $$t$$ are *weights*. They tell us how much each endpoint contributes. At the start, the first point gets all the weight. At the end, the second point does. In between, they share.

This straight-line version is already a Bézier curve, specifically a **linear** one. It isn't very curvy, admittedly. Let's fix that.

## Three Points, One Curve

We'll choose three **control points**, points we use to steer the curve:

$$P_0=(0,0),\qquad P_1=(2,4),\qquad P_2=(4,0).$$

The subscripts are just labels: first point, middle point, last point. The curve will start at $$P_0$$ and end at $$P_2$$. The middle point acts like a handle, pulling the curve toward itself.

How do we turn those points into a curve? By sliding between points, just like before. Only now we do it more than once.

1. Slide from $$P_0$$ to $$P_1$$, using $$t$$.
2. Slide from $$P_1$$ to $$P_2$$, using that *same* $$t$$.
3. Slide between the two points we just found, again using $$t$$.

That last point is a point on our curve. Change $$t$$, repeat the steps, and the point moves along the curve. This repeat-the-sliding recipe has a name, **de Casteljau's algorithm**, but the sliding is the important part.

Let's actually do it at $$t=1/2$$.

- Halfway from $$(0,0)$$ to $$(2,4)$$ is $$(1,2)$$.
- Halfway from $$(2,4)$$ to $$(4,0)$$ is $$(3,2)$$.
- Halfway between *those* points is $$(2,2)$$.

So the curve's halfway-parameter point is $$(2,2)$$. That's **not** the middle control point $$(2,4)$$! A control point helps shape the curve, but the curve doesn't generally pass through it.

<figure>
  <img src="{{ '/images/polynomials-bezier-and-bspline.svg' | relative_url }}" alt="Two curve examples. On the left, a quadratic Bézier curve starts at (0,0), bends toward control point (2,4), passes through (2,2), and ends at (4,0). On the right, two quadratic pieces meet smoothly at (3,4), guided by four control points. Dashed lines connect the control points.">
  <figcaption>Dashed lines connect the control points. The solid curves are the results. The middle dot on the left is the curve point at t = 1/2, not the control point above it.</figcaption>
</figure>

## Where's the Polynomial?

Fair question. We've been sliding things around, not writing $$x^2$$.

For any two points $$A$$ and $$B$$, sliding from one to the other gives $$(1-t)A+tB$$. So our first two slides give:

$$(1-t)P_0+tP_1\qquad\text{and}\qquad(1-t)P_1+tP_2.$$

Now slide between *those* two results:

$$B(t)=(1-t)\bigl((1-t)P_0+tP_1\bigr)+t\bigl((1-t)P_1+tP_2\bigr).$$

That looks busy, but it's the same slide-between-two-things recipe again. Multiply it out and gather the two $$P_1$$ pieces:

$$B(t)=(1-t)^2P_0+2(1-t)tP_1+t^2P_2.$$

There are our polynomials! The weights on the control points are polynomials in $$t$$. The highest power is 2, so this is a **quadratic Bézier curve**.

At $$t=0$$, the weights are 1, 0, and 0, so we get $$P_0$$. At $$t=1$$, they're 0, 0, and 1, so we get $$P_2$$.

At $$t=1/2$$, the weights are $$1/4$$, $$1/2$$, and $$1/4$$. Let's check our earlier answer. First we multiply *both* coordinates of each point by its weight:

$$B(1/2)=\frac14(0,0)+\frac12(2,4)+\frac14(4,0)=(0,0)+(1,2)+(1,0).$$

Now add the first coordinates together, and add the second coordinates together:

$$B(1/2)=(0+1+1,\;0+2+0)=(2,2).$$

Same point, two ways to get there. Nice.

There's one little shift from our earlier polynomial examples. Here $$t$$ is the input, and $$B(t)$$ is the output, a *pair* of numbers. For example, when $$t=1/2$$, the output is $$(2,2)$$.

We can give each half of that output its own name. Call the first coordinate $$x(t)$$ and the second coordinate $$y(t)$$. These mean “the $$x$$ coordinate when the input is $$t$$” and “the $$y$$ coordinate when the input is $$t$$.” The parentheses don't mean multiplication, just like they don't in $$B(t)$$.

Put those two answers side by side and we have the original point:

$$B(t)=\bigl(x(t),y(t)\bigr).$$

So how do we get a recipe for each coordinate? Let's do the same arithmetic we just did at $$t=1/2$$, but keep $$t$$ instead of choosing a number for it. First, put our three control points into the quadratic Bézier formula:

$$B(t)=(1-t)^2(0,0)+2(1-t)t(2,4)+t^2(4,0).$$

Each weight multiplies *both* coordinates of its point, just as it did with the fractions above. One pair at a time:

$$
\begin{aligned}
(1-t)^2(0,0)&=(0,0),\\
2(1-t)t(2,4)&=(4(1-t)t,\;8(1-t)t),\\
t^2(4,0)&=(4t^2,0).
\end{aligned}
$$

Add those three pairs, first coordinates together and second coordinates together:

$$B(t)=\bigl(0+4(1-t)t+4t^2,\;0+8(1-t)t+0\bigr).$$

There are our two recipes, sitting side by side! Let's take the first coordinate and simplify it. It's the recipe we're calling $$x(t)$$:

$$x(t)=0+4(1-t)t+4t^2.$$

Multiply out the $$(1-t)$$:

$$x(t)=4(1-t)t+4t^2=4t-4t^2+4t^2=4t.$$

The two $$t^2$$ pieces cancel. The second coordinate is easier, because its first and last pieces are already zero:

$$y(t)=0+8(1-t)t+0=8t(1-t).$$

So the point returned by our original recipe can also be written:

$$B(t)=\bigl(x(t),y(t)\bigr)=\bigl(4t,8t(1-t)\bigr).$$

Let's make sure we haven't lost our earlier answer. If $$t=1/2$$, then $$x(1/2)=4(1/2)=2$$ and $$y(1/2)=8(1/2)(1-1/2)=2$$. Put them together and we're back at $$(2,2)$$.

Put a $$t$$ in each, and together their answers tell us where to put the dot. We're using $$t$$ from 0 to 1; equal steps in $$t$$ don't necessarily mean equal distances along a curve.

## What About More Handles?

With four control points, the same sliding idea gives a **cubic Bézier curve**:

$$B(t)=(1-t)^3P_0+3(1-t)^2tP_1+3(1-t)t^2P_2+t^3P_3.$$

“Cubic” means the weights have powers up to 3. The curve starts at $$P_0$$ and ends at $$P_3$$; the two middle points help steer it. Cubic Bézier curves show up in SVG paths, among other places.

You don't have to memorize that formula. The same sliding recipe works: slide between neighboring control points, then between the results, until there's only one point left.

We *could* keep adding control points to one Bézier curve. But each extra control point raises the degree of the formula. And moving a control point generally changes the curve across the whole interval, not just near that point.

What if we're drawing a long, complicated shape and want to adjust one part without rearranging the whole thing?

## Enter B-Splines

A **B-spline** makes a longer curve from polynomial pieces. Think of it as a way to use several smaller, coordinated curves instead of asking one giant polynomial to do every job.

The pieces have to meet at the right places. Depending on how we set up the B-spline, they can also meet smoothly, without a sharp corner. Its control points have *local influence*: moving one generally affects only nearby pieces, not the entire curve. How much is “nearby” depends on the spline's degree and its setup.

Let's see one, rather than taking that on faith.

## A Small B-Spline We Can Actually Calculate

Take four control points:

$$P_0=(0,0),\quad P_1=(2,4),\quad P_2=(4,4),\quad P_3=(6,0).$$

The right-hand picture above shows them. For this particular **quadratic** B-spline, we'll make two quadratic Bézier pieces. First, find the midpoint of the two middle control points:

$$M=\frac{P_1+P_2}{2}=(3,4).$$

Now give each piece three control points:

- First piece: $$P_0, P_1, M$$.
- Second piece: $$M, P_2, P_3$$.

Each piece uses the quadratic Bézier recipe we already know. The first starts at $$P_0$$ and ends at $$M$$. The second starts at $$M$$ and ends at $$P_3$$. So they meet at $$(3,4)$$.

Do they meet smoothly? As the first piece arrives at $$M$$, it's heading from $$P_1$$ toward $$M$$, to the right. As the second leaves $$M$$, it's heading from $$M$$ toward $$P_2$$, also to the right. Those two arrows both have the same length, too, so the pieces have matching directions *and* matching rates at the join.

Notice the local part: $$P_0$$ is used only by the first piece, so moving it changes that piece but not the second. Likewise, moving $$P_3$$ changes only the second piece. The middle points contribute to both pieces here, because they also determine $$M$$.

## Knots Are Bookmarks, Not Extra Dots

How does a B-spline know where one piece ends and another begins? It has a list of numbers called **knots**. These are positions in the input parameter, not extra points that we draw.

For our example, a knot list is:

$$[0,0,0,1,2,2,2].$$

The two pieces use the parameter intervals from 0 to 1 and from 1 to 2. At 1, we switch pieces, and they meet at $$M$$. The repeated knots at the ends are part of this particular *clamped* setup, which makes the curve start at the first control point and end at the last one.

To use our earlier Bézier formula, feed the first piece $$t$$ on the first interval. For the second piece, feed it $$t-1$$ instead. That way, each piece gets its own input from 0 to 1.

Other knot choices and degrees give other B-splines. Repeating knots can change how smoothly pieces meet, so we shouldn't assume every B-spline join is as smooth as this one. And a B-spline doesn't generally pass through all its control points.

## The Same Recipe in Code

Here's the sliding version. It draws nothing by itself; it returns one point for an input parameter. A drawing program can sample many parameter values and connect the resulting points to approximate the curve.

```ts
type Point = readonly [number, number];

function slide(a: Point, b: Point, t: number): Point {
  return [(1 - t) * a[0] + t * b[0], (1 - t) * a[1] + t * b[1]];
}

function quadratic(a: Point, b: Point, c: Point, t: number): Point {
  const first = slide(a, b, t);
  const second = slide(b, c, t);
  return slide(first, second, t);
}

function exampleSpline(t: number): Point {
  if (!Number.isFinite(t) || t < 0 || t > 2) {
    throw new RangeError("t must be between 0 and 2");
  }

  const p0: Point = [0, 0];
  const p1: Point = [2, 4];
  const p2: Point = [4, 4];
  const p3: Point = [6, 0];
  const middle = slide(p1, p2, 0.5);

  return t <= 1
    ? quadratic(p0, p1, middle, t)
    : quadratic(middle, p2, p3, t - 1);
}

exampleSpline(0);   // [0, 0]
exampleSpline(1);   // [3, 4], where the pieces meet
exampleSpline(2);   // [6, 0]
```

This function implements **our particular example**, not a general B-spline evaluator. For other control points, degrees, or knot lists, we'd need a more general recipe.

And that's the bonus: the same kind of polynomial pieces we used to hit chosen values can also blend control points into shapes. Bézier curves give us a small set of handles; B-splines let us join pieces and make more local adjustments.
