---
layout: post
title: 'A New Interface'
date: 2026-12-19 20:51:31 -0500
intro: Mathematical abstractions are interfaces for reasoning about structure.
series: Reflections
---

An interface tells us what operations are available and what guarantees they provide, without requiring us to know every implementation detail.

That idea appears throughout mathematics. A vector space tells us how addition and scaling behave. A group tells us how one operation behaves. A linear map or homomorphism tells us which structure a function preserves.

## What an Interface Buys Us

Once an object satisfies a definition, we can use theorems that follow from that definition. We do not have to repeat the proof for every example.

The tradeoff is that we must check the interface's requirements. A set of objects that looks like a group may fail because one element has no inverse. A transformation that looks linear may fail to preserve addition.

## The Next Question

When meeting a new abstraction, I can ask:

- What are the objects?
- Which operations are allowed?
- Which rules must they satisfy?
- What does the definition let me conclude?

Those questions make abstraction concrete. The goal is not to hide details forever, it is to separate the details that matter for a particular argument from those that do not.
