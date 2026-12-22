# How to Use This Canon

This repository is built for model-facing use first. Human readers can read it directly, but its strongest use is as doctrine loaded into an AI workspace, retrieval corpus, project knowledge base, long-context session, or investigative research assistant.

The governing idea is simple: give the model a disciplined investigative ontology before asking it to evaluate public information. The canon helps the model preserve distinctions that ordinary summaries collapse: event versus claim, signal versus salience, evidence versus repetition, source proximity versus prestige, likelihood versus analytic confidence, narrative operation versus mere spread, and bounded inference versus speculation.

## Recommended Starting Point

For most AI/RAG systems, start with the **compiled packs** in `knowledge-packs/compiled-packs/`.

| Format | Path | Best For |
|---|---|---|
| Source reports | `knowledge-packs/by-report/` | Precise retrieval, selective upload, source-report citation, targeted editing. |
| Compiled packs | `knowledge-packs/compiled-packs/` | Recommended default for most AI projects and RAG systems. |
| Omnibus | `knowledge-packs/omnibus/` | One-file import, local archive, whole-canon search, strong long-context/RAG systems. |

## For AI Projects and Custom Assistant Knowledge

Upload the four compiled packs unless your tool strongly prefers one file. The four-pack structure keeps conceptual volume boundaries intact while avoiding the overhead of thirteen separate source files or one very large omnibus.

After upload, instruct the model to treat the files as a **doctrine layer**, not as a live news database. The canon does not contain current event data. It teaches the reasoning architecture—and Report M's selective lens-routing matrix (`A-ONT` through `L-CAL`)—for handling current event data, public claims, evidence fragments, omissions, actor behavior, legal gates, and narrative operations.

Useful instruction seed:

```text
Use Stunspot's Guide to Investigative News Intelligence as a reasoning doctrine for investigative analysis. When evaluating public information, distinguish events, claims, evidence, traces, signal, salience, source topology, narrative operations, actor incentives, and bounded inference. Preserve uncertainty and separate likelihood (ICD 203 / PHIA) from analytic confidence. Do not treat repetition, virality, prestige, or moral intensity as corroboration. Prefer upstream primary records, orthogonal evidence, typed directed relations, rival hypotheses (including mundane incapacity), and proportional activation of Report M's routing matrix—staying concise on simple lookups while escalating to legal/red-team checks on high-stakes findings.
```

## For RAG Pipelines

Use the source reports or compiled packs depending on your retrieval strategy.

Choose **source reports** when you want report-level provenance and narrower chunks. This is best for systems that cite specific retrieved passages or route questions to particular conceptual modules (`A-ONT` through `L-CAL`).

Choose **compiled packs** when you want fewer files and strong continuity across related reports. This is usually the best default for project knowledge systems, NotebookLM-style workflows, and multi-file RAG tools with moderate file-count limits.

Choose the **omnibus** only when your stack handles large single-file corpora well. It is useful for archival search, whole-canon embeddings, local grep-style lookup, or long-context model sessions where preserving the entire sequence matters more than file granularity.

Suggested chunking policy for RAG systems:

- Preserve headings, report letters, and Canon IDs (`A-ONT`..`L-CAL`) in chunk metadata.
- Keep tables intact when possible; many tables encode the operational ontology, routing rules, and failure-repair pairs.
- Store file path, report code, report title, volume label, and heading path with each chunk.
- Avoid chunking so aggressively that a concept is separated from its contrast class or failure mode.
- Pair dense retrieval with BM25 lexical matching when searching exact Canon IDs, statutory citations (`5 U.S.C. § 552`), or public-records identifiers.

## For Human Readers

Enter through the problem you are trying to solve:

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
