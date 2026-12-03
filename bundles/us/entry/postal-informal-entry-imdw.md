---
type: Process
title: Postal Informal Entry (IMDW)
description: The mandatory postal informal entry process effective 2026-07-24 — broker-filed 14-field International Mail Duty Worksheet, bonds, monthly email filing, and Pay.gov payment.
tags: [postal, mail, imdw, informal-entry, process]
timestamp: 2026-12-03T19:00:00Z
---

From **2026-07-24**, international mail shipments valued at **$2,500 or less**
(HTSUS Chapters 1–97) enter via a new postal informal entry process (19 CFR
Part 145; new § 145.15): a licensed US customs broker files a monthly Excel
**International Mail Duty Worksheet (IMDW)** by email, duties are paid on
Pay.gov, and every shipment must be bonded. This replaces the EO 14324 interim
"Qualified Party" spreadsheet and achieves full duty parity with commercial
entries. CBP intends to replace it in turn with the electronic
[Entry Type 13](/entry/entry-type-13-test.md). The
[Low-Value Shipments NPRM](/sources/nprm-low-value-shipments.md) (comments
close 2026-12-07) would make that replacement permanent: electronic entry
for all mail of $2,500 or less, filed on or before importation, with
unentered mail deemed abandoned after 15 days.

# The Four Phases of the Postal Transition

| Phase | Window | Mechanism | Duties |
|-------|--------|-----------|--------|
| 0 | 2025-08-29 → 2026-07-23 | EO 14324 QP spreadsheet, 9 fields, Qualified Party (broker not required) | Method A ad valorem (Method B per-item tiers ended 2026-02-28); in practice only the Section 122 surcharge |
| 1 | 2026-07-24 → | **IMDW**, 14 fields, licensed broker only, bond mandatory | **All applicable duties, taxes, and fees** |
| 2 | 2026-09-22 → (voluntary) | [Entry Type 13](/entry/entry-type-13-test.md) in ACE, 12 elements | All applicable duties, taxes, and fees |
| 3 | **2027-01-20** → (was 2026-10-22) | Compliance cliff: PGA / Ch. 98-99 / FTA mail must use formal entry or ET13. The date was extended by [91 FR 66638](/sources/rule-postal-compliance-extension.md) on the day the original deadline fell | — |

# Who Prepares the Entry and Collects the Duty

The transition moved duty collection from the US recipient at delivery to
the sending side, before or soon after arrival. The $800 line has played no
part since 2025-08-29: these rows apply to all mail of $2,500 or less (from
2025-05-02 for China and Hong Kong, whose de minimis ended first).

| Window | Entry prepared by | Duty paid by | Paid how and when |
|--------|-------------------|--------------|-------------------|
| Before 2025-08-29 (dutiable mail above $800) | A **CBP officer**, manually (old § 145.12(b)(1)) | The **recipient** | At the local post office, before taking the parcel; USPS collected for CBP |
| 2025-08-29 → 2026-07-23 | A **Qualified Party** (QP spreadsheet) | The **shipper**, through the foreign post | Foreign post collected from the shipper and passed the duty to the QP, which paid CBP |
| 2026-07-24 → | A party with the right to make entry, in practice a **licensed broker** (IMDW) | The filer, on its bond | **Pay.gov** by the 7th of the month after arrival (§ 145.12(b)(2)) |

The current § 145.12(b) has no provision for a CBP-prepared entry paid at
the post office. Who bears the cost in the end is a commercial matter:
senders often build the duty into the price or charge it at checkout. The
rule doesn't say whether USPS still collects in any residual case, such as
mail arriving with no entry filed. The NPRM would instead treat unentered
mail as abandoned after 15 days. How ET13 duties are paid isn't covered in
this bundle.

# Eligibility & Exclusions

| Shipment characteristic | IMDW | ET13 (test) | Formal entry |
|---|---|---|---|
| Value ≤ $2,500, HTSUS Ch. 1–97 | ✅ | ✅ | ✅ |
| Value > $2,500 | ❌ | ❌ | ✅ required |
| PGA data requirements (FDA/EPA/FCC…) | ⚠️ only until 2027-01-20 | ✅ (waived; complete PGA data temporarily optional) | ✅ |
| HTSUS Ch. 98/99 duties, or Ch. 98/FTA duty-free claim | ⚠️ only until 2027-01-20 | ✅ (waived; FTA claims → formal) | ✅ |
| AD/CVD orders | ❌ | ❌ | ✅ required |
| Absolute or tariff-rate quota | ❌ | ❌ | ✅ required |
| Alcohol; tobacco products (cigars, cigarettes, papers/tubes, snuff…) | ❌ | ❌ | ✅ required |

CBP may require formal entry of **any** mail shipment regardless of value.

# The 14 IMDW Fields (19 CFR Part 145, mail IFR)

| # | Field | Notes |
|---|-------|-------|
| i | Filer Code | NEW — validates the filer is a licensed broker |
| ii | Bond Number | NEW |
| iii | Description of Merchandise | NEW |
| iv | Country of Origin | carried over from QP spreadsheet |
| v | All applicable 10-digit HTSUS classification(s) | NEW |
| vi | Quantity / Weight | NEW — required **only** if a specific (per-unit) duty rate applies |
| vii | Duty Rate | carried over |
| viii | Value | carried over |
| ix | Total Duty Owed | carried over |
| x | Carrier | carried over |
| xi | Flight / Conveyance Number | carried over |
| xii | Tracking Number (foreign post operator) | carried over |
| xiii | Arrival Port | carried over |
| xiv | Arrival Date | carried over |

# Filing Logistics

- **Who files**: a party with the right to make entry — in practice a
  **licensed US customs broker** (filer code validates the license). Foreign
  postal operators, USPS, forwarders, and carriers must engage a broker — see
  [Right to Make Entry](/entry/right-to-make-entry.md).
- **Where**: email the Excel IMDW to **CBPDM@cbp.dhs.gov** — use the
  **official template and CBP's operational guidance**, both in this bundle:
  [CBP Global Guidance for International Mail + IMDW template](/sources/cbp-global-guidance-international-mail.md)
  (CSMS # 69183472, 2026-07-08).
- **When**: by the **7th day of the month following the month of arrival**
  (arrived 2026-08-15 → file and pay by 2026-09-07).
- **Payment**: **Pay.gov**, same 7th-of-month deadline.
- **Bond**: basic importation & entry bond (single-transaction or continuous)
  per 19 CFR 113.62 (new § 145.15); no release from CBP custody without one.
  Carriers moving mail also need an international carrier bond (19 CFR
  113.64) — see [Customs Bonds](/entry/bonds.md).
- **Duty-rate timing**: the rate in effect when entry preparation is complete,
  i.e. when properly transmitted to CBP (19 U.S.C. 1315(a)(1); 19 CFR
  141.68(h)) — significant while tariff schedules are in flux
  ([Tariff Actions](/tariff/tariff-actions-2025-2026.md)).
- **Refused or returned parcels**: mail returned abroad from custody owes no
  duty; after release, recovery is by drawback. How to cancel an IMDW line
  for a parcel refused after filing is not published — see
  [Postal Returns, Refunds & Drawback](/entry/postal-returns-refunds-drawback.md).

# Citations

[1] [IFR — mail de minimis suspension & postal informal entry (FR 2026-12669)](/sources/ifr-mail-de-minimis.md)
[2] [EO 14324 — original interim postal process](/sources/eo-14324.md)
[3] [CBP Global Guidance for International Mail + official IMDW template (CSMS # 69183472)](/sources/cbp-global-guidance-international-mail.md)
[4] [Final rule — postal formal-entry compliance date extended to 2027-01-20 (FR 2026-21600)](/sources/rule-postal-compliance-extension.md)
[5] [NPRM — Low-Value Shipments (FR 2026-20650)](/sources/nprm-low-value-shipments.md)
