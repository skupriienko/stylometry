# stylometry — Competitive Research

## Executive Summary

Open-source stylometry, readability, and linguistic fingerprinting tools include **`faststylometry`** (Burrows' Delta authorship attribution in Python), **`pystylometry`** (lexical diversity metrics like Yule's K and MTLD), **`textstat`** (readability indices), **`NLTK`** (foundational tokenization/POS tagging), and R's **`stylo`** package (the academic gold standard for computational stylometry).

`stylometry` (`v0.1.2`) complements those analytical libraries with a **zero-dependency, deterministic pre-publishing toolkit**: pairing authorial stylometric fingerprinting with a **corporate-jargon purifier** and a **3-order consequence foresight tree** inside a pure-stdlib Python CLI and stdio MCP server.

## Key Research Findings

1. **Lightweight Stylometric Features Rival Large Transformers for AI Detection**: *StyloAI* (arXiv:2405.10129) achieved strong multi-domain accuracy using 31 stylometric features and a Random Forest classifier without massive neural networks (https://arxiv.org/abs/2405.10129).
2. **Short-Text Stylometry Achieves High Separability**: arXiv:2507.00838 demonstrated that *StyloMetrix* features plus LightGBM distinguished Wikipedia text from GPT-4 outputs on 10-sentence snippets with SHAP-interpretable cues (https://arxiv.org/abs/2507.00838).
3. **Efficient CPU-Only Detectors Leverage Readability + Stylometry**: *NEULIF* (arXiv:2511.21744) combined stylometric and readability features in compact models (~10–25 MB) suitable for CPU execution (https://arxiv.org/abs/2511.21744).
4. **Burrows' Delta Remains the Cornerstone of Forensic Attribution**: John Burrows (2002) introduced z-score normalized function-word distances, implemented in Python by **`faststylometry`** (https://github.com/fastdatascience/faststylometry).
5. **R's `stylo` Package Leads Academic Digital Humanities**: Developed by Maciej Eder and Jan Rybicki, **`stylo`** offers clustering, consensus trees, and rolling delta analysis for literary corpora (https://github.com/computationalstylistics/stylo).
6. **Lexical Diversity Requires Length-Independent Metrics**: Beyond naive Type-Token Ratio (TTR), metrics like **Yule's K**, **MTLD**, and **Zipf's Law** remain stable across varying text lengths (`pystylometry`, https://pypi.org/project/pystylometry/).

## Competitor Profiles

### 1. `faststylometry`
- **Category**: Open-source Python forensic stylometry library (https://github.com/fastdatascience/faststylometry).
- **Strengths**: Implements **Burrows' Delta** for comparing disputed documents against candidate author corpora.
- **Limitations**: Attribution-focused; no corporate-jargon purifier, no 3-order consequence foresight tree, and no MCP server.

### 2. `pystylometry`
- **Category**: Open-source Python lexical diversity & stylometry package (https://pypi.org/project/pystylometry/).
- **Strengths**: Rich lexical richness metrics (TTR, MTLD, Yule's K/I, Hapax legomena).
- **Limitations**: Descriptive metrics only; does not purify jargon or build consequence foresight trees.

### 3. `textstat`
- **Category**: Open-source Python readability statistics library (https://pypi.org/project/textstat/).
- **Strengths**: Fast calculation of Flesch-Kincaid, Gunning Fog, SMOG, and Coleman-Liau grade levels.
- **Limitations**: Readability formulas only; no stylometric drift check, jargon purifier, or MCP server.

### 4. `stylo` (R package)
- **Category**: Academic R package for computational stylometry (https://github.com/computationalstylistics/stylo).
- **Strengths**: Gold-standard clustering, bootstrap consensus trees, and visualization for literary authorship attribution.
- **Limitations**: Requires R/RStudio (or `rpy2`); overkill for zero-dependency Python publishing pipelines.

### 5. `NLTK` (Natural Language Toolkit)
- **Category**: Foundational Python NLP library (https://www.nltk.org/).
- **Strengths**: Tokenizers, POS taggers, corpora, and n-gram extraction for custom research pipelines.
- **Limitations**: Low-level toolkit requiring external data downloads and custom glue code.

## Multi-Dimensional Comparison Matrix

| Dimension | `stylometry` | `faststylometry` | `pystylometry` | `textstat` | `stylo` (R) | `NLTK` |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Primary Job** | Fingerprint, jargon & foresight | Burrows' Delta attr. | Lexical diversity | Readability scores | Academic stylometry | General NLP lib |
| **Authorial Fingerprint** | Built-in (`engine.py`) | Burrows' Delta | Lexical metrics | Readability only | Consensus trees | Custom build |
| **Corporate-Jargon Purifier** | Built-in | No | No | No | No | No |
| **3-Order Foresight Tree** | Built-in | No | No | No | No | No |
| **Forensic Corpus Clustering** | No | Yes | No | No | Yes (gold std) | Custom build |
| **Readability Grade Levels** | Basic cadence | No | Some | Yes (comprehensive) | No | Custom build |
| **Runtime Dependencies** | `0` (pure stdlib) | NumPy / Pandas | Python pkg | Python pkg | R + CRAN | NLTK + data |
| **Stdio MCP Server** | Built-in (`2026-07-28`) | None | None | None | None | None |
| **Offline / Zero Egress** | Yes (100% local) | Yes | Yes | Yes | Yes | After data dl |
| **License / Cost** | Apache-2.0 | MIT | MIT | MIT | GPL-3.0 | Apache-2.0 |

## Architectural Differentiators

- **Pre-Publishing Triad**: Combines stylometric fingerprinting, corporate-jargon purification, and 3-order consequence foresight in a single pure-stdlib package.
- **Zero-Dependency Portability**: Runs directly on Python 3.11+ stdlib with no corpus downloads, NumPy, or R runtime.
- **Agent-Ready Stdio MCP**: Exposes `stylometry-mcp` (`protocolVersion: 2026-07-28`) for automated editorial checks.

## When Competitors Are Strictly Superior

- Choose **`faststylometry`** when performing **Burrows' Delta authorship attribution** against candidate author corpora in Python.
- Choose **`stylo` (R)** for **academic digital-humanities clustering, consensus trees, and forensic attribution**.
- Choose **`pystylometry`** when you need specialized **Yule's K, MTLD, and Hapax legomena** metrics.
- Choose **`textstat`** for comprehensive **Flesch-Kincaid, SMOG, and Gunning Fog** readability grading.
- Choose **`NLTK`** when building custom **tokenization, POS-tagging, and n-gram NLP pipelines**.

## Evaluation Methodology

Each tool was evaluated on documented upstream capabilities: authorship attribution, lexical diversity, readability grading, jargon purification, foresight trees, runtime footprint, and MCP support. No synthetic latency benchmarks are claimed.

## Deep-Dive Trade-Offs: Pre-Publishing Utility vs. Forensic Suites

1. **Zero-Setup Utility vs. Corpus Attribution**: `stylometry` checks individual drafts immediately without training corpora; forensic attribution tools compare across labeled author sets.
2. **Deterministic Rules vs. Neural Classifiers**: Rule-based fingerprinting and jargon replacement stay explainable, reproducible, and CPU-light.

## Maintenance & Update Cadence

- **Quarterly**: Re-verify upstream links and features for `faststylometry`, `pystylometry`, `textstat`, `stylo`, and `NLTK`.
- **Per Release**: Re-run `pytest -q --repos stylometry` alongside `pytest -q`.

## Frequently Asked Questions (FAQ)

**Q: Is `stylometry` a legal forensic authorship-attribution tool?**
No. Use **`faststylometry`** or R's **`stylo`** (with verified corpora) for formal authorship attribution.

**Q: Does it use an LLM to rewrite prose?**
No. `purify_corporate_jargon` applies deterministic, inspectable `JargonReplacement` rules.

## Summary Recommendation

- **Stylometric Drift Check, Jargon Purification & Foresight Trees**: Adopt `stylometry` (`pip install -e .`).
- **Academic Attribution & Readability**: Pair with **`faststylometry`**, **`pystylometry`**, **`textstat`**, or **`stylo`**.

## Glossary

- **Burrows' Delta**: Z-score adjusted distance metric over frequent function words (Burrows, 2002).
- **Yule's K**: Length-independent measure of lexical richness/repetition.
- **Zipf's Law**: Empirical power law relating word frequency inversely to rank.

## Sources & References

1. *StyloAI* (arXiv): https://arxiv.org/abs/2405.10129
2. *Stylometry in Short Samples* (arXiv): https://arxiv.org/abs/2507.00838
3. *NEULIF* (arXiv): https://arxiv.org/abs/2511.21744
4. `faststylometry`: https://github.com/fastdatascience/faststylometry
5. `pystylometry`: https://pypi.org/project/pystylometry/
6. `textstat`: https://pypi.org/project/textstat/
7. `stylo` (R package): https://github.com/computationalstylistics/stylo
8. `NLTK`: https://www.nltk.org/

*Maintained in `skupriienko/stylometry` under Apache-2.0.*

## Additional Research Context

- **Stylometric Fingerprinting vs. Black-Box Detectors**: Hand-engineered lexical and punctuation metrics offer transparent explanations instead of opaque probability scores.
- **Plain-Language Editing**: Removing bloated corporate clichés (`leverage synergy`, `circle back`) improves reading speed and accountability.
- **Multi-Order Thinking**: Structuring 1st-, 2nd-, and 3rd-order consequences helps teams catch unintended side effects before launch.

## Summary Verdict

- **Formal Authorship Attribution**: Use **`faststylometry`** or R's **`stylo`**.
- **Comprehensive Readability Grading**: Use **`textstat`**.
- **Zero-Dependency Fingerprinting, Jargon Purification & Foresight Trees**: Use **`stylometry`**.

*Last verified against upstream documentation in 2026.*
