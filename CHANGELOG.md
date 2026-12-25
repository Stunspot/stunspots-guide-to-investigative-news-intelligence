# Changelog

## v1.2 — 2026-12-24

Open Knowledge Format (OKF) v0.3 native bundle adoption, inter-report concept graph cross-linking, and deterministic build/parity verification across all packs and manifests.

- **OKF v0.3 Native Knowledge Bundle (`knowledge-packs/by-report/`):**
  - Established `knowledge-packs/by-report/` as the self-contained OKF v0.3 bundle root (`index.md` with `okf_version: "0.3"`, `license: CC-BY-4.0`, and four-part/volume progressive-disclosure catalog; frontmatter-free `log.md`).
  - Kept `compiled-packs/` and `omnibus/` outside the OKF bundle root so OKF-aware agents never double-ingest derived tiers.
  - Added conformant YAML 1.2 frontmatter (`type: Reference` for 10 foundational/domain canons and `type: Playbook` for 3 diagnostic/execution workflow reports `K, L, M`, plus `title`, `description`, `tags`, `status: stable`, `generated`, `verified`, 78 internal `/<slug>.md` `sources` lineage edges, Zenodo DOI, exact Primary Anchor Bibliography counts, and `x-cd-*` metadata) across all 13 source reports.
  - Converted 73 standalone inter-report prose mentions into relative Markdown links (`./<slug>.md`), verified 100% prose-identical to v1.1 `HEAD` and `0 errors, 0 warnings, 0 info` under upstream OKF `validate.py --strict`.
- **Deterministic Build & Parity Enforcement (`scripts/build_and_verify.py`):**
  - Added `scripts/build_and_verify.py` (`--build` / `--check`) and deterministically regenerated `by-report/index.md`, all 4 compiled packs (`336 KB`), and the omnibus (`336 KB`) with YAML frontmatter stripped, intra-file links mapped to GFM anchors, cross-volume links mapped to `../by-report/...`, and pure LF (`
`) line endings enforced.
  - Reconciled all counts, verified sizes, and `v1.2` (`2026-12-24`) metadata across manifests, citation metadata, support docs, README, and GitHub Pages docs.
- **AI/Web Discovery & CI Automation Standards:**
  - Added `docs/llms.txt` (`llmstxt.org` index), root `AGENTS.md` (cross-harness agent contract), `context7.json` (deduplicated indexing rules), and `.zenodo.json` (`cc-by-4.0` archival metadata).
  - Added Schema.org `Dataset` JSON-LD, `rel="canonical"`, `rel="alternate"` (`llms.txt`), `jekyll-sitemap`, `docs/robots.txt`, and `.github/workflows/verify-canon.yml` CI verification gate.

## v1.1 — 2026-12-22

Comprehensive epistemic-hygiene, OSINT/tradecraft accuracy, journalism-law, citation-reconciliation, packaging, and architectural unification pass across all 13 reports, 4 compiled packs, omnibus, and repository metadata.

- **Repository & Packaging Hygiene:**
  - Removed accidental duplicate `README - Copy.md` and non-public editorial handoff packet `COPY_CONTEXT.md`.
  - Fixed broken scheme-less `stunspot.com/#guides` link in `README.md`.
  - Replaced copy-pasted out-of-scope boilerplate in `SECURITY.md` with investigative journalism, OSINT, public-source verification, and defamation/legal-advice out-of-scope wording.
  - Restored complete repository file inventory (including `.github/` automation and templates) in `MANIFEST.md`, synchronized `manifest.json`, `CITATION.cff`, `STATUS.md`, `docs/index.md`, `docs/canon-map.md`, `docs/how-to-use-this-canon.md`, `docs/knowledge-packs.md`, and `knowledge-packs/README.md` to all 13 A–M source reports and clean link labels, and aligned Open Graph image metadata in `docs/_layouts/default.html` to existing `social-preview.jpg`.
  - Scrubbed leaked localized geographic references from source report prose and citations.
  - Standardized compiled-pack and omnibus headings (removing raw `[KNOWLEDGE] - ...` H1 prefixes and adopting bold `**Volume N...**` omnibus TOC headers and `> **Volume N...**` body dividers) and deterministically regenerated all 4 compiled packs and the omnibus from the 13 canonical source reports with pure LF (`\n`) line endings across every text file.
- **Substantive Factual, Tradecraft, OSINT & Journalism-Law Repairs (Reports A–M):**
  - Corrected UK **Professional Head of Intelligence Assessment (PHIA)** naming across Reports A and J (previously misnamed "Intelligence Analysis") and strictly decoupled **Epistemic Rung**, **Event Likelihood** (U.S. ODNI ICD 203 vs. UK PHIA), **Source Reliability / Information Credibility** (NATO AJP-2.1 [STANAG 2191] / historical STANAG 2511 Admiralty 6×6 scale), and **Analytic Confidence** (`Low`/`Moderate`/`High`) across the entire canon.
  - Added mandatory OSINT false-positive safeguards in Reports C, F, and I warning against treating shared CDN/Cloudflare IPs, Universal SSL/SAN certificates, wire syndication, or mass commercial registered-agent addresses as automatic coordination proof or entity-merge triggers.
  - Repaired truncated/stripped angle-bracket placeholders and empty operational-form table cells across Reports A, B, C, D, G, H, and K; fixed the `Failures Modes` heading typo in Report E, broken `## ---` heading in Report L, and broken `![][image1]` inline arrow artifact in Report M.
  - Replaced obscure/ungrounded concepts and inaccurate details: grounded Rubin's MCAR/MAR/MNAR taxonomy accurately in Report A; clarified Pegasus forensic corroboration vs. secondary state silence; replaced obscure `QVP-RI` framing metric and unverified anecdote in Report E with Iyengar framing, Martin & McCrain Sinclair empirical findings, news-desert capacity checks, and outcome reporting bias; integrated concrete public-records pursuit (U.S. FOIA 5 U.S.C. § 552 and its 9 exemptions + *Vaughn* index, SEC EDGAR, PACER/RECAP, IRS Form 990, FARA/LDA, UK Companies House PSC, OCCRP `FollowTheMoney`) in Report F; added concrete OSINT chronolocation and Illusory Truth Effect grounding in Report G; grounded Report H in principal-agent theory, weaponized interdependence, and Hood/Weaver blame avoidance; updated Report I for 2026 synthetic-media/C2PA caveats, DISARM/FIMI, Operation INFEKTION/DENVER accuracy, and Nimmo's Breakout Scale; separated Bromberger's causal directionality and Pearl's Ladder of Causation from comparative ACH explanatory strain in Report J; grounded Report K in Hamilton's investigative ROI, Right-of-Reply fairness, and U.S. (*New York Times Co. v. Sullivan* / *Gertz*) vs. UK (Defamation Act 2013) legal risk; purged the ungrounded `SINI` acronym and fixed the April 2015 Columbia Journalism Review *Rolling Stone* postmortem date (previously misdated 2014) in Report L; and integrated U.S. reporter shield-law limits (*Branzburg v. Hayes*, 28 C.F.R. § 50.10 including the April 2025 rescission of 2022 restrictions) and controlled degradation in Report M.
- **Citation Hygiene & Source Reconciliation:**
  - Stripped Google Docs fused superscript numbers and purged 688 unvetted Deep Research Works Cited links (including Reddit, Medium, Scribd, Moltbook, off-domain engineering/medical preprints, crank PDFs, and local internal `[KNOWLEDGE] - NEWS-*` filenames).
  - Replaced noisy link dumps with curated, verifiable **Primary Anchor Bibliographies** (strictly one work and one explicit publisher/venue per bullet) across all 13 reports.
- **Execution-Layer Unification (Report M):**
  - Rebuilt Report M to explicitly unify all 24 operational artifacts from Reports A–L (`A-ONT` through `L-CAL`) into one three-tier runtime architecture, added the complete INI Lens-Trigger Routing Matrix (routing all 24 Canon IDs with zero orphans), and formalized the Investigative Behavior Change Test.

## v1.0 — 2026-06-28

Initial public release of *Stunspot's Guide to Investigative News Intelligence*.

- Added individual source reports under `knowledge-packs/by-report/` (expanded to full A–M coverage in repository updates following initial release).
- Added 4 compiled upload packs under `knowledge-packs/compiled-packs/`.
- Added 1 omnibus file under `knowledge-packs/omnibus/`.
- Added GitHub Pages navigation and usage guidance under `docs/`.
- Added `MANIFEST.md`, `manifest.json`, `CITATION.cff`, `STATUS.md`, and `LICENSE.md` with Zenodo DOI (`10.5281/zenodo.21039246`).
