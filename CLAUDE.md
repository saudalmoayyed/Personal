# CLAUDE.md

Guidance for AI assistants (Claude Code and others) working in this repository.

## Repository status

**This repository has no application code yet.** As of the last update to this
file (2026-07-05) the `Personal` repository is a generic/mixed personal repo
with baseline tooling in place but no source code or build steps. This document
is a scaffold: it records what is known today and marks the sections to fill in
as the codebase takes shape.

Baseline files already present:

- `README.md` — top-level overview.
- `.gitignore` — ignores OS, editor, secret, and common build/dependency
  artifacts across ecosystems.
- `.editorconfig` — shared editor settings (UTF-8, LF, 2-space default;
  4-space for Python/Go; tabs for Makefiles).
- `.gitattributes` — normalizes line endings to LF; marks common binary types.

> When real code lands, **replace the placeholder sections below with concrete
> facts** — actual commands, directory layout, and conventions — and delete
> this status note.

## Working conventions (in effect now)

These apply even while the repo is empty:

- **Branching**: Do development on a feature branch, not directly on the
  default branch. Branch names in use follow the pattern
  `claude/<short-description>-<id>` (e.g. `claude/claude-md-docs-pibqy8`).
- **Commits**: Write clear, descriptive commit messages in the imperative mood
  (e.g. "Add user auth", not "Added" / "Adds").
- **Pushing**: Push feature branches with `git push -u origin <branch-name>`.
  Do not push to the default branch without explicit permission.
- **Pull requests**: Only open a PR when explicitly requested. If a PR template
  exists under `.github/`, follow its structure.

## To document once code exists

Fill these in as the project grows so future assistants have real ground truth:

### Project overview
_What this project is, its purpose, and the primary language/framework._

### Directory structure
_Top-level layout and what lives where._

### Setup
_How to install dependencies and configure a local environment._

### Build / run
_Commands to build and run the project locally._

### Testing
_How to run the test suite, and where tests live. Run tests before committing._

### Linting / formatting
_Linters, formatters, and the commands to run them._

### Key conventions
_Naming, code style, architectural patterns, and anything non-obvious an
assistant should know before making changes._

## Notes for assistants

- Keep this file current: when you add tooling, a build step, or a convention,
  update the matching section here in the same change.
- Prefer verifying commands (build, test, lint) by running them over assuming
  they work.
- Don't invent structure or commands that aren't actually present — an empty
  or partial section is better than a misleading one.
