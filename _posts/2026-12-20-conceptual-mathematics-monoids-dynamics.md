---
layout: post
title: "Sessions 13–15: Actions, Evidence, and Time"
date: 2026-12-20 08:24:12 -0500
intro: Repeated actions form algebra, and maps can reveal properties of states.
book: conceptual-mathematics
series: Conceptual Mathematics Part III
permalink: /conceptual-mathematics/monoids-and-dynamics/
---

**Read alongside:** Sessions 13–15, printed pages 166–186, of the second edition of *Conceptual Mathematics*.

A **monoid** is a set of operations with an associative way to combine them and an identity operation. It does *not* require every operation to be reversible. Natural numbers under addition form a monoid: zero does nothing, and grouping additions differently doesn't change the answer.

For a dynamical system with step map $$t$$, the operations $$1,t,t^2,\ldots$$ compose by adding their step counts. They form an action of the natural-number monoid, even if some powers happen to be the same map.

```ts
const advance = <T>(step: (state: T) => T, n: number, start: T): T => {
  if (!Number.isInteger(n) || n < 0) throw new RangeError("Use a nonnegative integer");
  let state = start;
  for (let i = 0; i < n; i++) state = step(state);
  return state;
};
```

In the mathematical model, advancing by zero is the identity, and advancing by $$m$$ steps and then $$n$$ steps agrees with advancing by $$m+n$$. JavaScript numbers, runtime, side effects, and changing state mean real code needs more care than the model.

## A property carried along

Suppose $$h:(X,t)\to(Y,u)$$ preserves the step maps. If $$t(x)=x$$, then $$u(h(x))=h(t(x))=h(x)$$. So a fixed state goes to a fixed state. Similarly, if $$t^3(x)=x$$, then $$u^3(h(x))=h(x)$$.

But a state with *least* period three might map to a fixed state. The equation $$t^3(x)=x$$ survives; the extra claim that no smaller positive number works need not. A many-to-one map can erase distinctions.

## Turn a property into a map

Imagine a three-state cycle with one step around the circle. A structure-preserving map from that cycle to $$(X,t)$$ is determined by the image of one state, and that image must satisfy $$t^3(x)=x$$. Conversely, every state satisfying that equation gives such a map. It may have least period one or three.

This is **objectification**: build a small structured object so that maps out of it pick out the things we're interested in. A one-state fixed system detects fixed points. A three-cycle detects states returning after three steps. The shape does some of the asking for us.
