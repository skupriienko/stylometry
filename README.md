# stylometry

[![CI](https://github.com/skupriienko/stylometry/actions/workflows/ci.yml/badge.svg)](https://github.com/skupriienko/stylometry/actions/workflows/ci.yml) ![Version v0.1.1](https://img.shields.io/badge/version-v0.1.1-blue.svg) ![Python 3.11+](https://img.shields.io/badge/python-3.11%2B-3776AB.svg) ![Zero Dependencies](https://img.shields.io/badge/dependencies-0%20runtime-2ea44f.svg) ![MCP 2026-07-28](https://img.shields.io/badge/MCP-2026--07--28-6f42c1.svg) ![License: Apache-2.0](https://img.shields.io/badge/license-Apache--2.0-green.svg) [![Try Live](https://img.shields.io/badge/Try%20Live-skupriienko.github.io%2F%23ai--lab-ff69b4.svg)](https://skupriienko.github.io/#ai-lab)

Detect AI-slop drift, corporate-jargon bloat, and unmodeled 2nd/3rd-order side effects before publishing: authorial stylometric fingerprinter, corporate-jargon purifier, and 3-order consequence foresight tree.

## The Problem

AI-slop drift, corporate-jargon bloat, and unmodeled 2nd/3rd-order side effects erode technical writing and decision memos before publishing. `stylometry` provides a deterministic authorial stylometric fingerprinter, corporate-jargon purifier, and 3-order consequence foresight tree with zero runtime dependencies.

## Installation

```bash
pip install -e .
```

## Quickstart

Run the verified quickstart script:

```bash
python examples/quickstart.py
stylometry --help
```

```python
"""Quickstart example for stylometry."""

from stylometry import (
    build_foresight_tree,
    purify_corporate_jargon,
    verify_author_stylometry,
)

rep = verify_author_stylometry("Short clear sentences keep readers focused. Measure every claim.")
assert rep.word_count > 0

pur = purify_corporate_jargon("We will leverage synergy to circle back on deliverables.")
assert pur.jargon_hits >= 1

tree = build_foresight_tree("Remove rate limits on public API", max_order=3)
assert tree.total_nodes > 0
print("stylometry quickstart OK:", pur.jargon_hits, tree.total_nodes)
```

## Technical Architecture & Specialist Reference

See [docs/spec.md](docs/spec.md) for the full specification.

| Component | Responsibility |
| :--- | :--- |
| `engine.py` | `verify_author_stylometry`, `build_foresight_tree`, `purify_corporate_jargon`. |
| `models.py` | Typed models (`StylometryReport`, `ForesightTreeReport`, `ConsequenceNode`, `PurifyReport`, `JargonReplacement`). |
| `cli.py` & `mcp_server.py` | CLI (`stylometry`, `foresight`, `purify`) and MCP server. |

- **CLI subcommands:** `stylometry`, `foresight`, `purify`
- **MCP server:** `stylometry-mcp` (stdio JSON-RPC 2.0)

## Competitive Comparison Matrix

| Capability | `stylometry` | `faststylometry` | `pystylometry` | `textstat` | `stylo` (R) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Authorial stylometric fingerprint | Built-in (`engine.py`) | Burrows' Delta | Lexical metrics | Readability | Full corpus |
| Corporate-jargon purifier | Built-in | No | No | No | No |
| 3-order consequence foresight tree | Built-in | No | No | No | No |
| Runtime dependencies | `0` (pure stdlib) | NumPy / Pandas | Python pkg | Python pkg | R + CRAN |
| Stdio MCP server | Built-in (`stylometry-mcp`) | None | None | None | None |

See [docs/COMPETITIVE_RESEARCH.md](docs/COMPETITIVE_RESEARCH.md) and [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) for full profiles and verified citations.

## When NOT to Use

- You need forensic legal authorship attribution using neural embeddings or external corpora.
- You want a generative LLM rewriter for creative fiction.
- You need probabilistic Monte-Carlo risk simulation.

## Maintainer

Serhii Kupriienko (@skupriienko) — https://github.com/skupriienko · https://skupriienko.github.io/
