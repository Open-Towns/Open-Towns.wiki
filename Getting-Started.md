# Getting Started

Welcome to Open-Towns development.

This page is the starting point for new contributors who want to build, run, document, test, or contribute to Open-Towns.

The goal is to keep this page simple, useful, and accurate while the project documentation grows.

---

## Start Here

New contributors should begin with these steps:

```text
1. Read the project README
2. Clone the repository
3. Build the project locally
4. Run the project locally
5. Find or create an issue
6. Create a focused branch
7. Open a pull request
```

---

## Project README

The main project overview lives in the repository root:

- [`README.md`](https://github.com/Open-Towns/Open-Towns/README.md)

The README should stay focused on:

- what Open-Towns is
- how to get started quickly
- where documentation lives
- how to find community and contribution links

---

## Clone the Repository

```bash
git clone https://github.com/Open-Towns/Open-Towns.git
cd Open-Towns
```

---

## Build Open-Towns

The build instructions are maintained in the repository:

- [`docs/getting-started/BUILDING.md`](https://github.com/Open-Towns/Open-Towns/docs/getting-started/BUILDING.md)

Use that file as the source of truth for:

- required tools
- build commands
- run commands
- platform-specific notes
- build troubleshooting

Before making changes, contributors should confirm that the project builds and runs locally.

---

## Basic Contributor Workflow

Open-Towns should use an issue-first workflow when possible.

A normal contribution should look like this:

```text
Issue
  ↓
Branch
  ↓
Change
  ↓
Test
  ↓
Pull Request
  ↓
Review
  ↓
Merge
```

---

## Issues

Before starting work, check whether an issue already exists.

Use issues for:

- bugs
- feature requests
- documentation work
- refactors
- testing tasks
- modding support
- UI or scaling problems

If no issue exists, create one before opening a pull request when possible.

A good issue should explain:

- what the problem or request is
- why it matters
- where it happens
- any screenshots, logs, or examples
- what a good fix might look like, if known

---

## Branch Names

Use clear branch names that describe the purpose of the change.

Examples:

```text
fix/menu-scaling
feature/mod-load-order
docs/prices-manager
refactor/caravan-pricing
test/prices-manager
build/github-actions
```

Good prefixes include:

```text
fix/
feature/
docs/
refactor/
test/
build/
ci/
```

---

## Pull Requests

Pull requests should be focused and easy to review.

A good pull request explains:

- what changed
- why it changed
- where the changed code lives
- how the change works
- how it was tested
- whether documentation was updated
- whether saves, mods, data files, or configuration are affected

Avoid mixing unrelated work in the same pull request.

For example, do not combine:

```text
feature work
+ formatting cleanup
+ unrelated refactor
+ documentation rewrite
```

unless the changes are intentionally connected.

---

## Testing

Before opening a pull request, test what you changed.

Useful checks include:

```bash
./gradlew test
```

On Windows PowerShell:

```powershell
.\gradlew test
```

Also test manually when appropriate:

- launch the game
- verify the changed menu or screen
- test the affected gameplay behavior
- check related data files
- confirm no obvious errors appear in logs

If a change was not tested, say that clearly in the pull request.

---

## Documentation

Documentation can live in two places:

```text
README.md = short project overview
docs/ = technical source-of-truth documentation
Wiki = navigation, summaries, and contributor guidance
```

Technical documentation should usually live in the repository `docs/` folder so it is versioned with the code.

The Wiki should help contributors find and understand that documentation.

---

## Current Repository Docs

| Document | Purpose |
|---|---|
| [`README.md`](https://github.com/Open-Towns/Open-Towns/README.md) | Main project overview. |
| [`docs/getting-started/BUILDING.md`](https://github.com/Open-Towns/Open-Towns/docs/getting-started/BUILDING.md) | Build and run instructions. |
| [`docs/modding/MODDING.md`](https://github.com/Open-Towns/Open-Towns/docs/modding/MODDING.md) | Modding notes and future mod support. |
| [`docs/modding/TOWNS_PLUS_PLUS.md`](https://github.com/Open-Towns/Open-Towns/docs/modding/TOWNS_PLUS_PLUS.md) | Towns++ related notes. |
| [`docs/CHANGELOG.md`](https://github.com/Open-Towns/Open-Towns/docs/CHANGELOG.md) | Project change history. |
| [`docs/systems/PricesManager.md`](https://github.com/Open-Towns/Open-Towns/docs/systems/PricesManager.md) | PricesManager system documentation. |

---

## Documentation Standard

When documenting a system, try to follow this structure:

```text
Purpose
Location
What it does
How it works
Examples
Testing
Important behavior
Summary
```

The `PricesManager` documentation is a good example of the preferred style.

---

## Good First Contributions

Good first contributions should be small and focused.

Examples:

- fix documentation typos
- improve build notes
- add missing examples
- document a small system
- add a test for known behavior
- fix a small UI issue
- clean up a clearly isolated bug

Avoid starting with large refactors, save/load changes, broad architecture changes, or mod loading changes unless the work has already been discussed.

Fell free to open new discussion's were all her to learn and contribute, your input is valued!!

---

## Asking for Help

When asking for help, include:

```text
What I am trying to do:

What command I ran:

What I expected:

What happened instead:

Operating system:

Relevant logs or screenshots:
```

This makes it easier for maintainers and contributors to help quickly.

---

## Summary

Start with the root `README.md`.

Then build and run the project using `docs/BUILDING.md`.

After that, pick a focused issue, make a clear branch, test your change, and open a pull request with enough detail for reviewers to understand the impact.