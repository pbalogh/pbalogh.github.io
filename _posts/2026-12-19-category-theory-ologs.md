---
layout: post
title: 'Ologs'
date: 2026-12-19 21:18:03 -0500
intro: An olog uses types and functional relationships to organize knowledge.
book: category-theory-for-the-sciences
series: The Category of Sets
permalink: /category-theory-for-the-sciences/ologs/
---

An olog describes a domain using types of things and arrows that represent functional relationships between them. A TypeScript developer can picture the types as familiar declarations and the arrows as typed functions. The olog is the mathematical model, not a TypeScript interface, and its labels make the intended meaning explicit.

## A Small Catalog Example

Suppose a catalog has these types:

- a library copy,
- a catalog record,
- a title,
- a publisher.

An arrow from library copies to catalog records means each copy has one record in this model. An arrow from catalog records to titles assigns each record its title. In code, these might be represented by functions with signatures like `(copy: LibraryCopy) => CatalogRecord` and `(record: CatalogRecord) => Title`. Following both arrows gives a composed relationship from copies to titles.

The arrows are intended to be mathematical functions. If a library copy could have several records, or a record several titles, the model would need to represent that multiplicity explicitly rather than quietly treating it as a function. A TypeScript array return type, for example, describes a different kind of output from one single title.

## Paths Express Claims

If two paths begin and end at the same types, we can ask whether they express the same relationship. That is the same idea as a commutative diagram, now applied to a model of knowledge.

The diagram does not make the claims true in the real world. It records a proposed structure, and people still need to decide whether the types and relationships accurately describe the domain. Declaring the corresponding TypeScript types would not prove those assumptions either.

This separation is useful: the formal model makes assumptions visible, while the labels keep the model connected to the subject it describes.
