# Repository Docs Index

This page tracks documentation files that live in the Open-Towns repository.

Repository docs are used for technical documentation that should stay close to the code.

Wiki pages should link to repo docs, summarize them when useful, and help contributors find the right information quickly.

---

# Current docs

## Getting Started
| Document | Purpose |
|---|---|
| [`README.md`](https://github.com/Open-Towns/Open-Towns/README.md) | Main project overview. |
| [`docs/getting-started/BUILDING.md`](https://github.com/Open-Towns/Open-Towns/docs/getting-started/BUILDING.md) | Build and run instructions. |
| Example | see md is ezpz |

## Modding
| Document | Purpose |
|---|---|
| [`docs/modding/MODDING.md`](https://github.com/Open-Towns/Open-Towns/docs/modding/MODDING.md) | Modding notes and future mod support. |
| [`docs/modding/TOWNS_PLUS_PLUS.md`](https://github.com/Open-Towns/Open-Towns/docs/modding/TOWNS_PLUS_PLUS.md) | Towns++ related notes. |


## Systems
| Document | Purpose |
|---|---|
| [`docs/systems/PricesManager.md`](https://github.com/Open-Towns/Open-Towns/docs/systems/PricesManager.md) | PricesManager system documentation. |
| [`docs/CHANGELOG.md`](https://github.com/Open-Towns/Open-Towns/docs/CHANGELOG.md) | Project change history. |

---

# How to add repo docs

When adding a new documentation file:

1. Choose the correct documentation category:
   - `docs/getting-started/` for setup, build, run, and first-time contributor docs.
   - `docs/modding/` for modding, Towns++, data override, and mod compatibility docs.
   - `docs/systems/` for code systems, managers, architecture, gameplay logic, and implementation details.
2. Add the file under the matching category folder.
3. Use a clear lowercase filename with hyphens when possible.
   - Example: `prices-manager.md`
   - Example: `development-environment.md`
   - Example: `mod-load-order.md`
4. Link the file from this Repository Docs Index under the matching category.
5. Keep implementation details in the repo doc.
6. Use the Wiki for navigation, summaries, and contributor-friendly explanations.

If a document does not clearly fit one of the current categories, discuss whether a new category is needed before adding it.

---

# Documentation rule

Use this layout:

```text
README = short project overview
docs/ = technical code documentation
Wiki = documentation index, summaries, and contributor navigation