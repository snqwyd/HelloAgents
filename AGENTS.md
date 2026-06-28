# Repository Guidelines

## Project Structure & Module Organization

HelloAgents is a Python 3.10+ package. Core source code lives in `hello_agents/`: `core/` contains LLM, agent, lifecycle, streaming, and session primitives; `agents/` contains concrete agent implementations; `tools/` contains registries, built-ins, response types, filters, and circuit breaker logic; `context/` and `observability/` hold context engineering and trace support. Tests are in `tests/test_*.py`. Runnable examples are in `examples/`, documentation is in `docs/`, and bundled external skill definitions are in `skills/`.

## Build, Test, and Development Commands

Create an environment and install locally:

```bash
python -m venv .venv
source .venv/bin/activate
pip install -e .
```

Run the test suite with the repository pytest defaults:

```bash
pytest
```

Run focused tests during development, for example:

```bash
pytest tests/test_file_tools.py
pytest -k session_persistence
```

Format and sort imports before submitting:

```bash
black hello_agents tests examples
isort hello_agents tests examples
```

Run static typing checks where practical:

```bash
mypy hello_agents
```

## Coding Style & Naming Conventions

Use Black formatting with 88-character lines and isort's `black` profile. Prefer explicit type hints for public and internal APIs; `pyproject.toml` enables strict mypy expectations such as `disallow_untyped_defs`. Use `snake_case` for modules, functions, variables, and tool names; use `PascalCase` for classes such as agents, tools, and response models. Keep comments short and useful, especially around concurrency, tool execution, or context truncation logic.

## Testing Guidelines

Tests use pytest. Name test files `test_*.py`, classes `Test*`, and functions `test_*`. Add or update tests when changing behavior in `hello_agents/`, especially shared contracts like `ToolResponse`, `SessionStore`, LLM adapters, file tools, and agent lifecycles. Prefer focused unit tests in `tests/` and small example updates in `examples/` only when they clarify user-facing behavior.

## Commit & Pull Request Guidelines

Recent history uses short, imperative messages with optional scopes, such as `docs: update AtomGit mirror URL`, and concise fix messages like `fix issue86 & issue79`. Follow that style: `docs: ...`, `fix: ...`, `feat: ...`, or a clear imperative summary.

Pull requests should include a brief description, linked issues when applicable, test results (`pytest`, focused tests, or why tests were not run), and screenshots only for UI-facing examples. Keep changes scoped; avoid unrelated formatting or generated-file churn.

## Security & Configuration Tips

Do not commit `.env` files or API keys. Local LLM configuration is read from environment variables such as `LLM_MODEL_ID`, `LLM_API_KEY`, and `LLM_BASE_URL`. Use placeholders in docs and examples, and keep provider-specific behavior covered by tests when possible.
