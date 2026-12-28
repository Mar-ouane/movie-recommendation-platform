# Commit Message Guide

We use Conventional Commits with a Jira task key to keep Git history readable and traceable.

## Format

```text
<type>(<optional-scope>): <short description> (MRP-XX)
```

The scope is optional. Replace `MRP-XX` with the actual Jira task key.

## Commit types

| Type | When to use it |
| --- | --- |
| `feat` | Introduce a feature |
| `fix` | Fix a bug |
| `docs` | Change documentation only |
| `refactor` | Restructure code without changing behavior |
| `test` | Add or update tests |
| `perf` | Improve performance |
| `style` | Change code formatting without affecting behavior |
| `build` | Change dependencies or build configuration |
| `ci` | Change CI/CD workflows |
| `chore` | Perform maintenance or general setup |

## Project examples

```text
feat(data): implement MovieLens ingestion (MRP-XX)
fix: handle missing movie identifiers (MRP-XX)
chore: initialize project structure (MRP-9)
docs: add contribution guidelines (MRP-9)
build: configure Python development dependencies (MRP-10)
test(backend): add setup verification test (MRP-11)
ci: configure pull request checks (MRP-12)
```

## Good practices

- Use English and an imperative verb: add, fix, configure, remove, update.
- Keep the subject short and specific.
- Make small, focused commits; avoid mixing unrelated changes.
- Review staged changes with `git diff --cached` before committing.
- Add a commit body when the reason for a change needs more explanation.
- Avoid vague messages such as `update`, `changes` or `final`.

Example:

```bash
git commit -m "chore: initialize project structure (MRP-9)"
```

Use the same convention for pull request titles and final squash commit messages.
