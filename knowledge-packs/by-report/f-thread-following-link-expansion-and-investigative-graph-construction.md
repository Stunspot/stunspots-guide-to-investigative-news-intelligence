---
type: Reference
title: "F. Thread Following, Link Expansion, and Investigative Graph Construction"
description: "Report F establishes the structural-pursuit and investigative-graph layer of Volume 2."
tags:
  - investigative-intelligence
  - osint
  - thread
  - following
  - link
  - expansion
  - f-edg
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
  - id: canon-b-jdg
    resource: "/b-signal-evidence-and-confidence-architecture.md"
    title: "B. Signal, Evidence & Confidence Architecture"
  - id: canon-c-lnd
    resource: "/c-information-ecosystems-source-topologies-and-platform-behavior.md"
    title: "C. Information Ecosystems, Source Topologies & Platform Behavior"
  - id: canon-d-kil
    resource: "/d-topic-discovery-weak-signal-detection-and-story-emergence.md"
    title: "D. Topic Discovery, Weak-Signal Detection & Story Emergence"
  - id: canon-e-div
    resource: "/e-narrative-divergence-coverage-gaps-and-missingness-analysis.md"
    title: "E. Narrative Divergence, Coverage Gaps & Missingness Analysis"
  - id: zenodo-canon
    resource: "https://doi.org/10.5281/zenodo.21039246"
    title: "Stunspot's Guide to Investigative News Intelligence (Zenodo archive)"
    author: "human:stunspot"
  - id: primary-anchor-bibliography
    resource: "Curated Primary Anchor Bibliography in Report F (10 canonical works)"
    title: "Primary Anchor Bibliography"
x-cd-canon: "Stunspot's Guide to Investigative News Intelligence"
x-cd-canon-version: "1.2"
x-cd-report-code: "F"
x-cd-artifact-id: "F-EDG"
x-cd-volume: "Volume 2. D-G — Discovery and Thread Expansion Domains"
---
# F. Thread Following, Link Expansion, and Investigative Graph Construction

## 1. Abstract

Report F establishes the **structural-pursuit and investigative-graph layer** of Volume 2. An isolated filing, leak, or news article is never the complete investigative object; it is an **entrypoint node** opening onto a hidden network of legal entities, assets, intermediaries, document families, timelines, and recurring mechanisms. Rejecting keyword similarity and untyped "red-string" adjacency theater, Report F defines six high-yield **Expansion Operators**, anchors document pursuit in real-world public-records and corporate-registry ecosystems (**FOIA 5 U.S.C. § 552**, **SEC EDGAR**, **PACER/RECAP**, **FollowTheMoney**), enforces **typed directional edges** and **epistemic edge statuses**, installs a strict **Entity-Resolution Merge Gate** preventing shared-CDN/name-collision conflation, and governs graph sprawl through **explanatory-compression stopping logic**.

---

## 2. Inherited Foundations from Reports A–E

- **From [Report A](./a-reality-models-event-ontology-and-public-reality-mapping.md) (`A-ONT`):** Ground entities, informational documents, technical traces, and narrative frames occupy distinct graph layers.
- **From [Report B](./b-signal-evidence-and-confidence-architecture.md) (`B-JDG`, `B-CLS`):** Every relationship added to a graph carries its own provenance, confidence ceiling, and lifecycle status; hypothesized links never masquerade as documented proof.
- **From [Report C](./c-information-ecosystems-source-topologies-and-platform-behavior.md) (`C-TOP`, `C-LND`):** Shared multi-tenant hosting/CDNs and syndicated rewrites create false network proximity and must pass false-positive gates.
- **From Reports D & E (`D-EMR`, `E-DIV`, `E-GAP`):** Pursuit begins from validated Candidate Leads, coverage asymmetries, or high-baseline absences—not random browsing.

---

## 3. Foundational Thesis and Governing Question

**Thesis:** Disciplined thread following moves from strings to typed, directional, provenance-bearing things. Graph expansion earns its cost only while each new hop produces **explanatory compression**—resolving ownership, exposing intermediaries, linking primary document families, or collapsing uncertainty across rival models. Untyped associations, guilt-by-adjacency, and careless automatic entity merges corrupt an investigation faster than missing data.

**Governing Question:** *Which high-yield next hop from this entrypoint most compresses uncertainty, what exact typed directional relationship and epistemic status does the evidence support, does any proposed entity merge pass strict identity verification, and when should a branch park or close?*

---

## 4. Entrypoint Typology and Next-Hop Yield Prioritization

Every investigation begins at an **entrypoint node**, whose class determines the highest-yield extraction targets:

| Entrypoint Class | Primary Extraction Targets | Highest-Yield Next Hop |
|---|---|---|
| **Documentary Entrypoint** (court filing, SEC 10-K, permit, contract) | Exact legal entity names, registration IDs, registered agents, addresses, signatories, docket numbers, referenced exhibits. | Parent/subsidiary ownership trees, beneficial-ownership registries, sibling docket exhibits, recurring counterparties. |
| **Technical Trace Entrypoint** (domain, dedicated tag, wallet, telemetry anomaly) | Dedicated operator analytics/ad IDs, private nameservers, historical DNS/WHOIS/RDAP records, blockchain cluster addresses. | Non-shared infrastructure overlaps, registrar/billing links, domain registration timelines. |
| **Narrative Entrypoint** (local report, trade article, whistleblower quote) | Stripped empirical nouns/verbs (dates, locations, agency names, contract amounts, named officials). | Upstream primary filings (`C-TOP`), FOIA/public-records requests, lagging administrative dockets. |
| **Absence Entrypoint** (`E-GAP` missing permit, missing audit, strategic silence) | Statutory filing obligations, oversight agencies, NDAs/injunctions, adjacent vendor records. | Regulatory enforcement logs, perimeter procurement/subcontractor filings, oversight committee records. |

**Next-Hop Yield Rule (Avoid Hub Sprawl):** Never expand symmetrically across ubiquitous super-hubs (e.g., a global megabank, a nationwide payroll processor, or Cloudflare DNS) that connect millions of unrelated entities. Prioritize **low-degree, high-specificity intermediaries**—a boutique registered agent, a niche offshore trust administrator, a repeat single-source contractor, or a specialized lobbying firm—whose narrow client topology carries real structural signal.

---

## 5. Six High-Yield Expansion Operators & Public-Records Substrate

Investigations deepen through six repeatable **Expansion Operators**, grounded in primary public-records systems (Houston, Horvit & IRE, 2020; OCCRP `FollowTheMoney` data model):

| Expansion Operator | Operational Execution | Concrete Primary-Record Targets |
|---|---|---|
| **1. Document Family Expansion** | Traverse vertically from a single visible artifact to its parent, child, and sibling records (brief → exhibits → depositions; email → attachments → prior drafts; press release → underlying order). | **PACER / RECAP** federal court dockets & exhibits; state court portals; agency rulemaking dockets (`Regulations.gov`); **FOIA (5 U.S.C. § 552)** requests & administrative appeals. |
| **2. Entity & Asset Expansion** | Trace physical, financial, and intangible assets held by or transferred through an actor—assets leave immutable legal registries even behind shell layers. | **SEC EDGAR** (`10-K`, `10-Q`, `8-K`, `DEF 14A`, `Schedule 13D/13G`, `Form 4`); county land/deed/lien registries; FAA/maritime registries; patent & trademark assignments. |
| **3. Intermediary & Proxy Expansion** | Pivot from insulated principals to repeat enablers: registered agents, nominee directors, law firms, auditors, PR contractors, and lobbyists. | **FARA** (Foreign Agents Registration Act) & **LDA** lobbying disclosures; **IRS Form 990** (nonprofits/Schedule O & J); **USASpending.gov / SAM.gov** federal contracts & sub-awards. |
| **4. Jurisdictional & Cross-Border Expansion** | Follow corporate registrations, beneficial ownership, and regulatory filings across state and national borders. | **UK Companies House** (Persons with Significant Control / PSC); **OpenCorporates**; **ICIJ Offshore Leaks Database**; **OCCRP Aleph**; EU/national gazettes & sanctions lists (OFAC/EU/UN). |
| **5. Timeline & Sequence Expansion** | Walk backward to pre-event infrastructure creation (shell incorporation, domain registration, off-cycle executive sales) and forward to delayed settlements, audits, and appellate rulings. | Incorporation timestamps, SEC Form 4 insider trade dates, municipal permit chronology, Inspector General release archives. |
| **6. Mechanism & Policy-Echo Expansion** | Stop following only named individuals and search for the **exact structural tactic** (identical procurement carve-out, verbatim model legislation, recurring risk-transfer clause, or shared vendor boilerplate). | Multi-state legislative trackers, procurement RFP archives, court-docket boilerplate comparisons—gated strictly on Tier-1 structural overlap, never mere thematic resemblance. |

### U.S. FOIA Mechanics for Documentary Pursuit (5 U.S.C. § 552)

When primary federal records are not proactively posted, investigators use the **Freedom of Information Act (5 U.S.C. § 552)**:

- **Statutory Timeline:** Agencies have **20 working days** to make an initial determination (extendable by 10 working days for "unusual circumstances," though complex requests often face longer administrative backlogs unless expedited processing is granted for compelling urgency).
- **Nine Statutory Exemptions:** `(b)(1)` classified national defense/foreign policy; `(b)(2)` internal agency personnel rules/practices; `(b)(3)` exempted by another federal statute; `(b)(4)` trade secrets and privileged/confidential commercial or financial information; `(b)(5)` inter/intra-agency privileged memos (deliberative process, attorney-client, work product—with a 25-year statutory sunset on deliberative-process withholding added by the FOIA Improvement Act of 2016); `(b)(6)` personnel/medical/privacy files; `(b)(7)` law-enforcement records (sub-exemptions `7(A)`–`7(F)`); `(b)(8)` financial-institution supervision reports; `(b)(9)` geological/geophysical well data.
- **Appeals & *Vaughn* Index:** Narrow, precisely scoped requests referencing specific record series, custodians, and date ranges dramatically reduce delay and fees; when withholdings look overbroad, administrative appeals and litigation can compel a ***Vaughn* index** (*Vaughn v. Rosen*, 484 F.2d 820 (D.C. Cir. 1973)) itemizing withheld pages and matching each to its claimed exemption.

---

## 6. Typed Relations, Directional Asymmetry, and Edge Status

Untyped, bidirectional edges (`A --linked_to-- B`) destroy investigative logic and manufacture guilt by association. Every edge in an INI graph must carry three explicit properties:

### 1. Six Non-Overlapping Relation Classes

- **Identity & Equivalence:** `is_alias_of`, `registered_as`, `merged_verified_entity`
- **Ownership & Control:** `owns_majority_stake_in`, `beneficial_owner_of`, `controls_board_of`, `parent_of`
- **Transactional & Financial:** `transferred_funds_to`, `awarded_contract_to`, `donated_to`, `guaranteed_debt_of`
- **Institutional & Legal:** `regulates`, `lobbies`, `filed_suit_against`, `audited_by`, `sanctioned_by`
- **Kinship & Operational Association:** `immediate_family_of`, `employed_by`, `represented_by_counsel`
- **Temporal & Evidentiary:** `precedes`, `supersedes`, `corroborates`, `contradicts`

### 2. Directional Asymmetry

Power, funding, legal authority, and dependency rarely run symmetrically:

- `Parent_Co --(controls)--> Subsidiary` is structurally opposite to `Subsidiary --(remits_revenue_to)--> Parent_Co`.
- `Agency --(regulates)--> Firm` is distinct from `Firm --(lobbies)--> Agency`.
- `Buyer --(accounts_for_80%_revenue_of)--> Subcontractor` exposes asymmetric vulnerability that an undirected "partner" edge completely hides.

### 3. Epistemic Edge Status

| Edge Status | Evidentiary Standard | Downstream Rule |
|---|---|---|
| **Documented / Verified** | Proven by authenticated primary filing, signed contract, sworn record, or verified non-shared technical proof. | Load-bearing; eligible for causal paths and publication dossiers. |
| **Strongly Inferred** | Supported by multiple orthogonal indirect traces passing `C-LND` independence audit. | Active with explicit Likelihood band + Analytic Confidence; cannot be written as an unhedged legal fact. |
| **Hypothesized / Weakly Inferred** | Working link explaining an anomaly or absence, backed by circumstantial or single-source clues. | Visually and computationally quarantined; barred from driving automatic alerts or factual assertions. |
| **Disputed** | Supported by some traces while directly contradicted by credible filings or counter-evidence. | Linked directly to a Contradiction Log naming the resolving Null Node. |
| **Superseded / Decayed** | Formerly active relation invalidated by new filings, legal dissolution, or expired maturation window. | Deactivated for live reasoning; preserved in history to prevent back-dating and repeated dead ends. |

---

## 7. Entity Resolution and the Identity-Merge Gate

Adversaries obfuscate control using shell layers, nominee directors, phonetic transliteration variants, and rotating infrastructure. Conversely, reckless merging causes **Entity Conflation**—falsely fusing innocent people or unrelated companies with similar names or shared hosting into a single suspect node.

### Strict Two-Tier Entity-Resolution Merge Gate

1. **Auto-Merge Permitted ONLY on Verified Unique Identifiers:** Matching national corporate registration number + jurisdiction, Legal Entity Identifier (LEI), tax EIN/TIN, verified beneficial-ownership filing, authenticated government/court ID, or verified operator-unique self-owned cryptographic/publisher credentials corroborated by non-shared infrastructure.
2. **Soft Indicators = Investigative Leads ONLY (NEVER Auto-Merge):** Shared IP addresses, shared Cloudflare/CDN TLS/SAN certificates, shared commercial street addresses (mass registered-agent offices in Delaware, Wyoming, London, or Nevis host thousands of unrelated companies!), matching personal names without DOB/middle-name/address confirmation, or concurrent BGP/timing anomalies. Log these as `Hypothesized` candidate links (`potential_match_pending_review`), never merged entity nodes.

---

## 8. Null Results, Stopping Logic, and Branch Lifecycles

Every graph can expand infinitely via six degrees of separation; an investigation stops via **Explanatory Compression**.

- **Continue Expanding** only when new hops tighten the causal model, resolve a contradiction, expose a central controller/intermediary, or anchor a weak claim in a primary document family.
- **Stop / Park** when new hops add only low-yield adjacency, redundant commentary, or hub sprawl—or hit a terminal access barrier (sealed offshore registry, classified file, encrypted comms).
- **Interpret Null Trails Honestly:** Before treating an empty search as strategic concealment, verify (a) query syntax and transliteration variants, (b) whether the target jurisdiction digitizes or publicly indexes that record class (*capacity-limited absence*), and (c) whether statutory obligations actually required the record to exist (*informative absence*).

### Branch Lifecycle States

1. **Active Pursuit:** Consistently yielding orthogonal traces and explanatory compression.
2. **Parked:** Blocked by access barrier or pending FOIA/court docket; tagged with explicit PIR reactivation tripwire.
3. **Stale / Superseded:** Maturation window expired or refuted by higher-ceiling evidence.
4. **Closed & Archived:** Preserved in graph memory (never deleted) to prevent duplicate dead-end work.

---

## 9. Failure Modes and Repair Moves

| Failure Mode | Mechanism | LLM / RAG Manifestation | INI Repair Move |
|---|---|---|---|
| **Adjacency Theater (Red-String Board)** | Adding untyped links to famous names or adjacent topics without causal or control meaning. | Generating dense entity webs claiming two people are "connected" because both attended a 2,000-person conference. | Require typed relation class, directionality, and explanatory-compression yield for every hop (`F-EDG`). |
| **Association Laundering** | Treating `A → B → C` as proof that `A` controls or shares guilt with `C`. | Implicating a peripheral vendor or board observer in misconduct committed by an unrelated entity two hops away. | Audit edge type, direction, and actual control/transactional evidence at every single hop. |
| **Reckless Entity Conflation** | Merging distinct entities on shared registered-agent addresses, shared Cloudflare SSL/IPs, or identical personal names. | Combining two different "John Smiths" or two unrelated Delaware LLCs at 1209 Orange St. into one suspect. | Enforce the **Two-Tier Entity-Resolution Merge Gate** (`F-EDG`); ban auto-merges on shared hosting or mass registered agents. |
| **Unresolved-Edge Laundering** | Promoting a `Hypothesized` edge into a load-bearing premise in hop 2 and hop 3. | Chaining three speculative links together and presenting the endpoint as verified fact. | Propagate lowest-rung epistemic status across multi-hop chains; forbid causal certainty over hypothesized edges. |
| **Keyword / Similarity Drift** | Linking cases purely via shared words rather than shared actors, vendors, or contracts. | Treating two unrelated infrastructure incidents as one coordinated plot based on vocabulary overlap. | Require verified actor, asset, vendor, or structural boilerplate overlap for cross-case linkage. |

---

## 10. Assistant Imitation Patterns

### Pattern 1: Refusing a False Entity Merge on Shared Registered-Agent / CDN Data

- **Naive:** *"Apex Holdings LLC and Meridian Logistics LLC share both the same Wilmington, Delaware street address and the same Cloudflare IP subnet, confirming they are part of the same shell network."*
- **INI-Disciplined:** *"Neither indicator authorizes merging these entities (`F-EDG` Merge Gate): the Wilmington street address belongs to a mass commercial registered agent serving thousands of unrelated corporations, and the IP subnet belongs to Cloudflare's shared CDN proxy. Keep them as separate nodes (`Hypothesized` match = unverified). High-yield next hops (`F-EXP`): pull state annual reports for officer/manager names, inspect UCC lien filings, search court dockets via PACER/RECAP, and check whether signatory or bank/property records overlap."*

### Pattern 2: High-Yield Document Family Expansion

- **Naive:** *"Let's search more news articles about Company Y's settlement to see who was responsible."*
- **INI-Disciplined:** *"News rewrites add zero new evidentiary depth. Execute **Document Family Expansion (`F-EXP`)**: pull the federal civil docket via PACER/RECAP to retrieve the original complaint, unsealed summary-judgment exhibits, corporate disclosure statement (FRCP Rule 7.1), and consent decree; cross-reference named officers against SEC Form 4/DEF 14A filings and submit a narrowly scoped FOIA request (5 U.S.C. § 552) for underlying agency inspection notices."*

---

## 11. RAG-Ready Artifacts

### Entrypoint Extraction & Next-Hop Yield Record (`F-EXP`)

| Field | Format / Allowed Values | Operational Purpose |
|---|---|---|
| `entrypoint_id_and_class` | Node ID + `documentary` \| `trace` \| `narrative` \| `absence` | Anchors pursuit in verified artifact |
| `extracted_entities_and_ids` | Legal names + exact registry numbers/docket IDs/dates | Moves from strings to verifiable things |
| `selected_operator` | `document_family` \| `entity_asset` \| `intermediary_proxy` \| `jurisdictional` \| `timeline` \| `mechanism_echo` | Keeps pursuit systematic and non-random |
| `next_hop_target` | Exact registry, filing, or low-degree intermediary to query next | Avoids super-hub sprawl |
| `yield_and_stop_rule` | Expected uncertainty collapse + stopping/parking condition | Enforces explanatory compression |

### Typed Directed Edge & Entity Resolution Record (`F-EDG`)

| Field | Format / Allowed Values | Operational Purpose |
|---|---|---|
| `directed_triple` | `[Source_Node] --(relation_type)--> [Target_Node]` | Locks semantic class and asymmetric direction |
| `relation_class` | `identity` \| `ownership_control` \| `transactional` \| `institutional_legal` \| `kinship_association` \| `temporal_evidentiary` | Eliminates vague untyped links |
| `edge_status` | `documented` \| `strongly_inferred` \| `hypothesized` \| `disputed` \| `superseded` | Prevents unresolved-edge laundering |
| `merge_gate_status` | `verified_unique_id` \| `soft_lead_no_merge` \| `not_applicable` | Blocks entity conflation on shared CDNs/agents/names |
| `provenance_and_confidence` | Exact primary filing/artifact IDs + Likelihood/Analytic Confidence | Preserves full chain of custody |
| `branch_state` | `active` \| `parked_with_pir` \| `stale` \| `closed_archived` | Prevents graph sprawl and tracks null results |

---

## 12. Boundary Discipline: What Report F Owns vs. Later Reports

Report F owns **structured thread pursuit, public-records expansion, typed directed graph construction, entity-resolution hygiene, and branch stopping logic** (`F-EXP`, `F-EDG`). It hands directly into **[Report G](./g-temporal-dynamics-trend-formation-and-story-evolution.md)**, which animates the investigative graph across time—separating underlying event clocks, trigger events, substrates, narrative pivots, and archival chronolocation.

---

## 13. Source Conflict and Debate Map

- **Automated Entity-Linking vs. Conservative Legal-Identity Standards:** Probabilistic entity-resolution algorithms boost recall across noisy corporate leaks by fuzzily linking near-matching names and addresses; investigative journalism faces severe defamation liability if two distinct individuals or firms are wrongly conflated. **INI Integration:** Use probabilistic matching purely to generate `Hypothesized` review candidates; require verified unique primary identifiers or multi-record human confirmation before merging identities (`F-EDG`).
- **Exhaustive Graph Mapping vs. Story-Scoped Minimalism:** Intelligence platforms tempt analysts into mapping every third-degree associate ("boiling the ocean"); newsroom deadlines demand tight focus. **INI Integration:** Govern depth strictly by **Explanatory Compression**—stop expanding any branch once additional hops stop clarifying control, mechanism, or contradiction.

---

## 14. Doctrine Capsule

1. Treat every initial article, leak, or filing as an **entrypoint node**, never the full investigative object.
2. Expand along **low-degree, high-specificity intermediaries** and **primary document families** (EDGAR, PACER/RECAP, FOIA, beneficial-ownership registries)—avoid ubiquitous super-hubs.
3. Require every graph edge to declare **relation class**, **directional asymmetry**, and **epistemic edge status** (`F-EDG`).
4. Enforce the **Entity-Resolution Merge Gate**: never auto-merge on shared CDN/Cloudflare IPs, Universal SSL certs, mass registered-agent addresses, or matching personal names alone.
5. Never chain `Hypothesized` edges into factual assertions (**zero unresolved-edge laundering**).
6. Scope FOIA requests (5 U.S.C. § 552) tightly by record series, custodian, and date range, anticipating the 9 statutory exemptions and administrative-appeal/*Vaughn*-index remedies.
7. Govern stopping logic by **Explanatory Compression**: park or close branches the moment new hops stop narrowing uncertainty.
8. Archive parked and closed branches with explicit PIR tripwires so null results remain auditable institutional memory.

---

## 15. What Report F Gives the Canon

Report F supplies the canon's **structural-pursuit and graph-integrity engine** (`F-EXP` + `F-EDG`). It converts loose leads into auditable, typed, directional networks anchored in real public-records systems while blocking red-string adjacency theater and entity conflation.

---

## Primary Anchor Bibliography

- Houston, B., Horvit, M., & Investigative Reporters and Editors (2020). *The Investigative Reporter's Handbook: A Guide to Documents, Databases, and Techniques* (6th ed.). Bedford/St. Martin's.
- Organized Crime and Corruption Reporting Project (OCCRP) (2024). *FollowTheMoney: Data Model and Processing Tools for Investigative Entity Data*. OCCRP.
- International Consortium of Investigative Journalists (ICIJ) (2023). *ICIJ Offshore Leaks Database*. International Consortium of Investigative Journalists.
- Global Investigative Journalism Network (GIJN) (2018). *Researching Corporations and Their Owners*. Global Investigative Journalism Network.
- Freedom of Information Act, 5 U.S.C. § 552 (as amended by the FOIA Improvement Act of 2016, Pub. L. No. 114-185).
- *Vaughn v. Rosen*, 484 F.2d 820 (D.C. Cir. 1973).
- Reporters Committee for Freedom of the Press (2024). *Federal Open Government Guide*. Reporters Committee for Freedom of the Press.
- U.S. Securities and Exchange Commission (SEC) Office of Investor Education and Advocacy (2023). *Using EDGAR to Research Investments*. U.S. Securities and Exchange Commission.
- Sparrow, M. K. (1991). "The Application of Network Analysis to Criminal Intelligence: An Assessment of the Prospects." *Social Networks*, 13(3), 251–274.
- Christen, P. (2012). *Data Matching: Concepts and Techniques for Record Linkage, Entity Resolution, and Duplicate Detection*. Springer.
