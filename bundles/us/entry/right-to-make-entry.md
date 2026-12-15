---
type: Reference
title: Right to Make Entry
description: Only the owner, purchaser, or a licensed customs broker may file entry (19 U.S.C. 1484) — nominal consignees must appoint brokers, and from 2027-01-05 foreign IORs need CTPAT validation or a CTPAT broker (19 CFR 141.21).
tags: [right-to-make-entry, importer-of-record, broker, section-484]
timestamp: 2026-12-15T18:00:00Z
---

Section 484 of the Tariff Act (19 U.S.C. 1484) restricts who may make entry:
only the **importer of record** — defined as the **owner or purchaser** of the
goods, or a **licensed customs broker** designated by the owner, purchaser, or
consignee. Customs Directive 3530-002A (2001) is CBP's standing guidance on
this rule.

# Core Rules (Directive 3530-002A)

- A **nominal consignee** (e.g. a carrier, forwarder, or consolidator named on
  shipping documents) may **designate** a licensed broker to make entry, but
  may not make entry itself. When a broker enters for a nominal consignee, the
  **broker must appear as importer of record**.
- The 1982 amendment behind the rule (Pub. L. 97-446) exists to stop parties
  without a license or ownership interest from transacting customs business.
- Conducting customs business for others without a broker license is
  sanctionable (19 U.S.C. 1641).

# Why This Bites in the Post-De-Minimis World

| Context | Consequence |
|---------|-------------|
| [Postal IMDW filing](/entry/postal-informal-entry-imdw.md) (from 2026-07-24) | Filer must have the right to make entry; in practice a **licensed US broker** — non-broker "Qualified Parties" are out. Foreign postal operators, USPS, forwarders, and carriers must engage one. |
| [Entry Type 13 test](/entry/entry-type-13-test.md) (from 2026-09-22) | Consignee-participants (FPOs, USPS, forwarders, carriers) must appoint a licensed broker who acts as **IOR**, obligating the broker's bond. |
| Non-postal [Entry Type 11](/entry/entry-types.md) | Owner, purchaser, or broker files — same as always, but volumes that previously cleared off the manifest now need a filer with entry rights. |
| [Foreign-IOR IFR](/sources/ifr-foreign-importers-of-record.md) under [EO 14411](/enforcement/eo-14411-enforcement.md) (from **2027-01-05**) | A **foreign IOR** (one that fails the new 19 CFR 110.2 U.S.-IOR test) can make formal entry or ET11/12/13 informal entry only if it is **CTPAT-validated**, or through a **CTPAT-validated broker** that makes the entry or acts as IOR. A broker acting as IOR for a principal that would be a foreign IOR must be CTPAT-validated. Every entry declares U.S.-IOR status, and brokers must verify it (§ 111.29(a)(2); full compliance by 2027-05-06). **Initial flexibility** (CSMS # 70652318): ACE warns instead of rejecting until 2027-05-05, and a foreign IOR may temporarily use a **CTPAT certified** broker as well as a validated one. The EO's outright informal-entry ban and asset/bond minimums are **not** in the rule yet. |

An importer must also have a CBP Form 5106 importer identity record in ACE;
brokers file against it, and [EO 14411](/enforcement/eo-14411-enforcement.md)
directs CBP to harden this registry with vetting and beneficial-ownership
disclosure.

# IOR Deactivation Is Now Active (2026)

Acting under EO 14411, CBP deactivates dormant IOR numbers — and since
**2026-07-16** ACE does it **automatically**: the "Inactive for Entry
Purposes" status deploys to any IOR that has not filed an entry within
**366 days** (19 CFR 24.5(e); CSMS # 69241265). Scope matters:

- An inactive IOR is **ineligible to transmit ACE Cargo Release and Entry
  Summary** — attempts reject with **cargo release 333** and **entry summary
  F875** ("IMPORTER INACTIVE FOR ENTRY PURPOSES", live in production since
  2026-07-16) — see [Entry Summary Filing](/ace-filing/entry-summary-filing.md).
- **Non-entry functions are unaffected**: acting as consignee, drawback
  claims, reconciliation, securing bonds, and ISF transmission all continue
  to work on an inactive IOR.

Reactivation: a broker submits an ABI **Transaction Processing (TP) message,
Action Code A** (status 20 → 10) with all mandatory 5106 elements, or files a
revised CBP Form 5106 to a Center for manual reactivation (CSMS # 69056621).
Dormant-account sellers should reactivate **before** a shipment is in motion
to avoid release delays — with automation live, any account quiet for a year
should be presumed inactive until checked.

**Voiding for inaccurate data (from 2026-09-18).** Separate from dormancy,
CBP now **voids** IOR numbers whose 5106 data is inaccurate. A void, unlike
an inactive status, makes the number unusable for anything. The IOR's
address, email, phone and EIN must be its own. A broker filing the 5106
needs a POA executed directly with the IOR, not one obtained through a
forwarder. Reestablishment goes through IORProgram@cbp.dhs.gov
([91 FR 53627](/sources/notice-ior-data-accuracy.md); detail in
[EO 14411](/enforcement/eo-14411-enforcement.md)).

# Citations

[1] [Customs Directive 3530-002A — Right to Make Entry](/sources/customs-directive-3530-002a.md)
[2] [General notice — Entry Type 13 test (FR 2026-12668)](/sources/notice-entry-type-13.md)
[3] [EO 14411 — Strengthening Customs Enforcement](/sources/eo-14411.md)
[4] [CSMS # 69056621 — reactivating a deactivated IOR in ACE](https://content.govdelivery.com/accounts/USDHSCBP/bulletins/41db86d)
[5] [CSMS # 69241265 — "Inactive for Entry Purposes" status live 2026-07-16](https://content.govdelivery.com/accounts/USDHSCBP/bulletins/42089b1)
[6] [Notice — Accuracy of IOR data submitted to CBP (FR 2026-16911)](/sources/notice-ior-data-accuracy.md)
[7] [IFR — Heightened Requirements for Foreign Importers of Record (FR 2026-22735)](/sources/ifr-foreign-importers-of-record.md)
[8] [CSMS # 70652318 — flexibility for initial implementation of the foreign-IOR IFR](https://content.govdelivery.com/accounts/USDHSCBP/bulletins/436119e)
