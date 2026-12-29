---
layout: post
title: 'Linear Algebra, Part 5'
date: 2026-12-19 20:51:13 -0500
intro: Once we choose bases, a matrix records what a linear map does to each basis vector.
series: Linear Algebra
---

Remember a **linear map**? It's a function that takes a vector and gives us another vector, while playing nicely with two things: adding vectors and scaling them. We can add or scale the inputs first and then use the function, or use the function on each input first and then add or scale the results. Either way, we get the same answer.

A linear map can be described by a formula, but it can also be represented by a matrix. The matrix is not the map by itself, it is the map written using chosen bases for its input and output spaces.

Think of a matrix as a little instruction sheet for a particular choice of measuring sticks. Change the measuring sticks, and the numbers on the sheet can change, even if the transformation itself doesn't.

## A Map Is Determined by a Basis

Suppose $$f:V\to W$$ is linear, and $$v_1,\ldots,v_n$$ is a basis for $$V$$.

In other words, $$f$$ is a function that takes vectors from one vector space, $$V$$, and gives us vectors in a vector space called $$W$$. The arrow tells us which way the function goes. Saying $$f$$ is *linear* means it respects adding vectors and scaling them, as we saw in Part 2.

Do $$V$$ and $$W$$ have to be different spaces? Nope! For example, “double both coordinates” takes a pair to another pair:

$$(a,b)\longmapsto(2a,2b).$$

We can choose $$V$$ and $$W$$ to be the same space here, the space of pairs of real numbers.

But they *can* be different. The function “add the coordinates” takes a pair and returns a single number:

$$(a,b)\longmapsto a+b.$$

Here $$V$$ is the space of pairs, and $$W$$ is the space of real numbers. This function is linear too: adding two pairs before adding their coordinates gives the same answer as adding each pair's coordinates first and then adding the results. Scaling works the same way. A linear map doesn't have to return the same kind of vector it was given.

The list $$v_1,\ldots,v_n$$ is our set of building-block vectors for the input space $$V$$. The subscripts label them, and $$n$$ is how many there are. Because they're a basis, we can build every vector in $$V$$ by scaling and adding them, and there's exactly one choice of scalars that builds each vector.

Let's call one of those input vectors $$x$$. Its unique recipe looks like this:

$$x=\alpha_1v_1+\cdots+\alpha_nv_n.$$

Here each $$\alpha$$ (“alpha”) is a scalar, a number telling us how much of its matching basis vector to use. The dots mean we keep going in the same pattern through all $$n$$ basis vectors.

Because $$f$$ respects scaling and addition, applying it to the whole recipe gives the same answer as applying it to each building block first and then using the same scalars:

$$f(x)=\alpha_1f(v_1)+\cdots+\alpha_nf(v_n).$$

So if we know what $$f$$ does to each basis vector, we know what it does to every vector.

Here's a slightly weird magic-wand analogy. Imagine a wand that turns things upside down, and someone asks you to turn everything in your house upside down. You could point it at every object one by one, or step outside and point it at the whole house. Voilà!

For our analogy, the wand has a special rule: transforming the assembled house gives the same result as transforming its ingredients separately and putting them back together according to the same recipe. That's the part that resembles linearity. The basis vectors are our ingredients, and $$f$$ is the wand. Instead of working out what $$f$$ does to every possible vector one at a time, we can work out what it does to the basis vectors, then use those results to build the answer for any vector.

Let's put some actual vectors and numbers into that. Suppose our input space is $$\mathbb{R}^2$$, with basis vectors $$v_1=(1,0)$$ and $$v_2=(0,1)$$. We'll use the scalars 3 and 2 to build an input vector:

$$x=3v_1+2v_2=3(1,0)+2(0,1)=(3,2).$$

With this particular basis, we can also read that backwards. The coordinates $$(3,2)$$ are a pair of instructions: use 3 as the scalar for $$v_1$$, and 2 as the scalar for $$v_2$$. Scale those basis vectors and add them, and we get $$(3,2)$$.

Now give that vector to a linear function. For this example, let's use $$f(a,b)=(2a+b,3b)$$. The function takes a pair of numbers and returns a new pair. Feeding it $$(3,2)$$ gives:

$$f(3,2)=(2(3)+2,\;3(2))=(8,6).$$

But we could get the same answer another way. Instead of feeding $$(3,2)$$ directly to $$f$$, let's feed the two basis vectors to it separately:

$$f(v_1)=f(1,0)=(2,0),\qquad f(v_2)=f(0,1)=(1,3).$$

Now go back to the instructions hidden in $$(3,2)$$: take 3 of the first ingredient and 2 of the second. But this time, the ingredients are the vectors *after* $$f$$ has processed them. Multiply $$f(v_1)=(2,0)$$ by 3, multiply $$f(v_2)=(1,3)$$ by 2, and add:

$$3f(v_1)+2f(v_2)=3(2,0)+2(1,3)=(6,0)+(2,6)=(8,6).$$

Same answer! Because $$f$$ is linear, it respects the original recipe: applying $$f$$ to $$3v_1+2v_2$$ gives the same result as applying $$f$$ to each basis vector first, then combining the results with 3 and 2. Once we know what the function does to each basis vector, we can use this trick for any input vector in the space.

We chose the standard basis here, so the pair $$(3,2)$$ happens to give the scalars directly. With a different basis, we'd first need to find the scalars that build that same vector from the new basis vectors.

In humanspeak: we got lucky because our building blocks were especially tidy. The first, $$(1,0)$$, is an arrow of length 1 along the x-axis. The second, $$(0,1)$$, is an arrow of length 1 along the y-axis. To reach $$(3,2)$$, we take 3 copies of the first and 2 of the second. That's why we could use 3 and 2 directly on the two vectors after $$f$$ transformed them.

Different building blocks can mean different instructions for reaching the *same* vector. For example, suppose we use $$(1,1)$$ and $$(1,-1)$$ instead, the diagonal basis vectors from Part 3. To build $$(3,2)$$ this time, we need 2.5 copies of the first and 0.5 of the second:

$$2.5(1,1)+0.5(1,-1)=(2.5,2.5)+(0.5,-0.5)=(3,2).$$

So if we transform *those* basis vectors with $$f$$ first, the scalars we'd use on the results are 2.5 and 0.5, not 3 and 2. The vector and its final output haven't changed, just the recipe we use to build them.

Now choose a basis for $$W$$ as well. Write each output $$f(v_i)$$ in that basis. Those output coordinates become the entries in column $$i$$ of a matrix. The matrix has one column for each input basis vector and one row for each output coordinate.

## A Small Calculation

Consider the map from $$\mathbb{R}^3$$ to $$\mathbb{R}^2$$ represented by:

$$A=\begin{bmatrix}2&1&-1\\0&3&4\end{bmatrix}.$$

For the input vector $$x=(1,2,-1)$$, matrix-vector multiplication gives:

$$Ax=\begin{bmatrix}2&1&-1\\0&3&4\end{bmatrix}
\begin{bmatrix}1\\2\\-1\end{bmatrix}
=\begin{bmatrix}5\\2\end{bmatrix}.$$

Each output coordinate is a row of the matrix dotted with the input coordinates.

Let's do those rows rather than just pointing at them and hoping they behave:

- First row: $$2(1)+1(2)+(-1)(-1)=2+2+1=5$$.
- Second row: $$0(1)+3(2)+4(-1)=0+6-4=2$$.

So the output is $$(5,2)$$. “Dotted with” just means multiply matching positions and add the results, an operation we'll give more attention in Part 8.

We can also read the same calculation by columns. The input $$(1,2,-1)$$ says “take one copy of the first column, two of the second, and minus one of the third.” Those columns are the map's outputs for the three standard input basis vectors.

The matrix turns the abstract instruction “apply this linear map” into an organized calculation. It also depends on the bases we selected, change the bases and the matrix may change even though the underlying map has not.

## Composing Maps

Matrices preserve more than individual map outputs. If the output basis for one map is the input basis for the next, then composing the maps corresponds to multiplying their matrices:

$$M(g\circ f)=M(g)M(f).$$

This is why matrices are useful: they turn operations on linear maps into concrete algebra. The next question is how to change the coordinates when a different basis makes a calculation easier.

The rightmost matrix acts first, just like the innermost function call in `g(f(x))`. The order matters: a matrix can't do its job until it receives an input in the coordinates it expects.
