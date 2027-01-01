# Changelog

All notable changes to `multivon-mcp` are documented here.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.4.2] — 2027-01-02

### Changed

- Allow `multivon-eval` 0.21 (`>=0.18.0,<0.22`) and `pdfhell` 0.7
  (`>=0.6.2,<0.8`). With the old caps, `multivon-mcp` held both packages
  back, so its users would not get the multivon-eval 0.21.0 corrections or
  pdfhell's token usage block. The suite passes against multivon-eval
  0.21.0 with pdfhell 0.7.0, both installed from PyPI.

### Fixed

- The `eval_faithfulness` tool description no longer calls the default judge
  `anthropic:claude-haiku-4-5` "calibrated". It now says what backs it:
  multivon-eval ships pass-threshold rows for that judge on faithfulness,
  hallucination and relevance. The `generate_tools` and `eval_tools` module
  docstrings drop the same word.

## [0.4.1] — 2026-12-13

### Fixed

- Allow `multivon-eval` 0.19 and 0.20 (`>=0.18.0,<0.21`). The `<0.19` cap made
  `multivon-mcp` impossible to install in the same environment as the current
  `multivon-eval` release. The suite passes against 0.18.0, 0.19.0 and 0.20.0.
- The `eval_compare_runs` test fixture used case status `failed`, which the report
  schema packaged since `multivon-eval` 0.19 rejects; it now uses `failed_quality`.

## [0.4.0] — 2026-09-17

### Evidence decisions

- Add `eval_acceptance_report`, reusing the engine's versioned policy and saved
  trials. It returns accept/reject/indeterminate with coverage and policy digest
  without model calls. Invalid files/configuration are MCP tool errors.
- Comparison responses retain identity verification/issues and distinguish an
  exploratory relative comparison from an absolute acceptance decision.
- Evaluator responses preserve metadata and expose status/measured. Skipped or
  errored results return null score/passed instead of a misleading binary verdict.
- Single-tool arguments compare exactly, including extra keys, missing nulls and
  JSON types. When expected arguments are omitted, the scope is tool-name-only.
- Missing trace observations remain missing; callers must provide an explicit
  empty list to assert that no tools were called.

### Fixed

- Constrain the MCP Python SDK to the tested 1.x line (`>=1.29,<2`). A fresh
  install had begun resolving MCP 2.0, where the server's FastMCP import path
  no longer exists, so the console script failed before registering tools.
- Raise the runtime floors to `multivon-eval >= 0.18.0,<0.19` and `pdfhell >= 0.6.2,<0.7`
  so a bare install actually contains the evaluator, suite, and schema surface
  documented by `eval_discover` and the README.
- `eval_discover` now reports the SDK's seven evaluator categories separately
  instead of combining compliance and multimodal and leaving consistency as
  `other`; its return-contract documentation now lists all six top-level keys.
- `eval_audit_pack` now preserves API-error and rendering provenance
  (`api_error_rate`, modality, raster DPI, and pdfium build) when rebuilding a
  current pdfhell report instead of silently resetting those fields.

### Changed

- `eval_tool_call_accuracy` keeps its original single-call mode and adds a
  trace mode that directly accepts `expected_tool_calls` plus the canonical
  `agent_trace` returned by `eval_ingest_trace`. This makes the documented
  ingest → score MCP workflow executable without dropping into Python.

## [0.3.2] — 2026-06-13

### Fixed

- PyPI wheel now actually contains the 0.3.1-era fixes — they were committed
  under the same version number and never published, so pip users still got
  the old build (found by the release-readiness campaign): serverInfo reports
  the package version instead of the MCP SDK's, `--version` prints correctly,
  `mcp dev` works via the module-level `mcp` instance, tool names in
  instructions/docstrings match the registered underscore names.
- README: the `mcp dev multivon_mcp/server.py` instruction works from a clone
  only; pip users get the one-liner that resolves the installed file path.

## [0.3.1] - 2026-06-03

### Fixed
- MCP `serverInfo` now reports the package version (0.3.1) instead of the MCP SDK version.
- Docs aligned with the current pdfhell suite (17 trap families) and corrected the list of vision-capable models.

### Changed
- Bumped the `multivon-eval` dependency floor to 0.9.4; documented recommended floors (`multivon-eval >= 0.9.8`, `pdfhell >= 0.5.4`) for full feature parity.
- README: added ecosystem badges/cross-links, Claude Code skills comparison table, and agent-trace (`expected_tool_calls`) semantics.

## [0.3.0] - 2026-05-17

### Added
- 3 new agent-workflow tools: `eval_compare_runs` (diff two eval reports with McNemar p-value), `eval_generate_cases` (bootstrap eval cases from source text), and `eval_ingest_trace` (normalize LangGraph / OpenAI Agents / manual traces into EvalCase payloads).
- Brings the exposed surface to 22 tools, completing the generate → run → score → compare loop.

## [0.2.1] - 2026-05-17

### Fixed
- `__version__` now matches the version declared in `pyproject.toml` (0.2.1).

## [0.2.0] - 2026-05-17

### Added
- 10 new MCP tools across compliance (`eval_pii_detection`, `eval_schema_compliance`), safety (`eval_toxicity`, `eval_bias`), RAG retrieval (`eval_context_precision`, `eval_context_recall`), multimodal (`eval_vqa_faithfulness`, `eval_document_grounding`), and flexible scoring (`eval_g_eval`, `eval_custom_rubric`).

## [0.1.0] - 2026-05-17

### Added
- Initial release: FastMCP stdio server exposing agent-callable evaluation tools from `multivon-eval` and `pdfhell`.
- Core tools: `eval_discover`, `eval_faithfulness`, `eval_hallucination`, `eval_relevance`, `eval_answer_accuracy`, `eval_tool_call_accuracy`, `pdfhell_run`, `pdfhell_make`, `eval_audit_pack`.

[Unreleased]: https://github.com/multivon-ai/multivon-mcp/compare/v0.4.2...HEAD
[0.4.2]: https://github.com/multivon-ai/multivon-mcp/compare/v0.4.1...v0.4.2
[0.4.1]: https://github.com/multivon-ai/multivon-mcp/compare/v0.4.0...v0.4.1
[0.4.0]: https://github.com/multivon-ai/multivon-mcp/compare/v0.3.2...v0.4.0
[0.3.2]: https://github.com/multivon-ai/multivon-mcp/compare/v0.3.1...v0.3.2
[0.3.1]: https://github.com/multivon-ai/multivon-mcp/compare/v0.3.0...v0.3.1
[0.3.0]: https://github.com/multivon-ai/multivon-mcp/compare/v0.2.1...v0.3.0
[0.2.1]: https://github.com/multivon-ai/multivon-mcp/compare/v0.2.0...v0.2.1
[0.2.0]: https://github.com/multivon-ai/multivon-mcp/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/multivon-ai/multivon-mcp/releases/tag/v0.1.0
