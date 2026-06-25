# Repository Instructions

## Tooling
- Use `uv` for all Python execution. Do not call `python` directly; prefer `uv run python ...`.
- Use `uv` to run project tools, for example `uv run ruff format .`, `uv run ruff check .`, and `uv run pytest`.

## Formatting
- Use `ruff` for formatting.
- Before finishing changes, run `uv run ruff format .`.
- When appropriate, also run `uv run ruff check .` to catch lint issues.

## Testing
- Use `pytest` for tests.
- Run tests with `uv run pytest`.
