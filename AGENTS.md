# Repository Guidelines

## Project Structure & Module Organization

This repository is a course workspace for **Deep Learning for Finance**. Keep source code in `src/`, course notebooks in `notebooks/`, and generated model artifacts or outputs in `models/`. Store static reference material at the repo root or under `docs/` when needed. The PDF in the root is the course source document.

## Build, Test, and Development Commands

- `poetry install`: create or update the local `.venv` and install dependencies.
- `poetry run python ...`: run ad hoc scripts inside the project environment.
- `poetry run pytest`: run tests once they exist.
- `poetry check`: validate the Poetry configuration.

This project is configured with `virtualenvs.in-project = true`, so Poetry should create `.venv/` inside the repository.

## Coding Style & Naming Conventions

Use Python 3.11+ with 4-space indentation and ASCII source files unless a file already uses Unicode. Prefer clear, descriptive names: `snake_case` for functions and variables, `PascalCase` for classes, and lowercase filenames with underscores when adding modules. Keep code compact and notebook cells focused on one idea.

Pre-commit hooks are enabled for whitespace cleanup, end-of-file fixes, YAML validation, and large file checks. Run them before sharing changes if you touch tracked files.

## Testing Guidelines

There is no established test suite yet. When adding tests, use `pytest`, name files `test_*.py`, and place them near the code they cover or under a future `tests/` directory. Add tests for any reusable function or data transformation you introduce.

## Commit & Pull Request Guidelines

The repository has no commit history yet, so use short imperative commit messages, for example: `docs: update course README` or `chore: configure local venv`. Pull requests should summarize the change, note any notebook or PDF updates, and include screenshots only when the visual output changes.

## Agent Notes

Do not move the image assets or change the existing README structure unless the task explicitly asks for it. Prefer minimal, targeted edits that preserve the course material layout.
