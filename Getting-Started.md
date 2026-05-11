# Getting Started

Welcome to Open-Towns development.

This page is the starting point for new contributors who want to build, run, document, test, or contribute to Open-Towns.

The goal of this page is to help contributors understand where to begin and which documentation to read next.

---

## Contributor Path

New contributors should follow this path:

1. [Development Environment Setup](Development-Environment-Setup)
2. [Build Open-Towns](#build-open-towns)
3. [How to Contribute](How-to-Contribute)
4. [Issue Workflow](Issue-Workflow)
5. [Pull Request Workflow](Pull-Request-Workflow)

---

## What You Need First

Before working on Open-Towns, contributors should have:

- Git installed
- Java / JDK installed
- A working IDE or code editor
- Basic familiarity with GitHub issues and pull requests
- A local copy of the repository

Development environment details should live here:

- [Development Environment Setup](Development-Environment-Setup)

---

## Clone the Repository

```bash
git clone https://github.com/Open-Towns/Open-Towns.git
cd Open-Towns
```

---

## Build Open-Towns

The full build instructions are maintained in the repository:

- [`docs/BUILDING.md`](https://github.com/Open-Towns/Open-Towns/blob/main/docs/BUILDING.md)

Use that file as the source of truth for:

- required tools
- build commands
- run commands
- platform-specific notes
- troubleshooting build issues

---

## First-Time Contributor Checklist

Before making a code change:

- [ ] Read this Getting Started page.
- [ ] Set up your development environment.
- [ ] Clone the repository.
- [ ] Build the project locally.
- [ ] Run the project locally.
- [ ] Read the contribution workflow.
- [ ] Find or create a related issue.
- [ ] Create a focused branch.
- [ ] Make the change.
- [ ] Test the change.
- [ ] Open a pull request.

---

## Contribution Workflow

Open-Towns uses an issue-first workflow.

In most cases, every change should have a related GitHub issue before a pull request is opened.

Read:

- [How to Contribute](How-to-Contribute)
- [Issue Workflow](Issue-Workflow)
- [Pull Request Workflow](Pull-Request-Workflow)

---

## Recommended Branch Names

Use clear branch names that describe the purpose of the change.

```text
fix/menu-scaling
feature/mod-load-order
docs/prices-manager
refactor/caravan-pricing
test/prices-manager
```

Good branch names usually start with:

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

## Good First Issues

Good first issues should be small, focused, and safe for new contributors.

Examples:

- Fix a typo in documentation
- Add missing build notes
- Improve comments in a small system
- Add a test for existing behavior
- Document a known system
- Fix a small UI scaling issue
- Clean up a small isolated bug

Avoid starting with large refactors, save/load changes, mod loading changes, or broad architecture changes unless discussed first.

---

## Documentation Expectations

Open-Towns values clear documentation.

When adding or changing a system, try to document:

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

The existing `PricesManager` documentation is a good example of the preferred documentation style.

Related documentation:

- [`docs/PricesManager.md`](https://github.com/Open-Towns/Open-Towns/blob/main/docs/PricesManager.md)
- [Repository Docs Index](Repository-Docs-Index)

---

## Pull Request Expectations

Pull requests should clearly explain:

- what changed
- why it changed
- where the changed code lives
- how the change works
- how it was tested
- whether documentation was updated
- whether saves, mods, data files, or configuration are affected

Pull requests should stay focused on one purpose.

Do not mix unrelated cleanup, formatting, refactors, and feature work into the same pull request unless discussed first.

Read:

- [Pull Request Workflow](Pull-Request-Workflow)

---

## Where Documentation Lives

Open-Towns documentation is split between the repository and the Wiki.

```text
README = short project overview
docs/ = technical source-of-truth documentation
Wiki = navigation, summaries, and contributor-friendly explanations
```

The repository `docs/` folder should be used for technical documentation that belongs close to the code.

The Wiki should help contributors find and understand that documentation.

---

## Important Repository Docs

| Document | Purpose |
|---|---|
| [`docs/README.md`](https://github.com/Open-Towns/Open-Towns/blob/main/docs/README.md) | Main documentation index. |
| [`docs/BUILDING.md`](https://github.com/Open-Towns/Open-Towns/blob/main/docs/BUILDING.md) | Build and run instructions. |
| [`docs/MODDING.md`](https://github.com/Open-Towns/Open-Towns/blob/main/docs/MODDING.md) | Modding notes and future mod support. |
| [`docs/PricesManager.md`](https://github.com/Open-Towns/Open-Towns/blob/main/docs/PricesManager.md) | PricesManager system documentation. |
| [`docs/TOWNS_PLUS_PLUS.md`](https://github.com/Open-Towns/Open-Towns/blob/main/docs/TOWNS_PLUS_PLUS.md) | Towns++ related notes. |
| [`docs/CHANGELOG.md`](https://github.com/Open-Towns/Open-Towns/blob/main/docs/CHANGELOG.md) | Project change history. |

---

## Asking for Help

When asking for help, include:

- what you are trying to do
- what command you ran
- what happened
- what you expected to happen
- your operating system
- any relevant logs, screenshots, or error messages

Good help request format:

```text
I am trying to:

I ran:

I expected:

What happened instead:

Operating system:

Relevant logs or screenshots:
```

---

## Summary

Start here:

1. [Development Environment Setup](Development-Environment-Setup)
2. [`docs/BUILDING.md`](https://github.com/Open-Towns/Open-Towns/blob/main/docs/BUILDING.md)
3. [How to Contribute](How-to-Contribute)
4. [Issue Workflow](Issue-Workflow)
5. [Pull Request Workflow](Pull-Request-Workflow)

Build the project locally before making changes.

Use issues to track work.

Use pull requests to explain and review changes.

Use documentation to help the next contributor understand the project.