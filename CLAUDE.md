# CLAUDE.md

This file provides guidance for AI assistants (Claude, Copilot, etc.) working in this repository.

---

## Repository Overview

This repository is currently being initialized. As the codebase grows, this document should be updated to reflect the actual structure, conventions, and workflows.

---

## Repository Structure

```
/
├── CLAUDE.md          # This file — AI assistant guidance
└── ...                # Project files to be added
```

Update this section with the actual directory layout once the project is scaffolded.

---

## Development Workflow

### Branching Strategy

- **main** — stable, production-ready code. Never push directly.
- **feature/** — new features (`feature/short-description`)
- **fix/** — bug fixes (`fix/short-description`)
- **claude/** — AI-assisted development branches

### Typical Workflow

1. Create a branch from `main`.
2. Make changes, commit with clear messages.
3. Push the branch and open a Pull Request.
4. Address review feedback.
5. Merge via PR — do **not** force-push to `main`.

### Commit Messages

Follow [Conventional Commits](https://www.conventionalcommits.org/):

```
<type>(<scope>): <short summary>

[optional body]
```

Common types: `feat`, `fix`, `docs`, `refactor`, `test`, `chore`, `ci`.

Examples:
```
feat(auth): add JWT token refresh logic
fix(api): handle null response from payment gateway
docs: update README with setup instructions
```

---

## Key Conventions

### General

- Prefer editing existing files over creating new ones.
- Delete dead code rather than commenting it out.
- Keep functions small and focused on a single responsibility.
- Avoid over-engineering — solve the current problem, not hypothetical future ones.

### Code Style

> **TODO:** Specify language(s), formatter, and linter once the tech stack is decided.

Till then, follow these universal rules:
- Consistent indentation (spaces vs. tabs per language convention).
- Descriptive variable and function names.
- No trailing whitespace; files end with a newline.

### Security

- Never commit secrets, API keys, tokens, or credentials.
- Use environment variables for all sensitive configuration.
- Add `.env` to `.gitignore` immediately when starting a project.
- Validate all external input at system boundaries.

---

## Testing

> **TODO:** Document the test framework, how to run tests, and coverage requirements once chosen.

General expectations:
- All new functionality should have accompanying tests.
- Tests should be deterministic and not depend on external services unless mocked.
- CI must pass before merging a PR.

---

## Environment Setup

> **TODO:** Fill in once the tech stack and tooling are established.

Typical steps will include:
1. Clone the repository.
2. Install dependencies.
3. Copy `.env.example` to `.env` and fill in required values.
4. Run the development server / tests.

---

## AI Assistant Instructions

When working in this repository:

1. **Read before editing.** Always read relevant files before making changes.
2. **Minimal changes.** Only change what is necessary for the task — avoid refactoring unrelated code.
3. **No guessing.** If requirements are unclear, ask rather than assume.
4. **Commit messages matter.** Use Conventional Commits format (see above).
5. **Branch discipline.** Develop on the designated feature branch; never push to `main` directly.
6. **No secrets.** Never include credentials, tokens, or private keys in any file.
7. **Update this file.** When significant structural or workflow changes are made, update CLAUDE.md to reflect the new state.

---

## Updating This File

This document should be kept current. Update it when:
- The tech stack or tooling changes.
- New conventions are established.
- The directory structure changes significantly.
- CI/CD pipelines are added or modified.
- New team members or AI workflows are introduced.

---

*Last updated: 2026-03-24*
