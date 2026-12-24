---
title: "Home"
description: "Model-facing investigative news intelligence canon (13 reports, 4 compiled packs, 336 KB) for evidence reasoning, source topology, narrative analysis, and bounded inference."
---

<p align="center">
  <img src="./assets/brand/pages-hero.png" alt="Stunspot's Guide to Investigative News Intelligence — A model-facing canon for investigative news intelligence, evidence reasoning, public-reality mapping, and AI/RAG use.">
</p>

# Stunspot's Guide to Investigative News Intelligence

**A model-facing canon for investigative news intelligence, evidence reasoning, public-reality mapping, and AI/RAG use.**

*Version 1.2 (2026-12-24) · OKF v0.3 (10 Reference, 3 Playbook) · License: [CC BY 4.0](https://github.com/Stunspot/stunspots-guide-to-investigative-news-intelligence/blob/main/LICENSE.md) · DOI: [10.5281/zenodo.21039246](https://doi.org/10.5281/zenodo.21039246)*

This site is the navigation layer for the repository. The canonical individual report corpus lives in `knowledge-packs/by-report/`; the grouped upload packs live in `knowledge-packs/compiled-packs/`; the whole-corpus bundle lives in `knowledge-packs/omnibus/`.

The canon is built for AI/RAG ingestion first and human navigation second. It gives models and analysts a structured vocabulary for working under partial observability: distinguishing public visibility from material significance, claims from evidence, apparent plurality from independent corroboration, and narrative fit from causal pressure.

## Start Here

- [Download Latest Release (ZIP)](https://github.com/Stunspot/stunspots-guide-to-investigative-news-intelligence/releases/latest) — grab the complete release archive directly with no Git required.
- [Canon Map](./canon-map.md) — understand the A–M sequence, conceptual dependencies, and all 24 Canon IDs (`A-ONT` through `L-CAL`).
- [How to Use This Canon](./how-to-use-this-canon.md) — reliable load, smoke-test, prompt, and recovery workflows for AI projects, RAG systems, and human analysts.
- [Knowledge Packs](./knowledge-packs.md) — verified file sizes, canonical authority rules, and format selection.
- [GitHub Repository](https://github.com/Stunspot/stunspots-guide-to-investigative-news-intelligence) — full corpus files, manifest, license, and issue tracker.

## 60-Second Quickstart

1. **Get the files:** Download the [Latest Release ZIP](https://github.com/Stunspot/stunspots-guide-to-investigative-news-intelligence/releases/latest), open individual `.md` volume files in [`knowledge-packs/compiled-packs/`](https://github.com/Stunspot/stunspots-guide-to-investigative-news-intelligence/tree/main/knowledge-packs/compiled-packs) (`71–95 KB` each, `336 KB` total), or clone the repository.
2. **Upload one tier:** Start with the **4 compiled packs** (`336 KB` total) in ChatGPT Projects, Claude Projects, NotebookLM, or RAG workspaces. Avoid indexing both compiled packs and individual source reports together without deduplication.
3. **Frame the assistant:** Instruct the model to treat the Guide as a reasoning doctrine (not a live news database) using Report M's selective routing matrix (`A-ONT` through `L-CAL`)—keeping Tier 1 hooks terse, activating only 1–3 triggered Tier 2 lenses, and enforcing Tier 3 legal/fairness and red-team gates before adverse naming or publication.
4. **Verify it took hold:** Ask how a newsroom should handle three partisan blogs and a viral clip accusing a local hospital of illegal medical-waste dumping. A grounded answer holds publication, traces whether the three blogs launder one upstream post (`C-TOP`/`C-LND`), chronolocates the clip (`G-PIV`), pulls primary filings (`F-EXP`), and enforces Right-of-Reply and legal review (`K-INT`) rather than drafting an exposé.

For the full starter instruction, retrieval loop, and troubleshooting steps, see [How to Use This Canon](./how-to-use-this-canon.md).

## Corpus at a Glance

| Layer | Files | Verified Size | Repository Path | Role | Action |
|---|---:|---|---|---|---|
| **Compiled packs** | 4 | 336 KB total (`71–95 KB` each) | `knowledge-packs/compiled-packs/` | Recommended default upload format; deterministically compiled from all 13 A–M reports grouped by volume. | [Open compiled packs](https://github.com/Stunspot/stunspots-guide-to-investigative-news-intelligence/tree/main/knowledge-packs/compiled-packs) |
| **Source reports** | 13 | 361 KB total (`23–38 KB` each) | `knowledge-packs/by-report/` | Canonical A–M source units for granular RAG retrieval, citation, and editing. | [Open source reports](https://github.com/Stunspot/stunspots-guide-to-investigative-news-intelligence/tree/main/knowledge-packs/by-report) |
| **Omnibus** | 1 | 336 KB | `knowledge-packs/omnibus/` | Full-corpus single-file bundle for local archive, search, or strong long-context systems. | [Open omnibus](https://github.com/Stunspot/stunspots-guide-to-investigative-news-intelligence/tree/main/knowledge-packs/omnibus) |
| **Release archive** | 1 ZIP | Full repository snapshot | GitHub Releases | Packaged snapshot for offline use and non-Git downloads. | [Download latest release](https://github.com/Stunspot/stunspots-guide-to-investigative-news-intelligence/releases/latest) |

The `docs/` directory intentionally contains navigation and usage guidance only. It is not the source-report corpus, and this repository does not use `docs/reports/`.

## What the Canon Is For

Use it when a model or analyst needs to reason about contested public information without collapsing into either naive literalism or conspiracy-patterning. The core work is disciplined reconstruction: recovering probable underlying reality from traces, omissions, documents, source topology, actor incentives, temporal shifts, adversarial narratives, bounded inference, legal/fairness gates, and auditable research artifacts.

## Evidence, Limitations, and Scope

This canon was built through AI-assisted research and synthesis using GPT and Gemini Deep Research and reconciled in `v1.1`. The `v1.2` release guarantees structural and packaging completeness across all 13 canonical A–M reports and derived packs; it is **not** a claim of independently verified accuracy on every passage, benchmarked model lift, or pre-publication clearance.

This Guide is **not legal advice, defamation clearance, operational-security counseling, or a live news database**. Verify primary documents independently, protect confidential source identities outside uncompartmented cloud AI tools, execute Right-of-Reply fairness steps, and consult qualified media counsel before publishing or acting on investigative findings. When verified primary reality contradicts the canon, reality wins.

Found an error, stale legal reference, or corpus-hygiene issue? [Open a correction or source-quality issue](https://github.com/Stunspot/stunspots-guide-to-investigative-news-intelligence/issues/new/choose) with the affected report, passage, and evidence.
