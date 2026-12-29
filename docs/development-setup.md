# Development Setup

This guide explains how to reproduce the Movie Recommendation Platform's development environment locally or with Docker.

## 1. Prerequisites

- [Git](https://git-scm.com/downloads)
- [uv](https://docs.astral.sh/uv/getting-started/installation/) — Python and dependency manager
- Python 3.12 — managed by uv
- [Docker](https://docs.docker.com/get-docker/) with Docker Compose V2
- Access to the project's GitHub repository

VS Code with the Python and Pylance extensions is recommended.

### Install uv

On Windows (PowerShell):

```powershell
winget install --id astral-sh.uv -e
```

On macOS (Homebrew):

```bash
brew install uv
```

On Linux (ubuntu):

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

For Linux or other installation methods, follow the linked uv installation guide.

Install Docker Desktop on Windows or macOS, or Docker Engine with the Compose plugin on Linux. Start Docker before running container commands.

Verify the tools:

```bash
git --version
uv --version
docker --version
docker compose version
```

## 2. Clone the repository

Replace `YOUR-OWNER` with the GitHub organization or repository owner's username.

```bash
git clone https://github.com/YOUR-OWNER/movie-recommendation-platform.git
cd movie-recommendation-platform
```

Run the remaining commands from the repository root.

## 3. Set up the local Python environment

```bash
uv python install 3.12
uv sync --locked
uv run --locked python --version
```

The output should report Python 3.12.x. uv creates a local virtual environment in `.venv/` and installs the dependencies specified in `uv.lock`.

Use `uv run` to execute Python without manually activating the virtual environment.

If using VS Code, open the command palette, select **Python: Select Interpreter**, and choose the interpreter in `.venv/`.

## 4. Configure local environment variables

Copy the environment template if you do not already have a local `.env` file.

Git Bash, Linux or macOS:

```bash
cp .env.example .env
```

Windows PowerShell:

```powershell
Copy-Item .env.example .env
```

The initial configuration is:

```dotenv
APP_ENV=development
```

serve as template but real values are used in .env sevret folder

Keep `.env` private and never commit credentials or API keys. Commit only the safe `.env.example` template.

## 5. Set up the Docker development environment

Validate the Compose configuration and build the image:

```bash
docker compose config
docker compose build
```

Verify Python and the environment configuration:

```bash
docker compose run --rm dev python --version
docker compose run --rm dev python -c "import os; print(os.getenv('APP_ENV'))"
```

Expected results:

- Python 3.12.x
- `development` (with the default environment configuration)

To open an interactive shell:

```bash
docker compose run --rm dev bash
```

Type `exit` to leave the container.

The repository is mounted read-only at `/workspace`, so edit code on your host machine. Container dependencies are installed separately in `/opt/venv`. The `dev` service runs temporary commands rather than a permanent application server.

## 6. Keep dependencies up to date

After pulling changes from GitHub:

```bash
uv sync --locked
```

When intentionally adding a dependency, use:

```bash
uv add <package-name>
```

For development-only dependencies:

```bash
uv add --dev <package-name>
```

Replace the placeholder with the actual package name before running either command.

Commit both `pyproject.toml` and `uv.lock` when dependencies change. Rebuild the development image after changing dependencies or the Dockerfile:

```bash
docker compose build
```

## 7. Important project files

| File | Purpose |
| --- | --- |
| `.python-version` | Specifies the Python version |
| `pyproject.toml` | Declares project dependencies and settings |
| `uv.lock` | Locks resolved dependency versions |
| `.env.example` | Safe environment configuration template |
| `.env` | Local configuration (ignored by Git) |
| `Dockerfile.dev` | Builds the shared development image |
| `compose.yaml` | Defines the development container |
| `.dockerignore` | Excludes unnecessary files from the Docker build context |

Never commit `.venv/`, `.env`, private data, or large generated artifacts.

## 8. Troubleshooting

| Problem | Solution |
| --- | --- |
| uv is not recognized | Reopen the terminal and verify that uv is installed and on PATH. |
| Docker cannot connect to the daemon | Start Docker Desktop or Docker Engine and run `docker info`. |
| Lockfile is inconsistent | Pull the latest project changes; verify that `pyproject.toml` and `uv.lock` belong to the same revision. Do not regenerate the lockfile unless intentionally changing dependencies. |
| Container dependencies are outdated | Run `docker compose build` again. |
| Wrong Python interpreter in VS Code | Select the project's `.venv` interpreter. |

For contribution rules, see the [contribution guidelines](../CONTRIBUTING.md) and [commit message guide](commit-guide.md).

The development environment will expand as the data engineering, machine learning, knowledge graph and application components are implemented.
