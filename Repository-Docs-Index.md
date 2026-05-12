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

1. Add the file under `docs/subcategory`.
2. Use a clear lowercase filename with hyphens.
3. Link the file from this page.
4. Keep implementation details in the repo doc.
5. Use the Wiki for navigation, summaries, and contributor-friendly explanations.

---

# Documentation rule

Use this layout:

```text
README = short project overview
docs/ = technical code documentation
Wiki = documentation index, summaries, and contributor navigation