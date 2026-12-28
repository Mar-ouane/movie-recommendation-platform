# Contributing

These guidelines apply to the Movie Recommendation Platform. We use Jira to manage tasks and GitHub to collaborate on code.

## 1. Development workflow

We follow GitHub Flow: a stable `main` branch and short-lived branches for each task.

1. Select a Jira task, confirm its acceptance criteria and move it to **In Progress**.
2. Update your local `main` branch and create a branch for the task.
3. Implement the change, add relevant tests and update documentation.
4. Commit your changes using the [commit message guide](docs/commit-guide.md).
5. Push the branch and open a pull request (PR) targeting `main`.
6. Request a teammate's review. Resolve feedback and ensure all configured CI checks pass.
7. Squash and merge the approved PR, then delete the task branch.
8. Update the Jira task to **Done** when its acceptance criteria are satisfied.

Never push directly to `main` or force-push shared branches. If branch protection is unavailable, follow these rules manually.

## 2. Branch naming

Use `<type>/<JIRA-KEY>-<short-description>` with a lowercase, hyphen-separated description.

| Type | Example |
| --- | --- |
| Feature or setup | `feature/MRP-9-setup-repository` |
| Bug fix | `fix/MRP-XX-handle-missing-movie-ids` |
| Documentation | `docs/MRP-XX-update-data-guide` |

Replace `MRP-XX` with the actual Jira task key.

Example: starting MRP-9 from a clean working tree.

```bash
git switch main
git pull --ff-only origin main
git switch -c feature/MRP-9-setup-repository

# Make changes, then review and stage only the intended files.
git status
git add CONTRIBUTING.md
git diff --cached
git commit -m "docs: add contribution guidelines (MRP-9)"
git push -u origin HEAD
```

## 3. Pull requests

USE [pull request template ](docs/pull_request_template.md)

- Target `main`.
- Include the Jira key in the title, e.g. `docs: add contribution guidelines (MRP-9)`.
- Use the provided PR template. Keep each PR focused on its task.
- Request at least one teammate's approval before merging.
- Address review feedback and pass all configured checks.
- For squash merges, preserve the Jira key and commit convention in the final commit message.

## 4. Code quality and security

- Follow the project's Python and frontend coding standards.
- Run configured formatting, linting and relevant tests locally before opening a PR (Ruff and Pytest will be introduced in MRP-11).
- Never commit API keys, credentials, local `.env` files or private data.
- Do not commit large datasets or model binaries directly to Git; use the project's DVC and MLflow workflows when available.
- Document dependency, configuration and interface changes.

## 5. Definition of Done

A task is complete when its acceptance criteria are met, relevant tests and documentation are updated, all configured checks pass, the PR is reviewed and merged, and the Jira task is updated.
