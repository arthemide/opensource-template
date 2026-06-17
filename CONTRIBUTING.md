# Contributing to {{PROJECT_NAME}}

Thanks for your interest in contributing! This document explains how to set up
the project and the workflow we follow.

## Setup

```bash
git clone https://github.com/{{OWNER}}/{{REPO}}.git
cd {{REPO}}
# install dependencies and any required tooling
```

> Document your project's specific build, run, and test commands here.

## Workflow

1. Branch from `main` using a descriptive name:
   - `feat/short-description` — new feature
   - `fix/short-description` — bug fix
   - `docs/short-description` — documentation
   - `refactor/short-description` — refactoring
2. Make your changes and add tests.
3. Run the linter and test suite locally before pushing.
4. Open a pull request against `main` — never push directly to `main`.

## Code conventions

- Keep changes focused and small; one logical change per pull request.
- Follow the existing style of the surrounding code.
- Add or update tests for any behavior change.
- Update documentation when you change user-facing behavior.

## Commits

Use [Conventional Commits](https://www.conventionalcommits.org/):
`feat:`, `fix:`, `docs:`, `test:`, `refactor:`, `chore:`, `ci:`.

## Pull requests

- Describe what the change does and why.
- Link any related issues (e.g. `Closes #123`).
- Make sure CI passes before requesting review.

## Reporting bugs and requesting features

Open an issue using one of the templates. Please search existing issues first to
avoid duplicates.
