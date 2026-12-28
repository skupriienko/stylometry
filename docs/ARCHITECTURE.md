# stylometry — Architecture

## 1. Architectural Overview

`stylometry` (`v0.1.2`) is a zero-runtime-dependency authorial stylometric fingerprinter, corporate-jargon purifier, and 3-order consequence foresight tree builder implemented purely on Python 3.11+ standard library modules (`dependencies = []`). It exposes a typed Python SDK (`src/stylometry/`), a 3-subcommand CLI (`stylometry`), and a stdio JSON-RPC 2.0 MCP server (`stylometry-mcp`, `protocolVersion: 2026-07-28`).

## 2. Processing Pipeline Diagram

```text
+-----------------------------------------------------------------------------+
|                        stylometry (Python 3.11+ stdlib)                     |
|                                                                             |
|  Raw Prose Text  |  Draft Memo with Jargon  |  Proposed Action (max_order)  |
|                                     |                                       |
|                                     v                                       |
|  [models.py]  Typed Dataclasses                                             |
|               (StylometryReport, ForesightTreeReport, ConsequenceNode,      |
|                PurifyReport, JargonReplacement)                             |
|                                     |                                       |
|         +---------------------------+---------------------------+           |
|         v                           v                           v           |
|  [engine.py]                 [engine.py]                 [engine.py]        |
|  verify_author_stylometry()  purify_corporate_jargon()   build_foresight_   |
|  - word_count                - jargon_hits               tree(max_order=3)  |
|  - sentence cadence          - JargonReplacement list    - ConsequenceNode  |
|  - lexical metrics           - deterministic rewrite     - total_nodes      |
|         |                           |                           |           |
|         +---------------------------+---------------------------+           |
|                                     v                                       |
|  [cli.py]  stylometry | foresight | purify               [mcp_server.py]    |
|                                                           2026-07-28 stdio  |
+-----------------------------------------------------------------------------+
```

## 3. Source Module Map (`src/stylometry/`)

| Module | Primary Responsibility | Key Contracts / Guarantees |
| :--- | :--- | :--- |
| `__init__.py` | Public SDK exports | Typed (`py.typed`), clean public API |
| `models.py` | `StylometryReport`, `ForesightTreeReport`, `ConsequenceNode`, `PurifyReport`, `JargonReplacement` | JSON-serializable typed dataclasses |
| `engine.py` | `verify_author_stylometry`, `build_foresight_tree`, `purify_corporate_jargon` | Pure deterministic functions; zero side effects |
| `cli.py` | CLI entrypoint (`stylometry`) | `stylometry`, `foresight`, `purify` |
| `mcp_server.py` | Stdio JSON-RPC 2.0 MCP server (`stylometry-mcp`) | Protocol `2026-07-28`; bounded stdio framing |

## 4. Core Capabilities

1. **Authorial Stylometric Fingerprinter (`verify_author_stylometry`)**: Profiles `word_count`, sentence rhythm, and lexical markers to catch AI-slop drift before publishing.
2. **Corporate-Jargon Purifier (`purify_corporate_jargon`)**: Detects buzzwords (e.g., `leverage synergy`, `circle back`) and emits deterministic `JargonReplacement` suggestions plus `jargon_hits`.
3. **3-Order Consequence Foresight Tree (`build_foresight_tree`)**: Expands a proposed action (e.g., `"Remove rate limits on public API"`) into 1st-, 2nd-, and 3rd-order `ConsequenceNode` branches up to `max_order`.

## 5. Core Design Invariants

1. **Zero Runtime Dependencies**: `pyproject.toml` declares `dependencies = []` — runs purely on Python 3.11+ stdlib.
2. **Strict Typing**: Configured with `mypy --strict` and `ruff` across `src/stylometry`.
3. **Deterministic Outputs**: Identical prose or action strings always yield identical fingerprints, jargon replacements, and foresight trees.
4. **Offline Privacy**: Draft articles and internal strategy memos never leave the local machine.

## 6. AIAG-VDA FMEA (Failure Mode and Effects Analysis)

| ID | Failure Mode | Potential Effect | S | O | D | RPN | Mitigation & Control |
| :--- | :--- | :--- | :---: | :---: | :---: | :---: | :--- |
| F1 | Legal forensic attribution expected | Insufficient corpus/neural rigor | 7 | 2 | 2 | 28 | Explicit non-goal under `When NOT to Use` |
| F2 | Creative fiction rewrites expected | Overly plain deterministic edits | 3 | 2 | 1 | 6 | Explicit non-goal: not a generative LLM rewriter |
| F3 | Empty text passed to fingerprinter | Zero-division in cadence math | 5 | 2 | 1 | 10 | Safe empty-text guard in `engine.py` |
| F4 | Excessive `max_order` on foresight tree | Exponential node expansion | 5 | 2 | 1 | 10 | Bounded `max_order` parameter |
| F5 | Domain term flagged as corporate jargon | Unwanted replacement suggestion | 4 | 3 | 2 | 24 | Transparent `JargonReplacement` list for human review |
| F6 | Monte-Carlo risk simulation expected | Deterministic tree only | 4 | 2 | 1 | 8 | Explicit non-goal under `When NOT to Use` |

## 7. CLI & MCP Integration Surface

- **CLI**: `stylometry stylometry`, `stylometry foresight`, `stylometry purify`.
- **MCP Server**: `stylometry-mcp` (`protocolVersion: 2026-07-28`) over stdio JSON-RPC 2.0.

## 8. Verification & Quality Gates

- **Test Suite**: `pytest -q`
- **Lint & Strict Typing**: `ruff check` (`E`, `F`, `I`, `UP`, `B`, `SIM`) and `mypy --strict`
- **Runnable Example**: `python examples/quickstart.py`
- **Related Docs**: `docs/spec.md`, `docs/COMPETITIVE_RESEARCH.md`

## 9. Scope Boundaries

`stylometry` is **not** a legal forensic authorship-attribution suite, **not** a generative LLM fiction rewriter, and **not** a probabilistic Monte-Carlo risk simulator.

## 10. Operational Notes

- Run `python examples/quickstart.py` to verify all three engines end to end.
- Use `stylometry purify` in publishing pipelines to flag corporate jargon before review.
- Pair `build_foresight_tree` with architecture reviews to surface 2nd- and 3rd-order side effects.

## 11. Glossary

- **Stylometry**: Quantitative analysis of writing style (lexical diversity, cadence, word frequencies).
- **Foresight Tree**: Structured hierarchy mapping 1st-, 2nd-, and 3rd-order consequences of a decision.
- **Jargon Purifier**: Deterministic scanner replacing bloated corporate clichés with plain wording.

## 12. Related Specifications

- Technical specification: `docs/spec.md`
- Competitive comparison: `docs/COMPETITIVE_RESEARCH.md`
- License: `Apache-2.0` (`LICENSE`)

*Verified for `stylometry` `v0.1.2` (`Apache-2.0`).*

## 13. Example Quickstart Summary

- `verify_author_stylometry("Short clear sentences keep readers focused. Measure every claim.")` returns `word_count > 0`.
- `purify_corporate_jargon("We will leverage synergy to circle back on deliverables.")` flags `jargon_hits >= 1`.
- `build_foresight_tree("Remove rate limits on public API", max_order=3)` produces `total_nodes > 0`.

*Run `python examples/quickstart.py` to verify locally.*
