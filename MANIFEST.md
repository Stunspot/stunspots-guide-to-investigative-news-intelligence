# Manifest — Stunspot's Guide to Investigative News Intelligence

Generated: 2026-12-24T23:15:00Z
Public canon release: 2026-12-24 (v1.2, OKF v0.3; v1.1 reconciliation pass: 2026-12-22)

## Citation and Archive

**DOI:** https://doi.org/10.5281/zenodo.21039246  
**Zenodo Record:** https://zenodo.org/records/21039246

## Canon Identity

- Title: Stunspot's Guide to Investigative News Intelligence
- Short positioning: The Investigative News Intelligence (INI) Canon
- Version: 1.2
- Release date: 2026-12-24 (v1.1 reconciliation: 2026-12-22; initial v1.0 release: 2026-06-28)
- Author attribution: Sam “stunspot” Walker / Collaborative Dynamics
- License: Creative Commons Attribution 4.0 International (CC BY 4.0)
- Repository: `Stunspot/stunspots-guide-to-investigative-news-intelligence`

## Directory Policy

- `docs/` contains GitHub Pages navigation, usage guidance, layout, and site assets.
- `knowledge-packs/by-report/` contains the 13 canonical individual source reports (A–M).
- `knowledge-packs/compiled-packs/` contains the 4 grouped upload packs deterministically compiled from the source reports.
- `knowledge-packs/omnibus/` contains the whole-corpus bundle deterministically compiled from the 13 source reports.
- Do not create `docs/reports/`; individual reports do not live under `docs/` in this repository.

## Counts

- Source reports: 13
- Compiled packs: 4
- Omnibus files: 1
- Unclassified corpus files: 0

## Top-Level Repository Files

- `.editorconfig`
- `.gitattributes`
- `.gitignore`
- `README.md`
- `LICENSE.md`
- `CITATION.cff`
- `CHANGELOG.md`
- `CONTRIBUTING.md`
- `SECURITY.md`
- `SUPPORT.md`
- `STATUS.md`
- `MANIFEST.md`
- `manifest.json`
- `AGENTS.md`
- `context7.json`
- `.zenodo.json`

## Documentation and Site Files

- `docs/index.md`
- `docs/canon-map.md`
- `docs/how-to-use-this-canon.md`
- `docs/knowledge-packs.md`
- `docs/_config.yml`
- `docs/_layouts/default.html`
- `docs/llms.txt`
- `docs/robots.txt`
- `docs/assets/css/style.css`
- `docs/assets/brand/` (`coldwire-bg.jpg`, `pages-hero.png`, `readme-hero.jpg`, `readme-hero.png`, `social-preview.jpg`)
- `knowledge-packs/README.md`

## Repository Automation & Issue Templates (`.github/`)

- `.github/workflows/line-ending-policy.yml`
- `.github/workflows/verify-canon.yml`
- `.github/pull_request_template.md`
- `.github/ISSUE_TEMPLATE/config.yml`
- `.github/ISSUE_TEMPLATE/broken-link-or-file-issue.yml`
- `.github/ISSUE_TEMPLATE/source-quality-or-citation-note.yml`
- `.github/ISSUE_TEMPLATE/typo-or-clarity-fix.yml`

## Source Reports (`knowledge-packs/by-report/`)

- `A` — *A. Reality Models, Event Ontology & Public-Reality Mapping* → `knowledge-packs/by-report/a-reality-models-event-ontology-and-public-reality-mapping.md`
- `B` — *B. Signal, Evidence & Confidence Architecture* → `knowledge-packs/by-report/b-signal-evidence-and-confidence-architecture.md`
- `C` — *C. Information Ecosystems, Source Topologies & Platform Behavior* → `knowledge-packs/by-report/c-information-ecosystems-source-topologies-and-platform-behavior.md`
- `D` — *D. Topic Discovery, Weak-Signal Detection & Story Emergence* → `knowledge-packs/by-report/d-topic-discovery-weak-signal-detection-and-story-emergence.md`
- `E` — *E. Narrative Divergence, Coverage Gaps & Missingness Analysis* → `knowledge-packs/by-report/e-narrative-divergence-coverage-gaps-and-missingness-analysis.md`
- `F` — *F. Thread Following, Link Expansion, and Investigative Graph Construction* → `knowledge-packs/by-report/f-thread-following-link-expansion-and-investigative-graph-construction.md`
- `G` — *G. Temporal Dynamics, Trend Formation, and Story Evolution* → `knowledge-packs/by-report/g-temporal-dynamics-trend-formation-and-story-evolution.md`
- `H` — *H. Power, Incentives & Strategic Actor Analysis* → `knowledge-packs/by-report/h-power-incentives-and-strategic-actor-analysis.md`
- `I` — *I. Propaganda, Narrative Laundering & Information Operations* → `knowledge-packs/by-report/i-propaganda-narrative-laundering-and-information-operations.md`
- `J` — *J. Implied Reality, Causal Inference, and Unstated-Truth Extraction* → `knowledge-packs/by-report/j-implied-reality-causal-inference-and-unstated-truth-extraction.md`
- `K` — *K. Editorial Prioritization, Escalation Logic & Intervention Strategy* → `knowledge-packs/by-report/k-editorial-prioritization-escalation-logic-and-intervention-strategy.md`
- `L` — *L. Failure Modes, Hallucinated Patterns & Analytical Breakdown* → `knowledge-packs/by-report/l-failure-modes-hallucinated-patterns-and-analytical-breakdown.md`
- `M` — *M. Analyst Workflows, Research Artifacts & Publication Systems* → `knowledge-packs/by-report/m-analyst-workflows-research-artifacts-and-publication-systems.md`

## Compiled Packs (`knowledge-packs/compiled-packs/`)

- **Volume 1. A-C — Foundations of Reality, Signal, and Judgment** (`A, B, C`) → `knowledge-packs/compiled-packs/knowledge-investigative-news-intelligence-vol-1-a-c-foundations-of-reality-signal-and-judgment.md`
- **Volume 2. D-G — Discovery and Thread Expansion Domains** (`D, E, F, G`) → `knowledge-packs/compiled-packs/knowledge-investigative-news-intelligence-vol-2-d-g-discovery-and-thread-expansion-domains.md`
- **Volume 3. H-J — Interpretation and Adversarial Sensemaking** (`H, I, J`) → `knowledge-packs/compiled-packs/knowledge-investigative-news-intelligence-vol-3-h-j-interpretation-and-adversarial-sensemaking.md`
- **Volume 4. K-M — Editorial Control, Failure Diagnosis, and Execution** (`K, L, M`) → `knowledge-packs/compiled-packs/knowledge-investigative-news-intelligence-vol-4-k-m-editorial-control-failure-diagnosis-and-execution.md`

## Omnibus (`knowledge-packs/omnibus/`)

- **Complete Omnibus (A–M)** → `knowledge-packs/omnibus/knowledge-investigative-news-intelligence-omnibus.md`

## Source Authority Notes

- Source reports (`knowledge-packs/by-report/`) are the canonical individual units.
- Compiled packs and the omnibus are deterministically generated from the canonical source reports without drift.
- `manifest.json` preserves machine-readable release metadata.

## OKF v0.3 Bundle Metadata & Build Tooling (`v1.2`)

- `knowledge-packs/by-report/index.md` — OKF v0.3 bundle root metadata (`okf_version: "0.3"`, `license: CC-BY-4.0`) and catalog (`4 KB`)
- `knowledge-packs/by-report/log.md` — OKF chronological update log (`1 KB`, no frontmatter)
- `scripts/build_and_verify.py` — deterministic pack compiler and parity/OKF verifier (`--build` / `--check`)
