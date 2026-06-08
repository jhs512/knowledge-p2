# Node Types

Every node has exactly one `type`. Pick the most specific type that fits. When nothing fits, use `custom` and document the local type in [LOCAL-TYPES.md](./LOCAL-TYPES.md).

| Type | Folder | Purpose |
|---|---|---|
| `pillar` | `pillars/` | A foundational, long-lived area or theme that organizes everything under it. The roots of the graph. |
| `decision` | `decisions/` | A choice that was made, with its rationale, alternatives, and consequences. |
| `concept` | `concepts/` | A reusable idea, definition, or mental model. Atomic and timeless. |
| `question` | `questions/` | An open question driving inquiry. Resolves into facts, concepts, or decisions. |
| `playbook` | `playbooks/` | A repeatable procedure, checklist, or how-to. |
| `task` | `tasks/` | A unit of work to be done. Has a status. |
| `event` | `events/` | Something that happened at a point in time. Anchors the timeline. |
| `pattern` | `patterns/` | A recurring structure, heuristic, or observed regularity. |
| `hypothesis` | `hypotheses/` | A testable proposition, not yet confirmed. Tracks confidence. |
| `fact` | `facts/` | A verified, atomic statement believed true. |
| `source` | `sources/` | An origin of information: a book, paper, talk, person-as-source. |
| `bookmark` | `bookmarks/` | A pointer to external content worth returning to (lighter than a source). |
| `note` | `notes/` | Freeform thinking that hasn't yet decomposed into atomic typed nodes. |
| `contact` | `contacts/` | A person or organization. |
| `reference` | `references/` | A stable lookup: glossary entry, spec, canonical table. |
| `custom` | `custom/` | Anything that doesn't fit above. Must declare a `local_type` in frontmatter and an entry in LOCAL-TYPES.md. |

## Naming

Files are named `<type>-<namespace>-<slug>.md`, e.g. `decision-personal-first.md`, `concept-work-okr.md`. Keep slugs short and kebab-case.
