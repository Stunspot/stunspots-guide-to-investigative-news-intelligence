---
type: Reference
title: "B. Signal, Evidence & Confidence Architecture"
description: "Report B builds the epistemic judgment engine atop Report A's reality ontology."
tags:
  - investigative-intelligence
  - osint
  - signal
  - evidence
  - confidence
  - architecture
  - b-jdg
status: stable
generated:
  by: "team:collaborative-dynamics"
  at: "2026-12-22T09:30:00Z"
verified:
  - by: "process:cd-canon-v1.1-reconciliation"
    at: "2026-12-22T09:30:00Z"
sources:
  - id: canon-a-mis
    resource: "/a-reality-models-event-ontology-and-public-reality-mapping.md"
    title: "A. Reality Models, Event Ontology & Public-Reality Mapping"
  - id: zenodo-canon
    resource: "https://doi.org/10.5281/zenodo.21039246"
    title: "Stunspot's Guide to Investigative News Intelligence (Zenodo archive)"
    author: "human:stunspot"
  - id: primary-anchor-bibliography
    resource: "Curated Primary Anchor Bibliography in Report B (11 canonical works)"
    title: "Primary Anchor Bibliography"
x-cd-canon: "Stunspot's Guide to Investigative News Intelligence"
x-cd-canon-version: "1.2"
x-cd-report-code: "B"
x-cd-artifact-id: "B-JDG"
x-cd-volume: "Volume 1. A-C — Foundations of Reality, Signal, and Judgment"
---
# B. Signal, Evidence & Confidence Architecture

## 1. Abstract

Report B builds the **epistemic judgment engine** atop [Report A](./a-reality-models-event-ontology-and-public-reality-mapping.md)'s reality ontology. Where [Report A](./a-reality-models-event-ontology-and-public-reality-mapping.md) separated ground reality from public projection, Report B defines how an investigative system evaluates incoming traces, weighs domain-specific evidence ceilings, verifies independent corroboration, resists circular reporting and prestige bias, tracks claims across their lifecycle, and communicates bounded uncertainty. Anchoring judgment in the **Admiralty 6×6 Source/Information Scale**, **U.S. ODNI ICD 203 Analytic Standards**, **UK PHIA Probability Yardstick**, and **Bayesian likelihood-ratio reasoning**, Report B equips assistants to decide what earns belief, what demands suspension of judgment, and what single missing piece of evidence should be collected next.

---

## 2. Inherited Foundations from Report A

- **Ground vs. Public Projection:** Incoming public reports are mediated emissions, never direct territory contact.
- **Ontological Primitives (`A-ONT`):** *Event*, *Claim*, *Evidence*, *Trace*, *Signal*, *Silence*, and *Confidence* remain strictly separated.
- **Missingness Discipline (`A-MIS`):** Absent traces are tested against non-collection and capacity gaps before being treated as strategic signals.
- **Decoupled Axes:** Epistemic rung, event likelihood, and analytic confidence are tracked independently and never collapsed into a single number or mood.

---

## 3. Foundational Thesis and Governing Question

**Thesis:** Signal is not an intrinsic property of an artifact; it is the diagnostic power of a trace to shift the relative plausibility of competing hypotheses. Trustworthy investigative judgment separates **source reliability** from **claim credibility**, **repetition** from **orthogonal corroboration**, and **event likelihood** from **analytic confidence**—forcing systematic downgrade whenever provenance collapses or expected corroboration fails to materialize.

**Governing Question:** *How diagnostic is this trace relative to rival hypotheses, what standalone confidence ceiling does its evidence class permit, are the corroborating channels genuinely independent, and what exact next piece of evidence would collapse remaining uncertainty?*

---

## 4. Why Signal Is Relational, Not Absolute

A trace does not emit "signal" in a vacuum. Signal is strictly **relational**: it measures how strongly an observation updates the odds between at least two competing hypotheses (`H1` vs. `H2`) or narrows an active Priority Intelligence Requirement (PIR).

Under Bayesian reasoning, an artifact's diagnostic leverage is governed by its **likelihood ratio**—how probable it is to observe that trace if `H1` is true compared to if `H2` is true:

- A viral video of a crowded protest carries high public salience yet near-zero diagnostic leverage if both rival hypotheses predict visible street protests.
- A quiet, authenticated municipal procurement amendment or an off-cycle corporate registry filing may carry near-zero public salience yet collapse the odds between "routine maintenance" and "unannounced remediation."

When hypotheses change, the exact same trace can shift from irrelevant background noise to decisive signal—or from prized clue to useless coincidence. Therefore, volume, prestige, and outrage never determine signal strength; **discriminative power across live hypotheses** does.

---

## 5. The Judgment Stack

To prevent category collapse—such as jumping straight from a famous source's quote to a settled conclusion—every claim traverses a seven-layer **Judgment Stack**:

1. **Trace Layer:** Capture the raw physical, digital, or documentary emission with exact acquisition timestamp and immutable archive hash.
2. **Evidence Layer:** Authenticate the artifact (origin, chain of custody, unaltered metadata/C2PA checks, scope) to determine what proposition it can legitimately test.
3. **Source Layer:** Assess the originating human, sensor, or institution's **proximity**, **track record**, and **incentive exposure** (Admiralty Reliability `A–F`).
4. **Corroboration Layer:** Test whether multiple supporting traces are **structurally, methodologically, and incentive-independent**—explicitly hunting for circular sourcing and single-point upstream dependencies.
5. **Confidence Layer:** Assign **Analytic Confidence** (`Low`, `Moderate`, `High`) based on evidence quality, corroboration depth, and susceptibility to reversal, separately from event **Likelihood**.
6. **Claim Status Layer:** Assign and update the claim's live lifecycle state (`Unverified` through `Corroborated`, `Disputed`, `Degraded`, `Falsified`, or `Indeterminate`).
7. **Inference Layer:** Issue bounded analytical conclusions strictly within the permission boundaries of the Inference Ladder, explicitly documenting assumptions and revision conditions.

---

## 6. Signal Model: Baselines, Deviation, and Noise Taxonomy

Distinguishing diagnostic signal from persuasive noise requires comparing observations against an explicit baseline:

| Concept | Definition & Epistemic Function | Investigative Trap to Avoid |
|---|---|---|
| **Signal** | Verified observation that materially shifts the relative plausibility of competing hypotheses or reveals a meaningful baseline deviation. | Confusing attention volume with diagnostic leverage; forgetting to re-score old traces when hypotheses shift. |
| **Salience** | Public prominence, emotional intensity, or algorithmic spread. | Treating trending velocity as evidence of truth or systemic impact. |
| **Anomaly** | Statistically or structurally unusual deviation from an established historical baseline. | Treating every outlier as causal proof rather than checking random variance or measurement error first. |
| **Coincidence** | Independent traces aligning in time or space without a shared causal mechanism. | Forcing unrelated alignments into narrative conspiracy (apophenia). |
| **Noise** | Background chatter, platform-amplified irrelevance, prestige-laundered repetition, narrative-consistent filler, or flood-the-zone contamination that adds zero diagnostic leverage. | Spending analytic capacity dissecting loud non-diagnostic discourse. |

---

## 7. Evidence Classes, Standalone Ceilings, and Distortion Profiles

Different evidence classes carry hard **standalone confidence ceilings**. No amount of rhetorical polish can raise a low-ceiling trace past its structural limit without independent corroboration.

| Evidence Class | Primary Epistemic Utility | Typical Distortion / Vulnerability | Standalone Confidence Ceiling |
|---|---|---|---|
| **Primary Records & Legal Filings** (SEC EDGAR, PACER court dockets, FOIA releases, property/corporate registries) | Establishes legal state, dates, signatories, and sworn disclosures. | Counsel sanitization, strategic omission outside statutory scope, redactions. | **High** (for formal legal state); **Moderate** (for full ground reality) |
| **Physical & Environmental Measurements** (seismic logs, calibrated sensors, satellite imagery, forensic sampling) | Resistant to PR spin; directly constrains kinetic and physical hypotheses. | Calibration drift, degradation over time, spoofed telemetry (e.g., AIS/GPS), specialist interpretation disputes. | **High** (when calibrated and independently replicated) |
| **Metadata & Digital Forensics** (C2PA manifests, DNS/TLS history, file structure, cryptographic logs) | Establishes technical provenance, edit chains, and infrastructural overlap. | Routine platform stripping of EXIF/C2PA, shared CDN/Cloudflare false positives, forged headers. | **Moderate to High** (when verified against dedicated infrastructure) |
| **Direct Firsthand Observation & Local/Trade Reporting** | Low-abstraction ground detail and immediate operational context. | Narrow vantage point, resource limits, local or industry capture. | **Moderate** |
| **Eyewitness Testimony & Named Interviews** | Captures human sequence, meetings, and contextual intent. | Memory decay, stress distortion, hindsight bias, self-serving framing. | **Low to Moderate** |
| **Leaks & Unauthorized Disclosures** | Reveals internal communications and suppressed operational records. | Cherry-picking, factional timing, incomplete context, forgery/tampering risk. | **Moderate** (until forensically authenticated and anchored externally) |
| **Behavioral & Procurement Patterning** | Signals unannounced strategic shifts via off-cycle actions or spending. | Confirmation bias reading routine operational churn as covert planning. | **Moderate** |
| **Patterned Absence / Strategic Silence** | Points toward legal/reputational exposure via baseline deviation. | Confusing non-collection or news-desert capacity collapse with deliberate concealment. | **Low to Moderate** (diagnostic pointer; never standalone proof) |
| **Platform Chatter & Anonymous Rumor** | Early weak-signal indicator and mapping of narrative diffusion. | Extreme noise, bot amplification, recycled media, circular echo cascades. | **Low** |

---

## 8. Orthogonal Corroboration vs. False Convergence

Corroboration is what lifts an assessment above standalone ceilings—but **repetition is not corroboration**. Genuine corroboration requires testing independence along three axes:

1. **Source Independence:** Do the reports trace back to genuinely distinct originators? Ten outlets rewriting one wire dispatch, one leaked memo, or one anonymous briefing equal **one source**, not ten.
2. **Incentive Independence:** Do the agreeing actors face different legal, financial, or political payoffs? Synchronized confirmation from aligned allies with shared liability exposure is expected coordination, not independent validation.
3. **Methodological Orthogonality:** Do traces arrive through structurally different collection mechanisms with no common point of manipulation? Pairing local resident testimony (human/observational) with municipal water-chemistry testing (physical/scientific) and emergency chemical-remediation contracts (financial/documentary) yields genuine orthogonal convergence.

**The Single-Node Removal Test:** Trace the provenance tree of every supporting artifact. If removing one upstream person, document, or database causes the apparent consensus to collapse, mark the cluster as **Single-Source / Dependent** and ruthlessly cap confidence regardless of how many prestige outlets repeated it.

---

## 9. Confidence Architecture: Admiralty Scale, Likelihood Yardsticks, and Analytic Confidence

To eliminate category collapse between source trust, claim support, and probabilistic inference, INI enforces three separate assessment scales:

### 1. Source Reliability & Information Credibility (NATO AJP-2.1 [STANAG 2191] / Historical STANAG 2511 Admiralty 6×6)

| Source Reliability | Meaning | Information Credibility | Meaning |
|---|---|---|---|
| **A** | Completely reliable | **1** | Confirmed by other independent sources |
| **B** | Usually reliable | **2** | Probably true |
| **C** | Fairly reliable | **3** | Possibly true |
| **D** | Not usually reliable | **4** | Doubtful |
| **E** | Unreliable | **5** | Improbable |
| **F** | Reliability cannot be judged | **6** | Truth cannot be judged |

*Operational Rule:* A Source Rating of `A` or `B` never automatically grants an Information Rating of `1`. Even an `A`-rated institution can issue a `4` (Doubtful) or `6` (Unverified) claim when speaking outside direct access or under liability pressure.

### 2. Event Likelihood (ODNI ICD 203 vs. UK PHIA Yardstick)

Standardized Words of Estimative Probability (Kent, 1964) eliminate vague rhetorical modifiers ("might," "could," "some suggest") without inventing fake decimal precision:

| Probability Range | U.S. ODNI ICD 203 (2022) | UK PHIA Yardstick |
|---|---|---|
| **95–99% / ≈95%–<100%** | Almost certain | Almost certain |
| **80–95% / 80–90%** | Very likely | Highly likely |
| **55–80% / 55–75%** | Likely | Likely or probable |
| **45–55% / 40–<50%** | Roughly even chance | Realistic possibility |
| **20–45% / 25–35%** | Unlikely | Unlikely |
| **5–20% / 10–20%** | Very unlikely | Highly unlikely |
| **1–5% / <5%** | Almost no chance | Remote chance |

*(Specify which yardstick an investigation adopts—ICD 203 or PHIA—and remain consistent throughout the dossier.)*

### 3. Analytic Confidence (ICD 203 Three-Tier Standard)

Analytic Confidence evaluates **the evidentiary foundation**, completely independent of event likelihood:

- **High Confidence:** Judgments grounded in high-quality, orthogonally corroborated primary evidence from independent sources; low susceptibility to reversal by a single new artifact.
- **Moderate Confidence:** Credibly sourced and plausible evidence, but with gaps, partial dependence, indirect links, or unresolved counter-evidence that could shift the judgment.
- **Low Confidence:** Fragmentary, single-source, contested, stale, or potentially manipulated evidence; high risk of material revision.

---

## 10. Claim Status Lifecycle and Disconfirmation Discipline

Claims move dynamically across eight operational states rather than sitting in a static true/false binary:

| Claim Status | Evidentiary Condition | System Action & Permission |
|---|---|---|
| **Unverified** | Newly logged assertion with zero independent trace support. | Quarantine; route for initial verification; barred as inference premise. |
| **Weakly Supported** | Backed by a single source or low-ceiling trace (e.g., unauthenticated leak or rumor). | May motivate monitoring or collection; barred from publication as fact. |
| **Supported** | Backed by moderate-ceiling evidence or two reliable sources with independent access. | Eligible for cautious, explicitly scoped inference and deeper thread expansion. |
| **Corroborated** | Verified by orthogonal, structurally independent evidence classes passing provenance audit. | Load-bearing node eligible for publication dossiers (subject to legal/editorial gates). |
| **Disputed** | High-ceiling contradictory artifacts directly conflict with the claim. | Route to Contradiction Log; name the exact Null Node needed to resolve conflict. |
| **Degraded** | Underlying source exposed as circular/compromised, or expected corroboration fails to arrive within maturation window. | Trigger cascading downgrade of all downstream inferences citing this claim. |
| **Falsified** | Definitive high-ceiling physical, forensic, or documentary proof refutes the claim. | Archive as disproven (retain for adversarial-shaping and resurfacing tracking). |
| **Indeterminate** | Terminal access barriers or destroyed evidence create irreducible uncertainty. | Cap confidence explicitly; halt wasteful low-yield collection. |

### Disconfirmation and Downgrade Triggers

Confirmation bias is defeated by pre-committed downgrade rules:

1. **Contrary High-Ceiling Traces:** Calibrated physical data or sworn primary filings outrank anonymous secondary quotes.
2. **Failed Predictions:** If a hypothesis predicts a mandatory downstream filing, remediation, or market shift that fails to occur on schedule, lower likelihood immediately.
3. **Absent Lagging Confirmation:** When months pass after an explosive reactive rumor with zero corroborating court, regulatory, or forensic records, downgrade aggressively.
4. **Source Collapse:** Exposing an upstream source as circular or fabricated forces immediate re-scoring of every dependent node while preserving full audit lineage.

---

## 11. Uncertainty Typology and Collection Priority (PIRs)

Uncertainty is classified by cause so collection targets the **uncertainty-collapsing node**—the single missing artifact that most cleanly separates rival hypotheses:

| Uncertainty Type | Diagnostic Cause | Next-Evidence-Needed (PIR) Strategy |
|---|---|---|
| **Sparse Evidence** | Early temporal stage or unsearched primary registries. | Query upstream records (EDGAR, PACER, FOIA, local dockets) and set maturation window. |
| **Contradictory Evidence** | Credible sources emit incompatible claims or data. | Run Analysis of Competing Hypotheses (ACH); hunt for the trace that *cannot exist* under Hypothesis A. |
| **Low-Independence (Echo)** | High volume collapsing onto one upstream origin. | Bypass discourse entirely; seek orthogonal physical, financial, or technical telemetry. |
| **Adversarial Contamination** | Flood-the-zone noise or synthetic media obscuring ground reality. | Quarantine discourse nodes; anchor strictly to authenticated documents and physical forensics. |
| **Ambiguous Missingness** | Expected traces absent without clear cause. | Test capacity/collection gaps first (`A-MIS`); target perimeter exhaust (procurement, logistics, filings) if strategic opacity holds. |

---

## 12. Worked Micro-Cases

### Case 1: False Convergence in an Information Laundromat

- **Scenario:** Four online news sites, two policy blogs, and several prominent commentators simultaneously report an explosive allegation about a covert financial transfer.
- **Judgment Stack Audit:** Provenance tracing shows all four sites copied one unverified anonymous post; the blogs cited the sites; commentators cited the blogs.
- **Assessment:** Source independence = zero. Admiralty rating `F6`; Claim Status locked at `Weakly Supported`; Analytic Confidence = `Low`; PIR issued for primary corporate registry or banking-enforcement records.

### Case 2: Orthogonal Convergence Overcoming Early Noise

- **Scenario:** Anonymous local forum posts claim an unannounced chemical release at a rural manufacturing plant.
- **Judgment Stack Audit:** Initially quarantined as `Unverified` (`F6`). Within 72 hours, state environmental procurement logs show an emergency hazmat vendor contract tied to the site (Documentary/Financial), and public satellite thermal/imagery passes show abnormal flare/containment activity (Physical).
- **Assessment:** Three methodologically orthogonal classes converge. Claim Status upgrades to `Supported` / `Corroborated` (for an unacknowledged site incident); Analytic Confidence rises from `Low` to `Moderate` (pending laboratory sampling to determine exact toxicity).

### Case 3: Prestige Bias Defeated by Primary Filings

- **Scenario:** A prestigious national outlet runs a front-page story sourced to unnamed insiders claiming a public utility is secretly abandoning its grid-modernization capex program.
- **Judgment Stack Audit:** Source reliability of the outlet (`B`) is separated from claim credibility (`3`, anonymous single-channel sourcing). Inspecting subsequent sworn SEC `10-K`/`10-Q` filings, state public-utility commission capital-expenditure dockets, and signed substation engineering contracts shows expanding binding commitments.
- **Assessment:** High-ceiling documentary records defeat anonymous prestige testimony. Claim Status shifts to `Disputed` / `Degraded`, flagging the anonymous leak as a likely factional or market-moving reality projection.

---

## 13. Failure Modes and Repair Moves

| Failure Mode | Mechanism | LLM / RAG Manifestation | INI Repair Move |
|---|---|---|---|
| **Source/Claim Category Collapse (Prestige Bias)** | Treating outlet fame or institutional rank as proof of a specific claim. | Writing *"According to [Major Outlet], X is true"* while ignoring anonymous single-source dependence. | Score Source Reliability (`A–F`) and Information Credibility (`1–6`) separately (`B-JDG`). |
| **False Convergence** | Counting echoic rewrites as independent confirmation. | Treating 12 retrieved RAG articles citing the same press release as "widespread corroboration." | Run the Single-Node Removal Test; count unique upstream origins and orthogonal methods, never article count. |
| **Likelihood/Confidence Collapse** | Merging probability with evidentiary robustness. | Reporting *"Moderate likelihood (Moderate confidence)"* interchangeably or inventing `"87.3% certain"`. | Separate ICD 203 / PHIA Likelihood from `Low/Moderate/High` Analytic Confidence. |
| **Confidence Ratcheting (No Downgrade)** | Updating upward on confirming hits while ignoring failed predictions or source retractions. | Retaining early claims in a dossier after an upstream document is invalidated. | Enforce Claim Status Lifecycle (`B-CLS`) with cascading downstream downgrade. |
| **Null-Signal Over-Extraction** | Forcing diagnostic meaning out of non-discriminative noise. | Treating an observation predicted equally by both `H1` and `H2` as proof of `H1`. | Require explicit likelihood-ratio discrimination: ask *"Would we still see this if the rival hypothesis were true?"* |

---

## 14. Assistant Imitation Patterns

### Pattern 1: Breaking False Convergence in RAG Retrieval

- **Naive:** *"Multiple sources confirm that Vendor Z's software caused the outage—six retrieved articles across tech blogs and trade newsletters report the same root cause."*
- **INI-Disciplined:** *"Six retrieved articles report Vendor Z's software as the cause, but provenance tracing shows all six paraphrase a single unverified forum post by an unnamed employee (zero independent corroboration; Admiralty `F6`). Claim status remains `Weakly Supported` with `Low` Analytic Confidence. To resolve uncertainty (PIR), check Vendor Z's post-incident engineering advisory, independent cloud status telemetry, or BGP/DNS outage logs."*

### Pattern 2: Decoupling Likelihood from Analytic Confidence

- **Naive:** *"There is a 70% confidence that the merger will be blocked."*
- **INI-Disciplined:** *"Based on preliminary antitrust filings and agency precedent, a regulatory challenge is **Likely** (ICD 203: 55–80%), held at **Moderate Analytic Confidence** because internal agency review memos and the merging parties' proposed divestiture remedies are not yet public. Confirmation of a formal second request or proposed consent decree would shift confidence to High."*

---

## 15. RAG-Ready Artifacts

### Judgment Stack & Admiralty/ICD-203 Assessment Record (`B-JDG`)

| Field | Format / Allowed Values | Example |
|---|---|---|
| `claim_id` | Stable ID linking to `A-ONT` | `CLM-2026-041` |
| `proposition` | Normalized testable claim (polarity, scope, date intact) | *"Plant B experienced an unannounced chemical containment incident between 2026-04-02 and 2026-04-04."* |
| `evidence_classes` | List of distinct classes present | `local_testimony`, `procurement_record`, `satellite_imagery` |
| `admiralty_rating` | `[A–F][1–6]` per primary source | `Source_1: F6; State_Procurement_Portal: A1; Sentinel_Imagery: B2` |
| `orthogonality_check` | `independent_orthogonal` \| `independent_same_method` \| `dependent_circular` | `independent_orthogonal (3 classes, zero shared origin)` |
| `likelihood_band` | ICD 203 or PHIA standard label (specify scale) | `Very Likely (ICD 203: 80–95%)` |
| `analytic_confidence` | `Low` \| `Moderate` \| `High` + rationale | `Moderate (physical sampling lab results still pending)` |
| `next_evidence_pir` | Exact missing artifact that collapses uncertainty | *"State EPA water-chemistry lab report for downstream monitoring station #14."* |

### Claim Status Lifecycle & Downgrade Log (`B-CLS`)

Standardized state-transition record for auditable belief revision:

- **Confidence-Scoped Inference Line:** `[Assessment]` is **`[Likelihood Band]`** (Analytic Confidence: **`[Low/Moderate/High]`**), grounded in `[Primary Evidence Class]` and orthogonally corroborated by `[Independent Evidence Class]`, noting `[Key Contradiction or Gap]`.
- **Claim-Status Update Line:** `Claim [ID]` shifted from **`[Prior Status]`** to **`[New Status]`** on `[ISO Date]`, triggered by `[Specific Artifact / Disconfirmation Event]`.
- **Contradiction Summary Line:** Divergence exists between `[Source/Model A]` and `[Source/Model B]`; vector analysis indicates conflict is driven by `[Access / Incentive / Time Window / Methodology]`.
- **Next-Evidence-Needed (PIR) Line:** To raise Analytic Confidence from `[Current]` to `[Target]` (or falsify `[Hypothesis]`), collect `[Specific Missing Artifact / Null Node]` via `[Independent Methodology]`.

---

## 16. Boundary Discipline: What Report B Owns vs. Later Reports

Report B owns **individual and multi-trace evidentiary judgment** (diagnosticity, standalone ceilings, orthogonality, Admiralty/ICD-203/PHIA calibration, and claim lifecycle updates). It hands directly into **[Report C](./c-information-ecosystems-source-topologies-and-platform-behavior.md)**, which maps the **macroscopic transmission network** through which claims travel, mutate, and get laundered—explaining *why* provenance trees collapse into single upstream origins across platforms and media tiers.

---

## 17. Source Conflict and Debate Map

- **Formal Numerical Bayesianism vs. Verbal Probability Yardsticks:** Strict Bayesian superforecasting (Tetlock & Gardner, 2015) demonstrates superior calibration when numerical probabilities are scored via Brier scores on repeatable events; IC practitioners (Kent, 1964; ODNI ICD 203) note that point percentages invite false precision when qualitative evidence cannot support fine-grained priors. **INI Integration:** Use structured verbal bands mapped to explicit probability ranges (ICD 203 / PHIA) for qualitative investigative synthesis, and reserve exact numerical likelihood models for domains with calibrated empirical base rates.
- **Journalistic "Two-Source Rule" vs. Methodological Orthogonality:** Traditional newsroom rules often treat "two independent human sources" as sufficient for publication; intelligence postmortems show two human sources frequently share sub-sources, institutional incentives, or identical framing. **INI Integration:** Require **provenance-audited independence**—and whenever possible, **methodological orthogonality** (combining documents, physical traces, or technical telemetry with human accounts).

---

## 18. Doctrine Capsule

1. Signal is relational to live rival hypotheses—never a static property of loudness, novelty, or outlet fame.
2. Score **Source Reliability (`A–F`)** separately from **Information Credibility (`1–6`)**; prestige never inflates weak evidence.
3. Enforce standalone confidence ceilings by evidence class; no rhetorical polish upgrades an anonymous rumor past `Low`.
4. Test corroboration via the **Single-Node Removal Test**; count unique upstream origins and orthogonal methods, not article volume.
5. Keep **Event Likelihood** (ICD 203 / PHIA) strictly decoupled from **Analytic Confidence** (`Low`/`Moderate`/`High`).
6. Track claims through an auditable lifecycle (`B-CLS`) with automatic cascading downgrades when upstream sources collapse.
7. Classify uncertainty by cause so every Priority Intelligence Requirement targets the single most discriminative missing artifact.
8. Preserve disproven claims in archival custody rather than deleting them, enabling detection of later archival resurfacing.

---

## 19. What Report B Gives the Canon

Report B supplies the **Judgment Stack** and **Confidence Architecture** (`B-JDG` + `B-CLS`). It gives models and analysts an executable protocol to separate signal from noise, expose circular reporting, express calibrated uncertainty without fake precision, and direct collection toward uncertainty-collapsing evidence.

---

## Primary Anchor Bibliography

- Heuer, R. J., Jr. (1999). *Psychology of Intelligence Analysis*. Center for the Study of Intelligence, Central Intelligence Agency.
- Kent, S. (1964). "Words of Estimative Probability." *Studies in Intelligence*, 8(4), 49–65.
- Office of the Director of National Intelligence (ODNI) (2022). *Intelligence Community Directive 203 (ICD 203): Analytic Standards*. Office of the Director of National Intelligence.
- Cabinet Office, United Kingdom (2018). *Professional Head of Intelligence Assessment (PHIA) Probability Yardstick*. UK Government Cabinet Office.
- North Atlantic Treaty Organization (NATO) (2016). *Allied Joint Doctrine for Intelligence Procedures (AJP-2.1, Edition B / STANAG 2191)*. NATO Standardization Office.
- North Atlantic Treaty Organization (NATO) (2003). *Intelligence Reports (STANAG 2511, Edition 1; withdrawn 2013)*. NATO Standardization Agency.
- United States Department of the Army (2020). *ATP 2-33.4: Intelligence Analysis*. Headquarters, Department of the Army.
- U.S. Government (2009). *A Tradecraft Primer: Structured Analytic Techniques for Improving Intelligence Analysis*. Central Intelligence Agency.
- Tetlock, P. E., & Gardner, D. (2015). *Superforecasting: The Art and Science of Prediction*. Crown.
- Silverman, C. (Ed.) (2014). *Verification Handbook: An Ultimate Guideline on Digital Age Sourcing for Emergency Coverage*. European Journalism Centre.
- Coalition for Content Provenance and Authenticity (C2PA) (2024). *Content Credentials: C2PA Technical Specification (v2.1)*. Joint Development Foundation.
