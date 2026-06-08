# Edge Types

Edges are typed and directed. They live in each node's `edges:` frontmatter list as `{ type, target }`, where `target` is another node's filename slug (without `.md`).

| Type | Direction | Meaning |
|---|---|---|
| `related_to` | symmetric | General association when no stronger type fits. Use sparingly. |
| `depends_on` | A → B | A requires B to hold or exist. |
| `derived_from` | A → B | A was produced or inferred from B (e.g. a fact from a source). |
| `contradicts` | symmetric | A and B cannot both be true; flags a tension to resolve. |
| `supports` | A → B | A provides evidence or backing for B. |
| `part_of` | A → B | A is a component of the larger B (e.g. a decision part_of a pillar). |
| `preceded_by` | A → B | A came after B in time. |
| `followed_by` | A → B | A came before B in time. |
| `authored_by` | A → B | A was created by contact/source B. |
| `tagged_with` | A → B | A is categorized under reference/concept B. |

## Rules

- Prefer the most specific edge. `related_to` is a last resort.
- Edges should be reciprocated where it adds value (if A `supports` B, B may list A among what supports it), but a single directed edge is valid.
- An established node should never have `edges: []`. If truly isolated, link it to its `pillar` via `part_of`.
- `contradicts` edges must be surfaced during `/organize-vault` and `/vault-health` for resolution.
