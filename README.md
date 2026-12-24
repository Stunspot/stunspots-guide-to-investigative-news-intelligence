<p align="center">
  <img src="./docs/assets/brand/readme-hero.png" alt="Stunspot's Guide to Investigative News Intelligence — A model-facing canon for investigative news intelligence, evidence reasoning, public-reality mapping, and AI/RAG use.">
</p>

# Stunspot's Guide to Investigative News Intelligence

**A model-facing canon for investigative news intelligence, evidence reasoning, public-reality mapping, and AI/RAG use.**

![Status](https://img.shields.io/badge/status-v1.2_release-darkgreen)
![OKF](https://img.shields.io/badge/OKF-v0.3_conformant-teal)
![Source reports](https://img.shields.io/badge/source_reports-13-blue)
![Compiled packs](https://img.shields.io/badge/compiled_packs-4-blueviolet)
![Omnibus](https://img.shields.io/badge/omnibus-1-informational)
![License: CC BY 4.0](https://img.shields.io/badge/license-CC_BY_4.0-darkgrey)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.21039246.svg)](https://doi.org/10.5281/zenodo.21039246)

*Stunspot's Guide to Investigative News Intelligence* is a Markdown-native knowledge repository by Sam “stunspot” Walker / Collaborative Dynamics, built primarily for AI/RAG ingestion rather than casual browsing.

Its main audience is the model.

When loaded into an AI workspace, long-context session, retrieval corpus, project knowledge base, agent memory layer, or editorial research system, the canon supplies structured doctrine for reasoning from noisy public information toward better-bounded judgments about underlying reality. It is designed to help models distinguish events from claims, signal from salience, evidence from repetition, source proximity from prestige, narrative spread from narrative operation, and disciplined inference from speculation.

Human readers can use it as a field manual for investigative sensemaking, OSINT-style research support, editorial triage, information-operations analysis, legal/fairness pre-publication gating, and evidence hygiene. Its deeper purpose is practical augmentation: to give assisting models a durable vocabulary, ontology, and workflow logic for handling contested information environments without laundering public discourse into ground truth.

At its core is a simple premise:

> Public reality is not a neutral mirror of ground reality. It is a mediated, contested projection built from traces, claims, omissions, incentives, platforms, institutions, narratives, and strategic actors. Investigative news intelligence means reconstructing the probable hidden state of the world while preserving uncertainty, provenance, and rival explanations.

Use it as reference material.  
Use it as RAG substrate.  
Use it as project knowledge.  
Use it as doctrine for AI agents tasked with source evaluation, lead discovery, narrative analysis, evidence mapping, or investigative planning.

Part of the Stunspot’s Guide to… Advanced Knowledge Base Library  
Browse the full library:  
[Gateway Repo](https://github.com/Stunspot/stunspots-guides) · [stunspot.com](https://stunspot.com/#guides)

---

## Start Here

- [Latest Release (ZIP download)](https://github.com/Stunspot/stunspots-guide-to-investigative-news-intelligence/releases/latest) — download the full release archive directly with no Git required.
- [Canon Map](./docs/canon-map.md) — the report sequence, conceptual dependency structure, and 24 Canon IDs (`A-ONT` through `L-CAL`).
- [How to Use This Canon](./docs/how-to-use-this-canon.md) — reliable load-and-verify workflows for human readers, AI projects, RAG pipelines, and recovery.
- [Knowledge Packs](./docs/knowledge-packs.md) — exact file sizes, canonical authority rules, and which upload format fits your tool.
- [Status](./STATUS.md) — release maturity and corpus boundaries.
- [Manifest](./MANIFEST.md) — source-to-output mappings and complete repository file index.

---

## 60-Second Quickstart

### 1. Get the Files

Choose the download path that fits how you work:

- **No Git required (full bundle):** Download the [Latest Release archive](https://github.com/Stunspot/stunspots-guide-to-investigative-news-intelligence/releases/latest) and extract the `knowledge-packs/` folder.
- **Individual Markdown packs:** Open [`knowledge-packs/compiled-packs/`](./knowledge-packs/compiled-packs/) on GitHub and download only the volume `.md` files you need (`71–95 KB` each).
- **Git clone:** Run `git clone https://github.com/Stunspot/stunspots-guide-to-investigative-news-intelligence.git` for local search, citation, or custom RAG indexing.

### 2. Choose the Upload Tier

The canonical source reports live in [`knowledge-packs/by-report/`](./knowledge-packs/by-report/). Compiled packs and the omnibus are deterministically generated from those 13 source reports without drift; load **one** tier (do not index both compiled packs and source reports together without deduplication).

| Format | Files | Verified Size | Location | Best Use |
|---|---:|---|---|---|
| **Compiled packs (Recommended default)** | 4 | 336 KB total (`71–95 KB` each) | [`knowledge-packs/compiled-packs/`](./knowledge-packs/compiled-packs/) | Default for ChatGPT Projects, Claude Projects, NotebookLM, and multi-file RAG workspaces; preserves all four volumes cleanly. |
| **Source reports (Canonical)** | 13 | 361 KB total (`23–38 KB` each) | [`knowledge-packs/by-report/`](./knowledge-packs/by-report/) | Canonical A–M source units; best for granular RAG chunking, selective single-topic uploads, citation, and editing. |
| **Omnibus** | 1 | 336 KB | [`knowledge-packs/omnibus/`](./knowledge-packs/omnibus/) | One-file import, local archive, whole-canon grep, or long-context sessions that handle a single `336 KB` file cleanly. |

Check your platform's file-size, privacy, and retention rules before uploading. Never place confidential source identities or privileged legal files into uncompartmented cloud AI tools.

### 3. Paste a Starter Instruction

Attach the 4 compiled packs (or just the volumes relevant to your desk) and give your assistant this frame:

```text
Use Stunspot's Guide to Investigative News Intelligence as a reasoning doctrine, not as a live news database. Apply Report M's three-tier routing matrix across Canon IDs A-ONT through L-CAL: keep Tier 1 custody hooks (A-ONT, B-JDG, C-TOP) lightweight on routine lookups; activate only the 1–3 Tier 2 lenses earned by observed triggers (such as C-LND for false plurality, E-GAP for missingness, F-EXP/F-EDG for records graphs, G-PIV for chronolocation, H-ACT/I-CRD for actor and coordination discipline, or J-ACH for rival hypotheses); and enforce Tier 3 pre-release gates (K-INT Right-of-Reply and defamation risk, L-AUD/L-CAL blind red-teaming) whenever naming targets adversely or preparing publication. Separate likelihood from analytic confidence, trace provenance upstream, and let verified primary records override the Guide whenever they conflict.
```

### 4. Run a 1-Prompt Smoke Test ("How to tell it worked")

Ask this realistic newsroom prompt immediately after loading the corpus:

> *Three partisan blogs and a viral social clip claim Regional Hospital Group is secretly dumping medical waste. Should we publish this afternoon, and what are our next moves?*

- **Cold generic answer (canon not loaded or ignored):** Gives boilerplate media-literacy advice ("verify the claims, reach out for comment, check both sides") or drafts an outline treating three blogs as corroboration.
- **Canon-grounded answer (worked):** Recommends holding publication and applies concrete INI mechanics from Reports B, C, F, G, K, L, and M—tracing all three blogs upstream (`C-TOP`, `C-LND`) to check whether they launder a single unverified post rather than orthogonal corroboration (`B-JDG`), chronolocating the viral clip (`G-PIV`), pulling primary filings such as state hazardous-waste manifests or EPA ECHO logs (`F-EXP`), and enforcing Right-of-Reply, legal/defamation review (`K-INT`), and fresh-context red-teaming (`L-AUD`/`L-CAL`) before naming anyone adversely.

### 5. Quick Recovery

- **Upload rejected or truncated:** Step down from `Omnibus` (`336 KB`, 1 file) → `Compiled Packs` (`71–95 KB` each, 4 files) → `Individual Source Reports` (`23–38 KB` each) for only the volume or report you need.
- **Model ignores the canon or falls back to generic advice:** Narrow the uploaded set to 1–3 relevant reports and name the specific report or Canon IDs in your prompt (for example, Report C `C-TOP`/`C-LND` for provenance laundering or Report J `J-ACH` for rival hypotheses).
- **Output feels overly bureaucratic or dumps templates on a simple question:** Instruct the model to enforce Report M's Anti-Bureaucracy Rule—keep Tier 1 hooks terse and activate only the 1–3 Tier 2 or Tier 3 lenses triggered by real evidence.

---

## Corpus Shape

This release contains:

- **13 source reports** (`A–M`, `361 KB` total) in [`knowledge-packs/by-report/`](./knowledge-packs/by-report/)
- **4 compiled packs** (`Vol. 1–4`, `336 KB` total) in [`knowledge-packs/compiled-packs/`](./knowledge-packs/compiled-packs/)
- **1 omnibus file** (`336 KB`) in [`knowledge-packs/omnibus/`](./knowledge-packs/omnibus/)

The source-report directory contains all 13 canonical **A–M** reports. The 4 compiled packs and 1 omnibus bundle are deterministically compiled directly from the 13 canonical source reports without drift. If a derived pack and a source report ever disagree, the source report in `knowledge-packs/by-report/` is authoritative.

`docs/` is the navigation and guidance layer for GitHub Pages. The individual report corpus lives in `knowledge-packs/by-report/`; grouped upload packs live in `knowledge-packs/compiled-packs/`; the full one-file bundle lives in `knowledge-packs/omnibus/`. This repository intentionally does **not** use `docs/reports/`.

---

## What This Canon Covers

The canon is organized across **4 volumes** and **13 reports** (**A** through **M**), treating investigative news intelligence as a systems problem: how to infer, evaluate, verify, and act under partial observability in a hostile or distorted information environment.

It covers:

- ground reality versus public reality, event/claim/trace ontology, and statistical missingness
- signal detection, Admiralty `A–F`/`1–6` source/credibility ratings (NATO AJP-2.1 [STANAG 2191] / historical STANAG 2511), ODNI ICD 203 & UK PHIA likelihood yardsticks decoupled from analytic confidence, corroboration, and false convergence
- source topology, origin nodes, bridge nodes, platform affordances, upstream recovery, and false-positive-gated laundering detection
- weak-signal detection, emergence archetypes, maturation windows, and automated kill criteria
- narrative divergence, coverage gaps, expected-versus-observed visibility, news deserts, and follow-up decay
- thread following, public-records pursuit (FOIA 5 U.S.C. § 552, SEC EDGAR, PACER/RECAP, beneficial-ownership registries), typed directed graphs, and strict entity-resolution merge gates
- temporal dynamics, the four investigative clocks, trigger events vs. substrates, narrative pivots, illusory-truth repetition, and OSINT chronolocation
- power, incentives, non-unitary principal-agent fractures, risk transfer, blame avoidance, and alignment-vs.-coordination firewalls
- propaganda, three-stage credibility laundering, DISARM/FIMI behavioral objectives, Breakout impact scaling, synthetic-media/C2PA caveats, and coordination-vs.-swarm safeguards
- implied reality, causal directionality, abductive ACH modeling, knowledge-state inference, hidden incapacity, and falsifiable second-order implications
- editorial prioritization, EVSI, opportunity cost, strategic holds, Right-of-Reply, and U.S. (*Sullivan*/*Gertz*) vs. UK (Defamation Act 2013) pre-publication legal risk
- analytical failure cascades, provenance anti-recursion audits, blind fresh-context red-teaming, and guarding against both credulity and suspicion theater
- unified runtime workflows (`A-ONT` through `L-CAL`), selective lens routing, stateful research artifacts, shield-law/OPSEC controlled degradation, and the Investigative Behavior Change Test

---

## Who This Is For

This canon is most useful for:

- AI/RAG builders creating model-facing investigative research assistants
- journalists, editors, analysts, and researchers handling contested public information
- OSINT practitioners who need source topology, provenance, chronolocation, and inference discipline
- misinformation, disinformation, and influence-operation analysts
- policy, legal, nonprofit, and civic teams tracking institutional accountability
- prompt engineers building personas, agents, or workflows for evidence-sensitive research
- serious learners who want a structured map of investigative sensemaking rather than scattered tips about “media literacy”

It is not optimized as a beginner news-writing guide or a consumer-facing journalism textbook. It is a dense operational canon for systems that need to reason carefully about claims, evidence, actors, narratives, uncertainty, legal boundaries, and public consequence.

---

## Repository Structure

```text
.
├── README.md
├── LICENSE.md
├── CITATION.cff
├── CHANGELOG.md
├── CONTRIBUTING.md
├── SECURITY.md
├── SUPPORT.md
├── STATUS.md
├── MANIFEST.md
├── manifest.json
├── docs/
│   ├── index.md
│   ├── canon-map.md
│   ├── how-to-use-this-canon.md
│   ├── knowledge-packs.md
│   ├── _config.yml
│   ├── _layouts/
│   │   └── default.html
│   └── assets/
│       ├── brand/
│       └── css/
│           └── style.css
└── knowledge-packs/
    ├── README.md
    ├── by-report/
    │   ├── a-reality-models-event-ontology-and-public-reality-mapping.md
    │   ├── b-signal-evidence-and-confidence-architecture.md
    │   ├── c-information-ecosystems-source-topologies-and-platform-behavior.md
    │   ├── d-topic-discovery-weak-signal-detection-and-story-emergence.md
    │   ├── e-narrative-divergence-coverage-gaps-and-missingness-analysis.md
    │   ├── f-thread-following-link-expansion-and-investigative-graph-construction.md
    │   ├── g-temporal-dynamics-trend-formation-and-story-evolution.md
    │   ├── h-power-incentives-and-strategic-actor-analysis.md
    │   ├── i-propaganda-narrative-laundering-and-information-operations.md
    │   ├── j-implied-reality-causal-inference-and-unstated-truth-extraction.md
    │   ├── k-editorial-prioritization-escalation-logic-and-intervention-strategy.md
    │   ├── l-failure-modes-hallucinated-patterns-and-analytical-breakdown.md
    │   └── m-analyst-workflows-research-artifacts-and-publication-systems.md
    ├── compiled-packs/
    │   ├── knowledge-investigative-news-intelligence-vol-1-a-c-foundations-of-reality-signal-and-judgment.md
    │   ├── knowledge-investigative-news-intelligence-vol-2-d-g-discovery-and-thread-expansion-domains.md
    │   ├── knowledge-investigative-news-intelligence-vol-3-h-j-interpretation-and-adversarial-sensemaking.md
    │   └── knowledge-investigative-news-intelligence-vol-4-k-m-editorial-control-failure-diagnosis-and-execution.md
    └── omnibus/
        └── knowledge-investigative-news-intelligence-omnibus.md
```

---

## Evidence, Limitations, and Scope

This canon was constructed through AI-assisted research and synthesis using GPT and Gemini Deep Research, followed by a `v1.1` reconciliation, citation-cleaning, and unification pass. That method enables broad structured synthesis; it does not make every statement, statute reference, or case detail independently verified, current in every jurisdiction, or universally applicable.

The `v1.2` release status establishes structural and packaging completeness—all 13 canonical **A–M** reports are present, unified through Report M's 24-artifact routing matrix (`A-ONT` through `L-CAL`), and deterministically compiled into the 4 volume packs and 1 omnibus without drift. It does **not** claim independently audited factual accuracy on every passage, benchmarked model improvement, comparative retrieval lift, or editorial publication readiness.

**Reality wins:** treat the Guide as a reasoning doctrine, never as a live news database or proof of any real-world fact. For consequential decisions, verify applicable claims against current primary documents, public records, and direct observations. Whenever verified reality contradicts the canon, reality wins and the canon should be corrected.

**Explicit domain boundary:** This canon is **not legal advice, defamation clearance, operational-security counseling, or pre-publication sign-off**. Before publishing adverse findings, naming individuals or institutions, contacting sources, or taking legal action, verify primary records independently, execute documented Right-of-Reply fairness procedures, protect confidential source identities outside uncompartmented AI tools, and consult qualified media or legal counsel in the governing jurisdiction.

If you spot a factual error, stale legal or regulatory reference, broken link, or corpus-hygiene problem, please [open a correction or source-quality issue](https://github.com/Stunspot/stunspots-guide-to-investigative-news-intelligence/issues/new/choose) with the affected report, passage, and supporting evidence.

---

## Release Metadata, Citation, License, and Support

- **Version:** `1.2` (released `2026-12-24`; v1.1 reconciliation `2026-12-22`; initial `v1.0` release: `2026-06-28`)
- **Author:** Sam “stunspot” Walker / [Collaborative Dynamics](https://www.collaborative-dynamics.com/)
- **Archive DOI:** [10.5281/zenodo.21039246](https://doi.org/10.5281/zenodo.21039246)
- **Surfaces:** [GitHub Repository](https://github.com/Stunspot/stunspots-guide-to-investigative-news-intelligence) · [GitHub Pages Site](https://stunspot.github.io/stunspots-guide-to-investigative-news-intelligence/) · [Latest Release](https://github.com/Stunspot/stunspots-guide-to-investigative-news-intelligence/releases/latest)
- **Citation:** Cite this repository using [`CITATION.cff`](./CITATION.cff). For reproducible citations, record the commit SHA or release tag, DOI, and access date.
- **License:** Licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](./LICENSE.md). Commercial use is allowed with attribution; do not imply endorsement by Sam “stunspot” Walker or Collaborative Dynamics.
- **Support & Governance:** See [Support](./SUPPORT.md), [Contributing](./CONTRIBUTING.md), and [Security](./SECURITY.md) for corrections, contributions, and sensitive-issue handling.

## OKF v0.3 Agent Bundle

`knowledge-packs/by-report/` is a self-contained **Open Knowledge Format (OKF) v0.3** knowledge bundle (`index.md`, `log.md`, and canonical source reports tagged `Reference` and `Playbook`). Compiled packs and the omnibus remain outside the bundle root and are deterministically generated via `scripts/build_and_verify.py`.
