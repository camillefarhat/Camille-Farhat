# AGENTS.md

This file tells automated coding agents (and humans) how to work in this repository.

## Repository status

- This repo is currently minimal (only `read.me`, which is empty).
- There is no documented build system, dependencies, or test runner yet.

If you add tooling (e.g., Node/Python/Go), also add a short **"Local development"** section below with exact commands.

## Goals for changes

- Keep changes small and easy to review.
- Prefer straightforward solutions over clever ones.
- Add/adjust documentation when behavior changes.

## Conventions

- **Files**: use clear names; prefer `README.md` (not `read.me`) if you introduce a real readme.
- **Line endings**: LF.
- **Formatting**: keep Markdown tidy; wrap long lines reasonably.

## Development workflow (required)

- Work only on the active feature branch (do not switch branches unless asked).
- Make incremental commits with descriptive messages.
- Push your branch when you finish an iteration:
  - `git add -A`
  - `git commit -m "..."` (describe what/why)
  - `git push -u origin <branch>`

## Before you start coding

- Inspect the repository structure and existing docs.
- Search for existing conventions (lint configs, CI configs, scripts) before adding new ones.

## Testing / validation

There is no test command configured yet. If you introduce one, update this section with:

- **Install**: `<command>`
- **Lint**: `<command>`
- **Test**: `<command>`

## Safety / guardrails for agents

- Do not add secrets or credentials to the repo.
- Avoid long-lived background processes (watchers/servers) unless explicitly requested.
- If you create new dependencies, prefer the package manager and document the rationale.

