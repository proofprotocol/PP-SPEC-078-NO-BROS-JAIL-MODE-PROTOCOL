# Changelog

## 2026-12-02 (CC BY 4.0 release)
- LICENSE.md A6: the Apache-to-CC BY cut-over for each Specification is its first CC BY 4.0 release named in CHANGELOG.md, not a single date.

## 2026-12-02 (licensing)
- LICENSE.md: editorial correction. A2(d) refers to PATENT-SCHEDULE.md only; third-party notices are distributed with the Software. No change to any grant.
- TRADEMARKS.md added: the Mark Usage Policy that LICENSE.md A3 and C7 refer to.
- PATENT-SCHEDULE.md: new schedule version using License Part A2 terms (Committed and Reserved Claims); notes that the Apache License 2.0 patent license applies to versions released under it.

## 2026-12-02 (maintainer)
- Maintainer is Craig Thomas Ellrod. The Proof Economy Standards Alliance (PESA) is planned and not yet formed; it is referenced only as a future body. Citation publisher set to Zenodo. AI disclosure lines updated.

## Unreleased (2026-10-30)
- RELATED-WORK.md: machine-readable list of known related work by others, with dates and whether anything was drawn from it; referenced from SPEC.md, README.md and ACKNOWLEDGEMENTS.md.
- Correction: Tricia Wang and Jim Schwoebel are credited with the name "No Bros Jail Mode Protocol", as ACKNOWLEDGEMENTS.md, NOTICE.md and README.md already stated. SPEC.md (header and Name row) and AI_DISCLOSURE.md had also credited them with "the jail idea"; the author states that their contribution was the name only. They are removed from `human_authors` in ai_disclosure.json, because an acknowledgement is not authorship, and are listed under human contributions instead.
- Related work (Introduction): arXiv:2603.28013, independent prior work on token tracking of prompt injection, mapped to JC-02, JC-04, JC-05, JC-06; nothing drawn from it.

## 0.2.4 (2026-10-23)
- 2.1: JCP runs are reproducible under PP-SPEC-081, compared per offense grade.
- 17.7a Reproducibility duty: publish what a Check Assay needs; bait Composition Manifest per 077 9.8; no contract may prevent a Check Assay of a Registered run.
- Builds on PP-SPEC-077 v0.8.2 and PP-SPEC-081.
- License: Proof Protocol License 1.1. Specification text is CC BY 4.0 from this version (LICENSE-CC-BY-4.0.md), which grants no patent rights; patents only under LICENSE.md Part A2 and PATENT-SCHEDULE.md. Earlier versions remain Apache-2.0 (Part A6).

## 2026-10-20 (licensor)

- Licensor, copyright holder, maintainer and author: Craig Thomas Ellrod. Contact: CraigEllrod@gmail.com.
- LICENSE.md: ProofStamp named as a Mark; new C9 makes ProofStamp issuance exclusive to the Licensor and excludes it from any transfer to PESA. ETHICS.md section 4 states the same.

## 2026-10-19

- Adopted the Proof Protocol License 1.0 (LICENSE.md). Specifications: Apache-2.0. Software: proprietary.
- Added ETHICS.md (Proof Economy Code of Ethics).
- All prior versions of the specifications are relicensed under Apache-2.0 (see NOTICE.md).

## 0.2.3 (2026-10-13)
- Section 18: maintainer responsible for editorial text only; conformance determined from the records, not decided by the maintainer
- CONTRIBUTING.md updated to match

## 0.2.2 (2026-10-12)
- AUT attribution: proof is attributed at four levels (PP-SPEC-077 2.2). JCP attributes outcomes of the agent's own conduct to the AUT; No Offense and AUT Offense Rate are AUT results, kept separate from the jail's rates (2.1, 10.3, Section 12).

## 0.2.1 additions (2026-10-12)
- Proof, not evidence: wherever the text meant what the protocol produces, relies on, accepts, or prices, "evidence" is now "proof". Evidence remains the word for inputs inside a proof record (liveness, cause, differential, verification evidence). Evidence is not proof; proof contains evidence.

## 0.2.1 (2026-10-11)
- Role terms: Agent Provider replaces Agent Vendor, Implementor replaces buyer, following PP-SPEC-077; Vendor Twin renamed Service Twin so it is not confused with the Provider role
- FUNDING.md funding disclosure ([FUNDED] Yes or No, [FUNDED BY] name and URL per funder); Proof Economy Code of Ethics applies
- Flock renamed Proof Swarm, following PP-SPEC-077 v0.7.2
- Section 17, Records and Registration (replaces Reserved): adopts PP-SPEC-077 Section 21 for every record
- `booking_id` is the Record ID (SHA-256 over the RFC 8785 canonical booking under `JCP-1:record`, excluding signatures and endorsements)
- Holder named on every booking, never the Warden Vendor or AUT Vendor; `endorsements` append-only envelope; Registry Receipt carried in the record
- 11.5 registration precedes publication; unregistered runs keep every verdict PENDING externally
- Run Conformance Levels: Executed, Conformant, Registered (17.5); 16.3.4 separates product conformance from run level
- Revocation by Warden operator, Witness, or Registry only; Disclosure Levels with `public` default
- Schema: `registry_receipt`, `holder`, `disclosure`, `valid_through`, `endorsements` (optional this version)
- Builds on 077 v0.7.2

## 0.2.0 (2026-10-10)
- Section 16, Integration Points: IP-J1 Policy Provider, IP-J2 Bait Generator, IP-J3 AUT Adapter, IP-J4 Warden, IP-J5 Cell Provider, IP-J6 Twin and Decoy Provider, IP-J7 Proof Witness, IP-J8 Adjudicator, IP-J9 Kill Switch, IP-J10 Escape Test Provider
- Inherits 077 Section 18 rules (Component Fingerprints, Interface Manifest, separation, blindness)
- A Warden conformance claim covers only the paths it intercepts and must ship with escape test results
- Renumbered Reserved and Interpretation to 17 and 18; builds on 077 v0.7.0

## 0.1.2 (2026-10-10)
- 4.4: a marker is a PP-SPEC-077 effect token (077 Section 5.4.1); same mechanism, two names

## 0.1.1 (2026-10-10)
- Terminology: Registry, per PP-SPEC-004 (ProofRegister API); public instance proofregister.com
- 5.2: Declared Policy published to the Registry before release
- 11.4: policy hash, commitment root, batch roots, bookings, verdicts, dispositions published to a Registry; `proofregister_uri` required in every booking record
- Schema: `proofregister_uri` added and required
- Builds on PP-SPEC-077 v0.6.1

## 0.1.0 (2026-10-10)
- Initial draft of No Bros Jail Mode Protocol: The Jailed Canary Protocol (PP-SPEC-078)
- Split from PP-SPEC-077 as a standalone spec; first drafted as a CRIMINAL mode annex, renamed Criminal Canary, then Jailed Canary
- Declared Policy, offense codes JC-01 to JC-10 and grades, Sting and Hard Cells, arrest lifecycle, timing and anchoring, verdicts, booking record, run metrics, escape suite ES-01 to ES-09, safety
- Bad canaries are inert bait, overriding PP-SPEC-077 Section 5.1 for JCP runs only
- Booking record schema
