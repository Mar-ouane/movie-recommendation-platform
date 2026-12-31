# Code Quality and Testing

We use Ruff and Pytest to maintain consistent, reliable Python code across the project. Both tools are configured in `pyproject.toml` and managed by uv.

## 1. Linting and Formatting

Check and fix code quality issues:

```bash
uv run --locked ruff check --fix .
```

Format Python code:

```bash
uv run --locked ruff format .
```

## 2. Testing

Run all automated tests:

```bash
uv run --locked python -m pytest
```

Testing conventions:

- Store tests in the `tests/` directory.
- Name test files `test_*.py`.
- Name test functions `test_*`.
- Write relevant tests when implementing new features or fixing bugs.

## 3. Before Opening a Pull Request

All quality checks must pass:

```bash
uv run --locked ruff check .
uv run --locked ruff format --check .
uv run --locked python -m pytest
```

These checks will also be automated through GitHub Actions.

## 4. Best Practices

- Keep code readable, modular and maintainable.
- Review automatic fixes before committing.
- Do not disable linting rules without justification.
- Update relevant tests when modifying existing functionality.
- Never commit generated cache files.