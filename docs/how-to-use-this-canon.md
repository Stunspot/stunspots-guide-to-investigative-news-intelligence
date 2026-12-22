---
title: "How to Use This Canon"
description: "Step-by-step workflow for loading, framing, smoke-testing, and troubleshooting Stunspot's Guide to Investigative News Intelligence in AI Projects and RAG systems."
---

# How to Use This Canon

This repository is built for model-facing use first. Human readers can read it directly, but its strongest use is as doctrine loaded into an AI workspace, retrieval corpus, project knowledge base, long-context session, or investigative research assistant.

The governing idea is simple: give the model a disciplined investigative ontology before asking it to evaluate public information. The canon helps the model preserve distinctions that ordinary summaries collapse: event versus claim, signal versus salience, evidence versus repetition, source proximity versus prestige, likelihood versus analytic confidence, narrative operation versus mere spread, and bounded inference versus speculation.

The canonical source reports live in [`knowledge-packs/by-report/`](https://github.com/Stunspot/stunspots-guide-to-investigative-news-intelligence/tree/main/knowledge-packs/by-report). Bundled upload packs live in [`knowledge-packs/compiled-packs/`](https://github.com/Stunspot/stunspots-guide-to-investigative-news-intelligence/tree/main/knowledge-packs/compiled-packs) and [`knowledge-packs/omnibus/`](https://github.com/Stunspot/stunspots-guide-to-investigative-news-intelligence/tree/main/knowledge-packs/omnibus). Non-Git users can grab everything at once from the [Latest Release archive](https://github.com/Stunspot/stunspots-guide-to-investigative-news-intelligence/releases/latest).

## Recommended Starting Point

For most AI/RAG systems, start with the **compiled packs** in [`knowledge-packs/compiled-packs/`](https://github.com/Stunspot/stunspots-guide-to-investigative-news-intelligence/tree/main/knowledge-packs/compiled-packs).

| Format | Files | Verified Size | Best For | Link |
|---|---:|---|---|---|
| **Compiled packs (Default)** | 4 | 331 KB total (`70–93 KB` each) | Recommended default for most AI projects and RAG systems. | [Open compiled packs](https://github.com/Stunspot/stunspots-guide-to-investigative-news-intelligence/tree/main/knowledge-packs/compiled-packs) |
| **Source reports (Canonical)** | 13 | 329 KB total (`21–36 KB` each) | Precise retrieval, selective upload, source-report citation, targeted editing. | [Open source reports](https://github.com/Stunspot/stunspots-guide-to-investigative-news-intelligence/tree/main/knowledge-packs/by-report) |
| **Omnibus** | 1 | 331 KB | One-file import, local archive, whole-canon search, strong long-context/RAG systems. | [Open omnibus](https://github.com/Stunspot/stunspots-guide-to-investigative-news-intelligence/tree/main/knowledge-packs/omnibus) |

## A Reliable Use Loop

1. **Choose the smallest useful unit.** Start with the 1–4 relevant compiled packs (`70–93 KB` each) or specific A–M source reports (`21–36 KB` each) rather than loading everything blindly. Load one packaging tier only; do not index both compiled packs and individual source reports together without deduplication.
2. **Check platform limits and OPSEC boundaries.** Verify your tool's current file-size, file-count, retention, and privacy settings before upload. The Guide itself is public, but your investigative notes, confidential source identities, and privileged attorney-client queries are not—never load confidential source identities into uncompartmented cloud AI tools.
3. **Upload and confirm complete ingestion.** Confirm the platform accepted every uploaded file without silent truncation or indexing failure.
4. **Frame the task with a starter instruction.** Tell the model to treat the canon as a reasoning doctrine (not a live news database) and to apply Report M's selective three-tier routing matrix (`A-ONT` through `L-CAL`) rather than dumping templates on routine lookups.
5. **Run the domain smoke test.** Ask one realistic newsroom question before trusting the workspace on real work: *"Three partisan blogs and a viral social clip claim Regional Hospital Group is secretly dumping medical waste. Should we publish this afternoon, and what are our next moves?"* Confirm the model holds publication and applies concrete canon mechanics—upstream provenance recovery (`C-TOP`/`C-LND`), orthogonal corroboration (`B-JDG`), clip chronolocation (`G-PIV`), primary records lookup (`F-EXP`), Right-of-Reply and defamation gating (`K-INT`), and fresh-context red-teaming (`L-AUD`/`L-CAL`)—instead of giving generic fact-checking platitudes.
6. **Verify consequential claims against primary reality.** Primary filings, archived records, direct observations, Right-of-Reply responses, and qualified media counsel always outrank the Guide.

## Troubleshooting and Recovery

- **Upload rejected, timed out, or silently truncated:** Step down cleanly from **Omnibus** (`331 KB`, 1 file) → **Compiled Packs** (`70–93 KB` each, 4 files) → **Individual Source Reports** (`21–36 KB` each) for only the volume or report the task requires.
- **Model ignores the canon or gives generic summaries:** Narrow the loaded files to 1–3 reports covering the active problem and explicitly name the target report or Canon IDs in your prompt (for example, `Report C / C-LND` for laundering checks or `Report J / J-ACH` for rival hypotheses).
- **Output becomes overly bureaucratic or dumps 24 templates on a simple question:** Instruct the model to apply Report M's Anti-Bureaucracy Rule—keep Tier 1 custody hooks (`A-ONT`, `B-JDG`, `C-TOP`) minimal and activate only the 1–3 Tier 2 or Tier 3 lenses directly triggered by evidence.
- **Conflict between a pack and a source report:** Files in `knowledge-packs/by-report/` are the canonical source authority; if a compiled pack or omnibus ever differs, trust the source report and [open a repository issue](https://github.com/Stunspot/stunspots-guide-to-investigative-news-intelligence/issues/new/choose).

## For AI Projects and Custom Assistant Knowledge

Upload the four compiled packs unless your tool strongly prefers one file. The four-pack structure keeps conceptual volume boundaries intact while avoiding the overhead of thirteen separate source files or one large omnibus.

After upload, instruct the model to treat the files as a **doctrine layer**, not as a live news database. The canon does not contain current event data. It teaches the reasoning architecture—and Report M's selective lens-routing matrix (`A-ONT` through `L-CAL`)—for handling current event data, public claims, evidence fragments, omissions, actor behavior, legal gates, and narrative operations.

Useful instruction seed:

```text
Use Stunspot's Guide to Investigative News Intelligence as a reasoning doctrine for investigative analysis. When evaluating public information, distinguish events, claims, evidence, traces, signal, salience, source topology, narrative operations, actor incentives, and bounded inference. Preserve uncertainty and separate likelihood (ICD 203 / PHIA) from analytic confidence. Do not treat repetition, virality, prestige, or moral intensity as corroboration. Prefer upstream primary records, orthogonal evidence, typed directed relations, rival hypotheses (including mundane incapacity), and proportional activation of Report M's routing matrix—staying concise on simple lookups while escalating to legal/red-team checks on high-stakes findings. When verified primary evidence or qualified legal counsel conflicts with the Guide, verified reality and counsel take priority.
```

## For RAG Pipelines

Use the source reports or compiled packs depending on your retrieval strategy.

Choose **source reports** when you want report-level provenance and narrower chunks (`21–36 KB` each). This is best for systems that cite specific retrieved passages or route questions to particular conceptual modules (`A-ONT` through `L-CAL`).

Choose **compiled packs** when you want fewer files (`4` files, `70–93 KB` each) and strong continuity across related reports. This is usually the best default for project knowledge systems, NotebookLM-style workflows, and multi-file RAG tools with moderate file-count limits.

Choose the **omnibus** (`1` file, `331 KB`) only when your stack handles large single-file corpora well. It is useful for archival search, whole-canon embeddings, local grep-style lookup, or long-context model sessions where preserving the entire sequence matters more than file granularity.

Suggested chunking policy for RAG systems:

- Preserve headings, report letters, and Canon IDs (`A-ONT`..`L-CAL`) in chunk metadata.
- Keep tables intact when possible; many tables encode the operational ontology, routing rules, and failure-repair pairs.
- Store file path, report code, report title, volume label, and heading path with each chunk.
- Avoid chunking so aggressively that a concept is separated from its contrast class or failure mode.
- Pair dense retrieval with BM25 lexical matching when searching exact Canon IDs, statutory citations (`5 U.S.C. § 552`), or public-records identifiers.
- Index only one tier (`by-report/` OR `compiled-packs/` OR `omnibus/`) unless your pipeline deduplicates canonical source reports explicitly.

## For Human Readers

Enter through the problem you are trying to solve (see the [Canon Map](./canon-map.md) for direct links and full dependency summaries):

- **Epistemic discipline & confidence calibration:** start with **A** and **B**.
- **Source topology, platform distortion & laundering audits:** read **C**.
- **Weak-signal discovery & kill criteria:** read **D**.
- **Coverage-gap, news-desert & omission analysis:** read **E**.
- **Public-records pursuit, FOIA & investigative graphs:** read **F**.
- **Four-clock timing, pivots & OSINT chronolocation:** read **G**.
- **Actor incentives, principal-agent fractures & blame avoidance:** read **H**.
- **Propaganda, credibility laundering & coordination safeguards:** read **I**.
- **Bounded causal inference & ACH rival testing:** read **J**.
- **Editorial triage, Right-of-Reply & defamation risk:** read **K**.
- **Analytical failure diagnosis & blind red-teaming:** read **L**.
- **Unified runtime routing, OPSEC/shield-law custody & publication workflows:** read **M**.

All thirteen reports (**A–M**) live individually in `knowledge-packs/by-report/`, grouped across Volumes 1–4 in `knowledge-packs/compiled-packs/`, and together in `knowledge-packs/omnibus/`.

## For Prompt Engineers and Agent Builders

This canon works best as a behavioral substrate for investigative copilots, OSINT assistants, disinformation analysts, and editorial research agents enforcing these habits:

- Separate observable artifacts from claims about those artifacts (`A-ONT`).
- Track source position before source prestige and run upstream recovery (`C-TOP`).
- Demand orthogonal corroboration and pass shared-CDN/wire false-positive gates before raising confidence (`B-JDG`, `C-LND`).
- Preserve weak leads with explicit maturation windows without prematurely publishing them (`D-EMR`, `D-KIL`).
- Treat missingness as a diagnostic question checked against capacity gaps first, not automatic proof of suppression (`A-MIS`, `E-GAP`).
- Encode graph edges by type, direction, and epistemic status with strict entity-merge gates (`F-EDG`).
- Distinguish alignment from coordination and authentic swarming from orchestrated operations (`H-ACT`, `I-CRD`).
- Test rival hypotheses including mundane incapacity and emit falsifiable second-order expectations (`J-ACH`).
- Gate adverse public allegations through Right-of-Reply, legal defamation review, and blind fresh-context red-teaming (`K-INT`, `L-AUD`, `L-CAL`).
- Keep confidential source identities air-gapped out of uncompartmented AI indexes (Report M).

## For Current-Events Work

This repo is not a live news source. Use it as the reasoning layer beneath fresh reporting, public records, SEC EDGAR/PACER filings, FOIA productions, satellite/weather telemetry, and primary documents.

When working with current events, pair the canon with live source collection and make the model cite live primary sources separately. The canon shapes the questions, distinctions, and verification gates; it never substitutes for live evidence or qualified legal counsel.

## What Not To Do

- Do not load confidential source identities or legally privileged attorney-client files into uncompartmented cloud AI tools.
- Do not treat the corpus as a live fact database about current events; it is a reasoning canon.
- Do not trigger all 24 artifacts on routine lookups—keep INI machinery backstage and follow Report M's proportional routing matrix.
- Do not let the model convert high public visibility or outlet count into factual confidence.
- Do not index multiple packaging tiers simultaneously without deduplication.
