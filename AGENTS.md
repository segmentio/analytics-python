# analytics-python

Python client library for Segment (`segment-analytics-python` on PyPI). The package lives in
`segment/analytics/` and is in maintenance mode: critical fixes only.

## Commands

Run from the repo root with `uv` (see `devbox.json` and `.github/workflows/ci.yml`):

- Install: `uv sync --frozen --all-extras`
- Test: `uv run pytest` (tests are in `segment/analytics/test/`)
- Lint: `uv run ruff check .`
- Format check: `uv run ruff format --check .`
- Build: `uv build`

CI runs lint, format check, tests on Python 3.9 to 3.13, and a build. The `Makefile` targets
are legacy; prefer the commands above.

## Releasing

See `RELEASING.md`. The version lives only in `segment/analytics/version.py`.
