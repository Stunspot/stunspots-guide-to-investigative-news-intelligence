---
title: "Knowledge Packs"
description: "Verified file sizes, upload recommendations, canonical source authority, and recovery steps for Stunspot's Guide to Investigative News Intelligence."
---

# Knowledge Packs — Stunspot's Guide to Investigative News Intelligence

> **Release:** `v1.2` (`2026-12-24`) · **OKF v0.3 bundle root:** `knowledge-packs/by-report/` (`13` reports: `10` `Reference`, `3` `Playbook`, plus `index.md` and `log.md`).

The [`knowledge-packs/`](https://github.com/Stunspot/stunspots-guide-to-investigative-news-intelligence/tree/main/knowledge-packs) directory contains the model-facing corpus. Use these files when loading the canon into AI Projects, RAG systems, long-context workspaces, agent memory, local search, or research notebooks. Non-Git users can download the entire release bundle as a single ZIP from the [Latest Release](https://github.com/Stunspot/stunspots-guide-to-investigative-news-intelligence/releases/latest).

**Canonical source authority:** The 13 individual reports in [`knowledge-packs/by-report/`](https://github.com/Stunspot/stunspots-guide-to-investigative-news-intelligence/tree/main/knowledge-packs/by-report) are the canonical source units. The 4 compiled packs and 1 omnibus are deterministically generated packaging copies. If a compiled pack or omnibus ever disagrees with a source report, the source report wins. Load **one** packaging tier into a workspace or index—do not index both compiled packs and individual source reports together without explicit deduplication.

The `docs/` directory is only navigation and usage guidance. The actual report corpus lives in `knowledge-packs/`.

## Recommended Default

Use the **compiled packs** (`4` files, `336 KB` total, `71–95 KB` per file) unless you have a specific reason not to. They preserve the canon’s four-volume structure, keep related concepts together, and reduce upload friction for tools with file-count limits.

Before uploading, check your platform's current file-size, file-count, privacy, and retention policies. Keep confidential source identities and legally privileged records outside uncompartmented cloud AI tools.

## Pack Types

| Pack | Files | Verified Size | Location | Best Use | Link |
|---|---:|---|---|---|---|
| **Compiled packs (Default)** | 4 | 336 KB total (`71–95 KB` each) | `knowledge-packs/compiled-packs/` | Recommended default: grouped volume coverage with low file count and full A–M sequence. | [Open compiled packs](https://github.com/Stunspot/stunspots-guide-to-investigative-news-intelligence/tree/main/knowledge-packs/compiled-packs) |
| **Source reports (Canonical)** | 13 | 361 KB total (`23–38 KB` each) | `knowledge-packs/by-report/` | Canonical units for precise RAG retrieval, selective upload, report-level citation, and editing. | [Open source reports](https://github.com/Stunspot/stunspots-guide-to-investigative-news-intelligence/tree/main/knowledge-packs/by-report) |
| **Omnibus** | 1 | 336 KB | `knowledge-packs/omnibus/` | One-file import, local archive, whole-canon search, or strong long-context/RAG systems. | [Open omnibus](https://github.com/Stunspot/stunspots-guide-to-investigative-news-intelligence/tree/main/knowledge-packs/omnibus) |

## Use and Recovery

1. **Choose the smallest unit that fits the task.** Start with the 4 compiled packs (`336 KB` total) or only the 1–3 source reports relevant to your active investigation.
2. **Verify complete upload.** Confirm your platform accepted the full file without truncation or skipped indexing.
3. **Probe retrieval before real work.** Ask a realistic newsroom question (such as handling three partisan blogs and a viral clip accusing a hospital of illegal dumping) and verify that the assistant cites real INI mechanics (`C-TOP`/`C-LND` upstream checks, `G-PIV` chronolocation, `F-EXP` primary records, `K-INT` Right-of-Reply and defamation review) rather than generic fact-checking advice.
4. **Recover cleanly when retrieval degrades.** If upload fails or retrieval becomes diffuse, step down in order: **Omnibus (`336 KB`) → Compiled Packs (`71–95 KB`) → Individual Source Reports (`23–38 KB`)**. If the model dumps heavy schemas on simple questions, instruct it to follow Report M's selective Tier 1/2/3 lens routing.

For the full load, starter instruction, verification, and troubleshooting workflow, see [How to Use This Canon](./how-to-use-this-canon.md).

## Volume-to-Pack Map

| Compiled Pack | Size | Source Reports Included | Conceptual Role |
|---|---:|---|---|
| [Volume 1. A-C — Foundations of Reality, Signal, and Judgment](https://github.com/Stunspot/stunspots-guide-to-investigative-news-intelligence/blob/main/knowledge-packs/compiled-packs/knowledge-investigative-news-intelligence-vol-1-a-c-foundations-of-reality-signal-and-judgment.md) | 94 KB | A, B, C | Epistemic constitution, Admiralty/ICD-203/PHIA confidence architecture, source topologies, upstream recovery, and laundering gates. |
| [Volume 2. D-G — Discovery and Thread Expansion Domains](https://github.com/Stunspot/stunspots-guide-to-investigative-news-intelligence/blob/main/knowledge-packs/compiled-packs/knowledge-investigative-news-intelligence-vol-2-d-g-discovery-and-thread-expansion-domains.md) | 95 KB | D, E, F, G | Weak-signal emergence, comparative rendering & missingness, typed public-records graphs, four-clock temporal dynamics, and OSINT chronolocation. |
| [Volume 3. H-J — Interpretation and Adversarial Sensemaking](https://github.com/Stunspot/stunspots-guide-to-investigative-news-intelligence/blob/main/knowledge-packs/compiled-packs/knowledge-investigative-news-intelligence-vol-3-h-j-interpretation-and-adversarial-sensemaking.md) | 71 KB | H, I, J | Non-unitary strategic actor modeling, propaganda & information operations, coordination safeguards, and bounded causal/ACH inference. |
| [Volume 4. K-M — Editorial Control, Failure Diagnosis, and Execution](https://github.com/Stunspot/stunspots-guide-to-investigative-news-intelligence/blob/main/knowledge-packs/compiled-packs/knowledge-investigative-news-intelligence-vol-4-k-m-editorial-control-failure-diagnosis-and-execution.md) | 77 KB | K, L, M | Editorial triage, Right-of-Reply & defamation risk, analytical failure diagnosis & red-teaming, unified 24-artifact routing, and OPSEC publication custody. |

## Source Reports

The source reports are the canonical individual A–M units (`361 KB` total across 13 files).

- [A. Reality Models, Event Ontology & Public-Reality Mapping](https://github.com/Stunspot/stunspots-guide-to-investigative-news-intelligence/blob/main/knowledge-packs/by-report/a-reality-models-event-ontology-and-public-reality-mapping.md) (`38 KB`) — ground reality, public reality, event ontology, traces, missingness, uncertainty, confidence, and reality projection.
- [B. Signal, Evidence & Confidence Architecture](https://github.com/Stunspot/stunspots-guide-to-investigative-news-intelligence/blob/main/knowledge-packs/by-report/b-signal-evidence-and-confidence-architecture.md) (`30 KB`) — relational signal, the judgment stack, evidence ceilings, Admiralty/ICD-203/PHIA scales, orthogonal corroboration, and claim lifecycle.
- [C. Information Ecosystems, Source Topologies & Platform Behavior](https://github.com/Stunspot/stunspots-guide-to-investigative-news-intelligence/blob/main/knowledge-packs/by-report/c-information-ecosystems-source-topologies-and-platform-behavior.md) (`30 KB`) — source topology, origin nodes, bridge nodes, platform affordances, upstream recovery, and false-positive-gated laundering detection.
- [D. Topic Discovery, Weak-Signal Detection & Story Emergence](https://github.com/Stunspot/stunspots-guide-to-investigative-news-intelligence/blob/main/knowledge-packs/by-report/d-topic-discovery-weak-signal-detection-and-story-emergence.md) (`28 KB`) — weak signals, anomaly baselines, emergence archetypes, candidate leads, maturation windows, and kill criteria.
- [E. Narrative Divergence, Coverage Gaps & Missingness Analysis](https://github.com/Stunspot/stunspots-guide-to-investigative-news-intelligence/blob/main/knowledge-packs/by-report/e-narrative-divergence-coverage-gaps-and-missingness-analysis.md) (`23 KB`) — comparative rendering, expected-versus-observed visibility, news-desert capacity safeguards, strategic silence, and follow-up decay.
- [F. Thread Following, Link Expansion, and Investigative Graph Construction](https://github.com/Stunspot/stunspots-guide-to-investigative-news-intelligence/blob/main/knowledge-packs/by-report/f-thread-following-link-expansion-and-investigative-graph-construction.md) (`25 KB`) — entrypoint expansion, FOIA/EDGAR/PACER/corporate-registry pursuit, typed directed relations, entity-resolution merge gates, and stopping logic.
- [G. Temporal Dynamics, Trend Formation, and Story Evolution](https://github.com/Stunspot/stunspots-guide-to-investigative-news-intelligence/blob/main/knowledge-packs/by-report/g-temporal-dynamics-trend-formation-and-story-evolution.md) (`25 KB`) — four investigative clocks, triggers vs. substrates, temporal regimes, narrative pivots, illusory-truth repetition, and OSINT chronolocation.
- [H. Power, Incentives & Strategic Actor Analysis](https://github.com/Stunspot/stunspots-guide-to-investigative-news-intelligence/blob/main/knowledge-packs/by-report/h-power-incentives-and-strategic-actor-analysis.md) (`25 KB`) — non-unitary actors, principal-agent fractures, leverage/dependency geometry, risk transfer, blame avoidance, and alignment vs. coordination.
- [I. Propaganda, Narrative Laundering & Information Operations](https://github.com/Stunspot/stunspots-guide-to-investigative-news-intelligence/blob/main/knowledge-packs/by-report/i-propaganda-narrative-laundering-and-information-operations.md) (`27 KB`) — operation analysis, seeding/routing/uptake, credibility laundering, agenda manipulation, Breakout scaling, C2PA caveats, and coordination safeguards.
- [J. Implied Reality, Causal Inference, and Unstated-Truth Extraction](https://github.com/Stunspot/stunspots-guide-to-investigative-news-intelligence/blob/main/knowledge-packs/by-report/j-implied-reality-causal-inference-and-unstated-truth-extraction.md) (`26 KB`) — causal pressure, causal directionality, ACH rival testing, knowledge-state inference, hidden incapacity, and second-order falsifiable predictions.
- [K. Editorial Prioritization, Escalation Logic & Intervention Strategy](https://github.com/Stunspot/stunspots-guide-to-investigative-news-intelligence/blob/main/knowledge-packs/by-report/k-editorial-prioritization-escalation-logic-and-intervention-strategy.md) (`26 KB`) — scarce-attention governance, EVSI, opportunity cost, strategic holds, Right-of-Reply, and U.S./UK defamation legal gating.
- [L. Failure Modes, Hallucinated Patterns & Analytical Breakdown](https://github.com/Stunspot/stunspots-guide-to-investigative-news-intelligence/blob/main/knowledge-packs/by-report/l-failure-modes-hallucinated-patterns-and-analytical-breakdown.md) (`25 KB`) — 8-stage failure cascades, anti-recursion provenance audits, blind fresh-context red-teaming, and anti-suspicion-theater calibration.
- [M. Analyst Workflows, Research Artifacts & Publication Systems](https://github.com/Stunspot/stunspots-guide-to-investigative-news-intelligence/blob/main/knowledge-packs/by-report/m-analyst-workflows-research-artifacts-and-publication-systems.md) (`34 KB`) — unified 24-artifact registry (`A-ONT`–`L-CAL`), selective lens-routing matrix, stateful artifact ecology, shield-law/OPSEC degradation, and Behavior Change Test.

## Omnibus

- [Stunspot's Guide to Investigative News Intelligence — Complete Omnibus](https://github.com/Stunspot/stunspots-guide-to-investigative-news-intelligence/blob/main/knowledge-packs/omnibus/knowledge-investigative-news-intelligence-omnibus.md) (`336 KB`, 1 file)

Use the omnibus when whole-canon continuity matters more than file modularity and your tool handles a `336 KB` single-file upload without retrieval degradation.

## OKF v0.3 Agent Bundle

`knowledge-packs/by-report/` is a self-contained **OKF v0.3** knowledge bundle (`10` `Reference` reports, `3` `Playbook` workflows, `index.md`, and `log.md`). Compiled packs (`336 KB`) and the omnibus (`336 KB`) live outside the bundle root and are deterministically compiled via `scripts/build_and_verify.py`.
