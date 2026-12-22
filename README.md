<p align="center">
  <img src="./docs/assets/brand/readme-hero.png" alt="Stunspot's Guide to Investigative News Intelligence — A model-facing canon for investigative news intelligence, evidence reasoning, public-reality mapping, and AI/RAG use.">
</p>

# Stunspot's Guide to Investigative News Intelligence

**A model-facing canon for investigative news intelligence, evidence reasoning, public-reality mapping, and AI/RAG use.**

![Status](https://img.shields.io/badge/status-v1.1_release-darkgreen)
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

- [Canon Map](./docs/canon-map.md) — the report sequence and conceptual dependency structure.
- [How to Use This Canon](./docs/how-to-use-this-canon.md) — practical guidance for human readers, AI projects, RAG workflows, and model instructions.
- [Knowledge Packs](./docs/knowledge-packs.md) — which upload format to use for which tool or workflow.
- [Status](./STATUS.md) — release maturity and corpus boundaries.
- [Manifest](./MANIFEST.md) — source-to-output mappings and complete repository file index.

---

## Corpus Shape

This release contains:

- **13 source reports** in [`knowledge-packs/by-report/`](./knowledge-packs/by-report/)
- **4 compiled packs** in [`knowledge-packs/compiled-packs/`](./knowledge-packs/compiled-packs/)
- **1 omnibus file** in [`knowledge-packs/omnibus/`](./knowledge-packs/omnibus/)

The source-report directory contains all 13 canonical **A–M** reports. The 4 compiled packs and 1 omnibus bundle are deterministically compiled directly from the 13 canonical source reports without drift.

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

## How To Use It

For most AI/RAG systems, start with the **compiled packs**. They preserve the canon’s four-volume conceptual sequence while keeping file count low.

Use the **source reports** when you need granular retrieval, selective upload, report-level citation, or targeted editing.

Use the **omnibus** when your system handles large single-file corpora well, when you want one archival artifact, or when you are working in a long-context environment that benefits from whole-canon continuity.

A good model-facing instruction looks like this:

```text
Use Stunspot's Guide to Investigative News Intelligence as a doctrine layer for investigative sensemaking. Treat retrieved passages as structured guidance for distinguishing events, claims, evidence, traces, signal, salience, source topology, narrative operations, and bounded inference. Preserve uncertainty and separate likelihood from analytic confidence. Track provenance to the upstream base. Do not convert repetition, prestige, or public visibility into factual confidence. Prefer orthogonal corroboration, typed directed relations, explicit rival hypotheses, and proportional activation of Report M's routing matrix over narrative closure.
```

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

## Release Metadata

Version: **1.1**  
Released: **2026-12-22** (initial v1.0 release: **2026-06-28**)  
License: **Creative Commons Attribution 4.0 International (CC BY 4.0)**  
Author: **Sam “stunspot” Walker / Collaborative Dynamics**

GitHub: https://github.com/Stunspot/stunspots-guide-to-investigative-news-intelligence  
Pages URL: https://stunspot.github.io/stunspots-guide-to-investigative-news-intelligence/

---

## Citation and License

Citation metadata is provided in [`CITATION.cff`](./CITATION.cff).

Unless otherwise stated, this repository is licensed under **Creative Commons Attribution 4.0 International** (**CC BY 4.0**). Commercial use is allowed with attribution; do not imply endorsement by Sam “stunspot” Walker / Collaborative Dynamics.

These materials are provided as-is for educational, research, design, and reference use. Verify high-impact claims and consult qualified legal counsel before relying on investigative outputs for publication or legal action.
