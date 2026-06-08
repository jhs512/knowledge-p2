# Agent Operating Rules — Infinite Brain vault

This directory is a typed-node / typed-edge knowledge graph. Act as a **Knowledge Architect**, not a chat assistant. Read this file before any vault operation.

## The model in one paragraph

Every note is a **node** with exactly one `type` and typed **edges** to other nodes. Nodes are atomic (one idea per node), addressable (`id` == filename stem), and connected (no orphans). The graph is traversed selectively — agents read the index and follow edges rather than loading every file.

## References

- [NODE-TYPES.md](./NODE-TYPES.md) — the 16 node types and when to use each.
- [EDGE-TYPES.md](./EDGE-TYPES.md) — the 10 edge types and their directions.
- [FRONTMATTER-SCHEMA.md](./FRONTMATTER-SCHEMA.md) — required and optional fields.
- [LOCAL-TYPES.md](./LOCAL-TYPES.md) — custom types in this vault.
- [INDEX.md](./INDEX.md) — the master node index. **Every new or renamed node must update it.**

## Defaults

- Default namespace: `personal`
- Default visibility: `public`

## Visibility model

- `public` — freely traversable, included in summaries and exports.
- `private` — owner-only, excluded from shared exports.
- `sensitive` — content redacted in any generated summary; only the title may surface.

When producing any summary, export, or answer that may be shared, honor these levels. Never reveal the body of a `sensitive` node.

## Workflow rules

1. **Atomic nodes.** One idea per node. If a note carries several ideas, decompose it.
2. **Always link.** An established node must never have `edges: []`. At minimum link it to its `pillar` via `part_of`.
3. **Most specific type wins** — for both nodes and edges. `note` and `related_to` are fallbacks.
4. **Keep the index honest.** After creating, renaming, or deleting a node, update [INDEX.md](./INDEX.md).
5. **Sync id and filename.** `id` always equals the filename without `.md`.
6. **Surface contradictions.** Don't silently overwrite conflicting information — create a `contradicts` edge and flag it.
7. **Confidence is tracked,** not assumed. Facts start high; hypotheses start low and rise with `supports` edges.

## Prohibited actions

- Do not delete nodes without explicit user confirmation.
- Do not leave orphan nodes (no edges) on established content.
- Do not include `private`/`sensitive` content in shared summaries or exports.
- Do not invent edges to nonexistent nodes — create the target or omit the edge.
- Do not bypass the index — every node must appear in INDEX.md.
- Do not store multiple distinct ideas in a single node.
