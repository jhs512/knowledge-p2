# Local (Custom) Types

When a node doesn't fit any of the 16 standard node types, set `type: custom`, declare a `local_type`, and document it here so the taxonomy stays legible.

| local_type | Defined | Purpose | Example node |
|---|---|---|---|
| _(none yet)_ | — | — | — |

## How to add one

1. Confirm no standard type in [NODE-TYPES.md](./NODE-TYPES.md) fits.
2. Add a row above with a short, lowercase `local_type` slug.
3. In the node frontmatter set `type: custom` and `local_type: <slug>`.
4. Store the file under `custom/`.
