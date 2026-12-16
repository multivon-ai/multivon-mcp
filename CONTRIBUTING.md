# Contributing to multivon-mcp

Thanks for considering it. This is the shortest path from clone to merged PR.

## Dev setup

```bash
git clone https://github.com/multivon-ai/multivon-mcp
cd multivon-mcp
python3 -m venv .venv && source .venv/bin/activate
pip install -e . pytest
```

Python 3.10 is the floor. Avoid syntax added after 3.10 unless it is gated.
The package depends on `mcp[cli]`, `multivon-eval` and `pdfhell`; the allowed
version ranges are in `pyproject.toml`.

## Running tests

```bash
python3 -m pytest tests -q -p no:cacheprovider
```

- Invoke via `python3 -m pytest`, not bare `pytest`, so the interpreter you
  installed into is the one collecting tests.
- Tests must not call paid model APIs. If a tool needs a provider key,
  test the path that runs without one, or stub the call.

## Layout

- `multivon_mcp/server.py`: server entry point (`multivon-mcp` command).
- `multivon_mcp/tools/`: one module per group of tools (eval, RAG, safety,
  trace, pdfhell, audit, and so on).
- `tests/`: `test_server.py` and `test_evidence_transport.py`.

## PR expectations

- A test for every behaviour change. A bug fix comes with the test that
  would have caught it.
- Update `README.md` if the tool list or supported versions change, and add
  an entry under `[Unreleased]` in `CHANGELOG.md`.
- If you widen the `multivon-eval` or `pdfhell` range in `pyproject.toml`,
  run the suite against each end of the range and say so in the PR.
- Keep files under 500 lines. Comments explain non-obvious why, not what.
- Small, focused PRs review faster than large ones.

## Honesty rules

This project's brand is measurement you can trust, so the repo holds itself
to the same standard:

- No claim in code, docs or tool descriptions without a test or data behind it.
- Every reported measurement carries its n and a confidence interval.
- Prefer an honest `UNKNOWN` over a confident wrong answer.
- If a measurement catches a mistake of ours, we publish the correction,
  not just the fix.

## Questions

Open an issue, or email <hello@multivon.ai>.
