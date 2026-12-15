---
type: Process
title: Cargo Release Filing (SE)
description: The ACE Cargo Release (SE) transaction — record formats, business rules, the combined ISF + release dataset, validation/error codes, and disposition codes.
tags: [cargo-release, se, abi, catair, entry, process]
timestamp: 2026-12-15T18:00:00Z
---

**ACE Cargo Release** (transaction **SE**, formerly "Simplified Entry") is
how release data — the CBP Form 3461 equivalent — is filed electronically for
step 2 of the [entry lifecycle](/overview.md). Every non-postal low-value
shipment that used to ride de minimis now needs a release filing
([Entry Type 11 or 01](/entry/entry-types.md)), which makes the SE dataset
the front door for parcel traffic.

# Governing Documents (all in this bundle)

- **[Cargo Release (SE) chapter, v40](/sources/catair-cargo-release-se.md)**
  (2025-07-01 at the time of writing) — record formats and syntax, including
  filing a **single dataset that satisfies both ISF and cargo release**
  requirements for ocean shipments (see
  [Importer Security Filing](/ace-filing/importer-security-filing.md)).
- **[ACR Business Rules and Process Document v4.0 draft](/sources/catair-cargo-release-business-rules.md)**
  (2025-03-17) — the process-level companion: lifecycle, statuses, and
  trade-facing rules.
- **[SE Input Validation Rules](/sources/catair-cargo-release-validation-rules.md)** —
  the condition/error codes a filing can reject with.
- **[Appendix N — Disposition Codes](/sources/catair-appendix-n-disposition-codes.md)**
  (2023-06) — codes carried on cargo status notifications (release, hold,
  exam, AMS/FTZ closures).

# Enforcement Is Now Visible in the Error Codes

The validation rules were updated **2026-06-24** to add error
**333 – IMPORTER OF RECORD INACTIVE FOR ENTRY** — plumbing for the 2025–2026
importer-of-record tightening under
[EO 14411](/enforcement/eo-14411-enforcement.md) and the
[right-to-make-entry rules](/entry/right-to-make-entry.md): a release filing
naming a deactivated IOR now rejects at the gate. The same update retired a
set of dormant codes (098, 119, 207, 209, 223, 242, …).

Later additions:

- **Entry Type 13** (production 2026-09-22): the Cargo Release Condition
  Codes document **adds 334 and removes 325** (CSMS # 69763204), after the
  earlier draft round deleted 253/331 and updated 327. From **2026-10-15**,
  **336 – INVOICE/MERCH DESC REQUIRED FOR ET13** rejects an ET13 release
  that lacks the SE40 commercial invoice description (CSMS # 70188060).
  Context in [Entry Type 13 Test](/entry/entry-type-13-test.md).
- **335 – HTS NOT ALLOWED FOR COUNTRY OF ORIGIN** from **2026-09-29
  12:01 a.m. ET** (CSMS # 70050117, # 70050970). It enforces the
  [Canada import exclusion](/sources/csms-canada-import-exclusions.md): an SE
  filing for a covered Canadian product rejects outright, and unreleased
  entries already filed for such products are cancelled. The FTZ e214
  counterpart is **239** (Appendix P), and the entry summary counterpart is
  **886**. Unlike the Chapter 99 trade remedies, this is an **admissibility
  bar**: no duty rate clears it.
- **Foreign-IOR enhancement** (CERT 2026-11-12, **PROD 2027-01-05**;
  CSMS # 70409426, # 70449794). Draft Cargo Release **v41.1** adds four
  fields to the **SE-20** record: U.S. Importer of Record Indicator, Broker
  Acting as IOR Certification, Principal on Power of Attorney, and
  Principal on Power of Attorney Type. A matching Cargo Release Error Code
  update adds the rejects for the
  [foreign-IOR IFR](/sources/ifr-foreign-importers-of-record.md), and the
  field rules are in [Entry Summary Filing](/ace-filing/entry-summary-filing.md).
  The rule lets ACE reject a release filed by a foreign IOR without CTPAT
  validation or a CTPAT broker. Under CBP's phased enforcement
  (CSMS # 70652318), the fields are required from 2027-01-05 but ACE
  **warns instead of rejecting until 2027-05-05**.

# Operational Notes

- PGA data rides the same filing via the
  [PGA Message Set](/ace-filing/pga-message-set.md); whether a given agency's
  tariff flag blocks release depends on the flag-enforcement matrix there.
- Release is followed within 10 working days by the
  [entry summary filing](/ace-filing/entry-summary-filing.md) and secured by a
  [bond](/entry/bonds.md).
- Version and edition dates are volatile — the source stubs above carry the
  point-in-time copies; check the CATAIR page before relying on record-level
  formats.

# Citations

[1] [ACE Cargo Release (SE) chapter v40](/sources/catair-cargo-release-se.md)
[2] [ACR Business Rules and Process Document for Trade, draft v4.0](/sources/catair-cargo-release-business-rules.md)
[3] [SE Input Validation Rules (2026-06-24)](/sources/catair-cargo-release-validation-rules.md)
[4] [Appendix N — Disposition Codes](/sources/catair-appendix-n-disposition-codes.md)
[5] [CSMS # 69763204 — Cargo Release Condition Codes: ET13 changes (334 added, 325 removed)](https://content.govdelivery.com/accounts/USDHSCBP/bulletins/4288084)
[6] [CSMS # 70050117 — new FTZ (239) and cargo release (335) codes for restricted Canadian products](https://content.govdelivery.com/accounts/USDHSCBP/bulletins/42ce145)
[7] [Canada Import Exclusions Guidance + Annexes (CSMS # 70050970)](/sources/csms-canada-import-exclusions.md)
[8] [CSMS # 70188060 — error 336 for ET13, PROD 2026-10-15](https://content.govdelivery.com/accounts/USDHSCBP/bulletins/42efc1c)
[9] [CSMS # 70409426 — foreign-IOR CATAIRs (Cargo Release v41.1 SE-20), PROD 2027-01-05](https://content.govdelivery.com/accounts/USDHSCBP/bulletins/4325cd2)
[10] [CSMS # 70449794 — cargo manifest/in-bond/entry status query guide for the foreign-IOR enhancement](https://content.govdelivery.com/accounts/USDHSCBP/bulletins/432fa82)
[11] [IFR — Heightened Requirements for Foreign Importers of Record (FR 2026-22735)](/sources/ifr-foreign-importers-of-record.md)
[12] [CSMS # 70652318 — flexibility for initial implementation of the foreign-IOR IFR](https://content.govdelivery.com/accounts/USDHSCBP/bulletins/436119e)
