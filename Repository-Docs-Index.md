# Repository Docs Index

This page tracks documentation files that live in the Open-Towns repository.

Repository docs are used for technical documentation that should stay close to the code.

Wiki pages should link to repo docs, summarize them when useful, and help contributors find the right information quickly.

---

# Current docs

| Document | Purpose | Location |
|---|---|---|
| [PricesManager](https://github.com/Open-Towns/Open-Towns/blob/main/docs/prices-manager.md) | Explains base item value calculation, military item stat pricing, price rules from `prices.xml`, and caravan vendor markup behavior. | `docs/prices-manager.md` |

---

# How to add repo docs

When adding a new documentation file:

1. Add the file under `docs/`.
2. Use a clear lowercase filename with hyphens.
3. Link the file from this page.
4. Keep implementation details in the repo doc.
5. Use the Wiki for navigation, summaries, and contributor-friendly explanations.

---

# Suggested future docs

| Suggested document | Purpose |
|---|---|
| `docs/project-structure.md` | Explains the main folders, source layout, and where contributors should start. |
| `docs/building-open-towns.md` | Explains how to build and run Open-Towns locally. |
| `docs/mod-loading.md` | Explains the current and planned mod loading system. |
| `docs/data-files.md` | Explains game data files, XML formats, and loading rules. |
| `docs/ui-scaling.md` | Tracks UI and menu scaling behavior, issues, and fixes. |
| `docs/release-process.md` | Explains how maintainers create releases, dev builds, and nightly builds. |
| `docs/github-workflow.md` | Explains issues, branches, pull requests, required reviews, and contribution flow. |

---

# Documentation rule

Use this layout:

```text
README = short project overview
docs/ = technical code documentation
Wiki = documentation index, summaries, and contributor navigation