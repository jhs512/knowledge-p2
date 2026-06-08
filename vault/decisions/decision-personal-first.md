---
id: decision-personal-first
type: decision
local_type: ""
namespace: personal
title: Adopt the Infinite Brain vault
visibility: public
status: active
confidence: 1.0
created: 2026-06-08
updated: 2026-06-08
tags: [meta, example]
edges:
  - { type: part_of, target: pillar-personal-foundation }
  - { type: supports, target: pillar-personal-foundation }
summary: Decision to run this directory as a typed-node / typed-edge Infinite Brain vault.
---

## Body

**Decision.** Run this `vault/` directory as an Infinite Brain knowledge graph: every
note is a typed node, every connection a typed edge.

**Why.** Atomic, typed, linked notes are cheaper to traverse and far more reusable than
freeform documents. Agents can answer questions by following edges instead of re-reading
everything.

**Alternatives considered.** Plain folders of Markdown; a single growing document. Both
lose the typed-edge structure that makes selective traversal possible.

**Consequences.** New content goes through `/convert-note`, which decomposes raw material
into atomic nodes wired into the graph. This decision is `part_of` and `supports` the
root [[pillar-personal-foundation]].

This is an example node created by `/init-vault` — replace it with your real decisions.
