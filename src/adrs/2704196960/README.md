---
id: '2704196960'
title: Infra, Platform, and Product as shared vocabulary
state: Draft
created: 2026-12-12
tags: [engineering, terminology]
category: General
---

# Infra, Platform, and Product as shared vocabulary

## Context

When someone calls a change “platform work,” they might mean the tooling being
built or the team doing the work. The distinction matters when one engineer
provisions a database, builds a framework, and ships a feature.

## Decision

When discussing a software product or a piece of engineering work, we **SHOULD**
choose the term that describes what it provides and who uses it.

- **Infra** provisions and operates the resources that software runs on, such
  as compute, networking, and storage.
- **Platform** gives engineers reusable tools, frameworks, and abstractions for
  building, deploying, or operating software. For example, a deployment tool
  lets engineers run a service on the compute that Infra provides.
- **Product** implements the rules and workflows of a particular domain. It
  uses infrastructure and platform capabilities to deliver behavior that people
  or other systems rely on.

## Using the vocabulary

Consider a change to let customers cancel an order. Provisioning the database
that stores orders is Infra work. Building a shared framework that services
use to connect to a database is Platform work. Deciding which orders can still
be canceled and implementing that rule is Product work.

One engineer can do all of this. A team or product can span categories too.
When the distinction matters, name the part under discussion. Use team names
or people's names when assigning ownership.
