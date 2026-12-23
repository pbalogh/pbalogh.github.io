---
layout: post
title: "Article III and Sessions 11–12: Sets With Jobs"
date: 2026-12-20 08:24:11 -0500
intro: Add structure to a set, and the maps have new responsibilities.
book: conceptual-mathematics
series: Conceptual Mathematics Part III
permalink: /conceptual-mathematics/structured-sets/
---

**Read alongside:** Article III and Sessions 11–12, printed pages 135–165, of the second edition of *Conceptual Mathematics*.

A set of states is useful. A set of states *plus a rule for what happens next* tells a story. A discrete dynamical system is a set $$X$$ with an endomap $$t:X\to X$$. Apply $$t$$ once for one step, twice for two steps, and so on.

```ts
type State = "idle" | "working" | "done";
type ReachableAfterOneStep = "working" | "done";

const next = (state: State): ReachableAfterOneStep =>
  state === "idle" ? "working" : "done";
```

<figure>
  <img src="{{ '/images/state-set-and-transition.svg' | relative_url }}" alt="The left panel lists idle, working, and done as a set. The right panel shows the same states with next arrows: idle goes to working, working goes to done, and done loops to itself.">
</figure>

An object in this category is the whole pair $$(X,t)$$, not just the set $$X$$. A map $$h:(X,t)\to(Y,u)$$ must respect both systems:

$$h\circ t=u\circ h.$$

Here, $$X$$ is the three values in `State`, and $$Y=t(X)$$ is the set of states reachable after at least one step from any state in $$X$$. Starting from `idle`, `working`, and `done`, one step reaches `working`, `done`, and `done`, so $$Y=\{working,done\}$$. Later steps stay in $$Y$$, and `idle` is not in it. The map $$h:X\to Y$$ takes any state to the result of one `next` step (in fact, you could call it "the map to where the next step will take you", but "h" is shorter), so $$h(x)=t(x)$$. The map $$u:Y\to Y$$ is the same `next` rule restricted to $$Y$$: `working` goes to `done`, and `done` stays `done`.

```ts
const h = next;
const u: Record<ReachableAfterOneStep, ReachableAfterOneStep> = {
  working: "done",
  done: "done",
};

const states: readonly State[] = ["idle", "working", "done"];
const preservesEveryTransition = states.every(
  (state) =>
    h(next(state)) === u[h(state)],
);
```

<figure>
  <img src="{{ '/images/state-system-map.svg' | relative_url }}" alt="All three source states are shown: idle moves to working, working to done, and done stays done. The map h sends idle to working, working to done, and done to done in Y, which contains working and done. The target map u sends working to done and keeps done fixed.">
</figure>

Start at `idle`. The top route takes one source step to `working`, then applies $$h$$ to reach `done`. The bottom route applies $$h$$ first, reaching `working` in $$Y$$, then applies $$u$$ to reach `done`. Both routes agree. `preservesEveryTransition` checks this for all three states in $$X$$. The type checker verifies the input and output types; the separate check verifies that the two routes really agree.

## Graphs have structure, too

A directed graph has a set of vertices, a set of edges, and source and target maps from edges to vertices. A graph map sends vertices to vertices and edges to edges, preserving both endpoints. Parallel edges and loops are allowed in this model.

```ts
type Graph<V, E> = {
  vertices: readonly V[];
  edges: readonly E[];
  source: (edge: E) => V;
  target: (edge: E) => V;
};
```

That type describes some data, not the mathematical guarantees that every listed edge has endpoints among the listed vertices. In a **reflexive** graph, each vertex also has a specified identity loop, and maps must preserve those loops.

A **diagram** is a collection of objects and maps arranged according to a shape. For example, a family with two parent maps has one set of people and two endomaps; a map between two such diagrams must commute with *both* parent maps.

Let's make that concrete. Imagine a family record where each person has two specified parents, also in the set. We have another record for the same people, but it uses unique ID codes instead of names. The map $$h$$ translates each person to their ID. In our example, Ada's first parent is Bea and her second parent is Cal.

<figure>
  <img src="{{ '/images/family-parent-maps.svg' | relative_url }}" alt="Two diagrams compare a family record using names with one using IDs. For the first parent, Ada goes to Bea and A17 goes to B42; translating either before or after finding the parent ends at B42. For the second parent, Ada goes to Cal and A17 goes to C31; both routes end at C31.">
</figure>

Take the first parent: find Bea first and translate her name to `B42`, or translate Ada to `A17` first and find `A17`'s first parent. Either way, we get `B42`. The second parent works the same way, both routes lead to `C31`. That's what **commute with both parent maps** means: the translation must preserve the first-parent relationship *and* the second-parent relationship, for every person, not just Ada. The picture shows only Ada's part of the records, not all the other people and parent arrows.

Here's the part of that picture we can write in TypeScript. Each function has an argument type and a return type, just as each map has a set it starts from and a set it lands in:

```ts
const personIds = { Ada: "A17", Bea: "B42", Cal: "C31" } as const;
type PersonName = keyof typeof personIds; // "Ada" | "Bea" | "Cal"
type PersonId = (typeof personIds)[PersonName]; // "A17" | "B42" | "C31"

// h: translate a name to its corresponding ID.
// The generic return type remembers which ID goes with each name.
function toId<Name extends PersonName>(name: Name): (typeof personIds)[Name] {
  return personIds[name];
}

// These tables contain only the parent relationships shown in the picture.
const parentsByName = { Ada: { first: "Bea", second: "Cal" } } as const;
const parentsById = { A17: { first: "B42", second: "C31" } } as const;

const firstParentByName = (name: "Ada"): "Bea" => parentsByName[name].first;
const secondParentByName = (name: "Ada"): "Cal" => parentsByName[name].second;
const firstParentById = (id: "A17"): "B42" => parentsById[id].first;
const secondParentById = (id: "A17"): "C31" => parentsById[id].second;

// Find Ada's first parent, then translate, or translate Ada, then find the parent.
const firstViaName = toId(firstParentByName("Ada")); // "B42"
const firstViaId = firstParentById(toId("Ada")); // "B42"

// Do the same for her second parent.
const secondViaName = toId(secondParentByName("Ada")); // "C31"
const secondViaId = secondParentById(toId("Ada")); // "C31"
```

For example, `firstParentByName` takes `"Ada"` and returns `"Bea"`, while `firstParentById` takes `"A17"` and returns `"B42"`. `toId` takes a `PersonName` and returns the matching `PersonId`, its generic type keeps that match precise, so TypeScript knows `toId("Ada")` is `"A17"`. The four parent functions are deliberately limited to Ada's part of the picture, they don't pretend to describe Bea's or Cal's parents. The full mathematical parent maps would need to give a parent for every person in the set. Matching types alone don't prove that the two routes agree; here we can see the results agree for Ada.

This is a simplified model, not a claim that every real family record has two known parents for everyone. The same principle handles a state machine, a graph, or another pattern: choose the structure first, then ask which functions preserve it.

The point isn't that every structured set is secretly the same thing. It's that categories let us keep asking the same questions while changing what counts as an object and a valid map.

Suppose two programs represent the same light switch differently: one uses `"off" | "on"`, the other uses `0 | 1`. A translator should do more than return the right *type*: flipping the switch before translating should give the same result as translating first and then flipping.

TypeScript can check the inputs and outputs, but it won't generally prove that this behavioral promise holds. In this example, mathematicians call a function that keeps the promise a **map** between the two systems. That's not a JavaScript `Map`.
