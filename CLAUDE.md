# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Current State

This repository (`gashidjellon22-create/asd`) is currently **empty** — it contains no source code, build configuration, or documentation yet. This file was created as an initial placeholder and must be updated as soon as the project takes shape.

## Guidance for AI Assistants

Because there is no established codebase yet:

- **Do not assume a language, framework, or build system.** Ask the user or infer from the first files added before choosing tooling.
- **Re-run repository analysis and update this file** once source code, a package manifest (e.g. `package.json`, `pyproject.toml`, `go.mod`, `Cargo.toml`), or CI configuration is added.
- **Follow the conventions of whatever code is introduced first** — match its formatting, naming, and structure rather than imposing external preferences.

## Sections to Fill In as the Project Grows

When the repository gains content, replace this placeholder with:

1. **Project overview** — what the project does and its high-level architecture.
2. **Common commands** — how to install dependencies, build, run, lint, and test (including how to run a single test).
3. **Codebase structure** — key directories and what lives in each.
4. **Conventions** — code style, commit message format, branching strategy, and review process.

## Git Workflow

- The default branch has not been established yet; the first push will define it.
- Development in Claude Code sessions happens on dedicated `claude/*` branches, which are pushed with `git push -u origin <branch-name>`.
