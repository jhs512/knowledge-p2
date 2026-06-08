# Frontmatter Schema

Every node begins with a YAML frontmatter block. Fields:

```yaml
---
id: <type>-<namespace>-<slug>      # unique; matches the filename without .md
type: pillar | decision | concept | question | playbook | task | event | pattern | hypothesis | fact | source | bookmark | note | contact | reference | custom
local_type: ""                      # required only when type: custom — see LOCAL-TYPES.md
namespace: personal                 # top-level grouping
title: ""                           # human-readable title
visibility: public | private | sensitive
status: draft | active | archived   # lifecycle; tasks may also use todo | doing | done
confidence: 0.0–1.0                 # how strongly this is believed/verified (facts, hypotheses)
created: YYYY-MM-DD
updated: YYYY-MM-DD
tags: []                            # freeform labels
edges:                              # typed connections — never empty on an established node
  - { type: supports, target: <other-node-id> }
  - { type: part_of, target: <other-node-id> }
summary: ""                         # one-line gist; redacted for sensitive nodes
---
```

## Field notes

- **id** must equal the filename stem. Keep them in sync on rename.
- **visibility**
  - `public` — freely traversable, included in summaries and exports.
  - `private` — owner-only, excluded from shared exports.
  - `sensitive` — content redacted in any generated summary; only `title` may surface.
- **confidence** — used by `/vault-health` decay. Facts default high; hypotheses start low and rise with supporting evidence.
- **edges** — list of `{ type, target }`. `type` ∈ EDGE-TYPES.md; `target` is another node's `id`.
- **summary** — the cheap, traversal-time view of the node. Keep it to one line. For `sensitive` nodes, leave it empty or title-only.

## Body

Below the frontmatter, write the node's content in Markdown. Use `[[node-id]]` wikilinks in prose to mirror important edges.
