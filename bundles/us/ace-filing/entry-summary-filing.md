---
type: Process
title: Entry Summary Filing (AE/AX)
description: The technical side of filing CBP Form 7501 data — AE/AX record formats (rev 111 current, with Entry Type 13 and FY27 user fees), UC status notifications, the error dictionary, and census warning overrides.
tags: [entry-summary, ae, ax, abi, catair, 7501, process]
timestamp: 2026-12-15T18:00:00Z
---

The **Entry Summary Create/Update (AE/AX)** CATAIR chapter defines the record
formats for transmitting entry summary data (CBP Form 7501) to ACE — the
technical layer beneath [Entry Summary in ACE](/entry/entry-summary-ace.md),
which covers the business process. Input structure maps, the ES line and PGA
groupings, party/transportation reporting, and per-entry-type usage notes all
live in this one 246-page chapter.

# Which Version Is in Force — rev 111

The current-capabilities chapter at the time of writing is the **September
2026 edition, [Revision 111](/sources/catair-entry-summary-ae-ax-rev-111.md)**
(posted 2026-09-24, 254 pages). It rolls up three revisions since
[rev 108](/sources/catair-entry-summary-ae-ax-rev-108.md):

- **Rev 109** — the aluminum/steel US-territory bar and the **copper IAD 12**
  record, in production since 2026-07-16 and 2026-07-30. Its Global Business
  Identifier (GBI) changes (four repeats; SE31/SE51 identifier widened from
  20 to 35 characters) still await a CSMS production date. The
  [2025-11 rev 109 edition](/sources/catair-entry-summary-ae-ax-rev-109.md)
  is kept for diffing.
- **Rev 110** — **FY27 user fees**, effective for importations from
  **2026-10-01** (91 FR 48398): formal MPF **$34.58–$670.86**, informal MPF
  (automated) **$2.77**, **Dutiable Mail Fee $7.61**, manual surcharge $4.15
  (up from $33.58–$651.50, $2.69, $7.39 and $4.03 in FY26). A summary
  pre-filed before 10-01 takes the new amounts if its entry date is 10-01 or
  later (CSMS # 69915041; posted to Current Capabilities, CSMS # 70086122).
- **Rev 111** — **Entry Type 13 (Informal – Mail)**: the Final Delivered To
  Party groupings, SFP issuer code, and "M" manifest component type. See
  [Entry Type 13 Test](/entry/entry-type-13-test.md); CBP scheduled it for
  production on 2026-09-22.

# Recent Changes That Matter for Parcel/Tariff Work

- **Rev 108** added Importer's Additional Declaration Type Code 11 (**Auto
  Parts Offset License**) — conditionally required on applicable auto-parts
  HTS lines; see [Tariff Actions 2025–2026](/tariff/tariff-actions-2025-2026.md)
  for the Section 232 context. Deployed to production 2025-09-11 per the
  chapter's change table. From **2026-07-18** the license is actively
  validated (errors F866/F861 below). Draft **rev 113** gives the
  54-record type 11 license a **new 11-character alphanumeric format**,
  deploying to CERT on 2026-12-03 and to **PROD on 2026-12-17**
  (CSMS # 70526129).
- **Copper smelt & cast reporting** (Proclamation 11021, CSMS # 69252300):
  effective **2026-07-30** (CERT 2026-07-16), entry summary lines for copper
  articles under HTS **8544.42.10 / .20 / .90 and 8544.49.10** (insulated
  wire and cable) from all non-US origins must report the **primary country
  of smelt and country of cast** (secondary smelt optional; **"OTH"**
  permitted when unknown). From **2026-09-14** the requirement is enforced:
  ACE rejects summaries missing the copper 54 record type 12 with a fatal
  **F794 – ADDTNL DEC TYPE RQRD FOR ARTICLE** (CSMS # 69711865).
- **Order of reporting multiple HTS on one line** (CSMS # 69668138,
  2026-08-27, updating # 69606660): when Chapter 98/99 classifications apply,
  report in sequence — Ch. 98 → Ch. 99 additional-duty headings (trade
  remedies in the order **Section 301 → Section 338 → Section 232 →
  Section 201 duties → Section 201 quota**) → Ch. 99 replacement-duty/MTB
  headings → other quota → the Ch. 1–97 classification. Entered value is
  reported on the Ch. 1–97 line unless Chapter 98 provisions direct
  otherwise. The Section 338 slot is new with the
  [Canada action](/tariff/tariff-actions-2025-2026.md).
- **Canada import exclusion** (from **2026-09-29**, CSMS # 70050970):
  summaries carrying [excluded Canadian products](/sources/csms-canada-import-exclusions.md)
  reject with **886 – HTS PROHIBITED FOR CO**. The same codes also reject at
  cargo release (335) and FTZ admission (239) — see
  [Cargo Release Filing](/ace-filing/cargo-release.md).
- **Section 301 China exclusions re-mapped** (91 FR 56538 and 91 FR 64211;
  CSMS # 69990649, updated by # 70261629): five 9903.88.69 exclusions now
  name the post-2026-07-01 statistical lines. Notes 20(vvv)(i)(4)–(6) map to
  8413.91.9039/9046/9059/9099, (iv)(4) to 3926.90.9915/9920, and the fifth,
  (i)(20), to **8479.90.9591** (formerly 8479.90.9596). ACE accepted the
  first four from **2026-09-23 noon** and the fifth from **2026-10-23
  6 p.m.** For entries from 07-01 that paid Section 301 China duties before
  ACE could accept the exclusion, file a **PSC** to get the refund, or a
  protest if the PSC window has closed. USTR has since extended **all 178
  remaining China exclusions through 2027-01-09 11:59 p.m. ET**
  ([91 FR 72610](https://www.federalregister.gov/d/2026-22925); ACE records
  via HSU 2627, CSMS # 70435061).
- **Foreign-IOR enhancement** (CERT 2026-11-12, **PROD 2027-01-05**;
  CSMS # 70409426, # 70449794). It implements the
  [foreign-IOR IFR](/sources/ifr-foreign-importers-of-record.md). Draft
  **rev 112** adds three fields to the **15-record**: **U.S. Importer of
  Record Indicator**, **Broker Acting as IOR Indicator** and **Principal on
  Power of Attorney**. The ES Query (v28), the Error Dictionary and
  the cargo-manifest/in-bond/entry-status query are updated to match.
  Error Dictionary **v57** (CERT 2026-12-03, PROD 2027-01-05;
  CSMS # 70573802) adds validation **895 — US IOR RECORD INDICATOR
  MISSING** and rewords **888 — US IOR RECORD MISSING**. The
  rules for the three fields, which also appear on Form 3461, come from
  CSMS # 70381183:
  - **U.S. IOR = Y** when the IOR, or the principal where a broker acts as
    IOR, meets 19 CFR 110.2.
  - **Acting on behalf of = Y** when the broker lists itself as both filer
    and IOR for a principal.
  - **Principal on POA** is required when a **non-CTPAT broker** acts as
    IOR. It is the principal's IOR number, linked to its 5106.
  - The rule has ACE **reject** a foreign IOR filing without CTPAT
    validation or a CTPAT broker, and a non-CTPAT broker-as-IOR filing that
    omits the principal. Under CBP's **phased enforcement**
    (CSMS # 70652318, 2026-12-11), the U.S./foreign IOR declaration is
    required from 2027-01-05 but ACE returns **warnings instead of rejects
    until 2027-05-05**. The message does not list which validations are
    downgraded, so treat every foreign-IOR error as a hard reject from
    2027-05-06 and fix warnings as they appear.
- **Section 232 polysilicon minimum import prices** (CSMS # 70422566). Two
  new duty computation codes go into **Appendix F**:
  - **L** is a specific tariff equal to the difference between the entered
    value and the minimum import price. The tariff is zero when the per-unit
    value is at or above the floor.
  - **M** is a specific tariff equal to the applicable minimum import
    price.

  The duties have been live since **2026-12-04** under production
  headings **9903.45.40–.53** (CSMS # 70580692). Each covered line reports
  an ad valorem heading (9903.45.40–.42) **and** a minimum-import-price
  heading:
  - **9903.45.43–.46** (importer certifies the first unaffiliated U.S.
    sale will be at or above the floor): the duty is total minimum import
    price minus entered value, or zero at or above the floor.
  - **9903.45.47–.50** (no certification): the floor itself is the
    specific rate.

  Report the unit of measure (kg or watts) on both the Chapter 28/38/85
  line and the Chapter 99 line. CBP's example: 1,000 W of cells entered at
  $200 is $0.20/W against a $0.22/W floor, so the duty is $220 − $200 =
  **$20**. Rates and scope are in
  [Tariff Actions](/tariff/tariff-actions-2025-2026.md).
- **Rev 106–107** (2025) carried the FY26 customs user-fee adjustments and
  Global Business Identifier "Test" renaming.

# Responses and Warnings

- **[Entry Summary Status Notification (UC), v30](/sources/catair-entry-summary-status-notification-uc.md)**
  (2025-06) — the unsolicited output messages ACE sends as processing
  conditions change (additional information required, rejections, CBP review
  statuses). Filers need to consume these, not just the synchronous AX
  response.
- **[ACE Error Dictionary — Entry Summary, v54 current](/sources/catair-entry-summary-error-dictionary.md)**
  (posted 2026-09-22) — ~1,000 condition codes with explanations;
  what a reject actually means. Recent additions tracked through CSMS: **864 – PSC NOT
  ALLOWED – REFUND REQUESTED** (V44, blocks a PSC while an
  [IEEPA/CAPE refund](/tariff/ieepa-refunds-cape.md) is in process);
  **F865 – HTS NOT ALLOWED FOR IMPORTER** (V46); **F60D – LIC/CERT/PERM FOR
  HTS MISSING** (V48, USDA agricultural license type 14 on sugar/dairy quota
  HTS); **876** (V49, Section 232 auto-parts duty HTS filed without its
  paired non-duty HTS — the reject behind the rev 108 declaration code above);
  **F875 – IMPORTER INACTIVE FOR ENTRY PURPOSES** (v50, **live in production
  since 2026-07-16**), the entry-summary counterpart of
  [cargo release reject 333](/ace-filing/cargo-release.md) (both enforce the
  [EO 14411 IOR deactivation](/entry/right-to-make-entry.md)); **F866 /
  F861** (v51, enforced from **2026-07-18**) — the auto-parts offset-license
  validations (license present → the paired Ch. 99 duty must be zero; the
  license balance must cover the claimed offset); and **F883 – PSC NOT
  ALLOWED TO MODIFY IEEPA HTS** (v52, deployed to CERT and PROD
  **2026-08-21**; CSMS # 69635410) — blocks a PSC on an FTZ Entry Type 06
  that modifies an IEEPA HTS in any way, companion plumbing to error 864 in
  the [IEEPA/CAPE refund](/tariff/ieepa-refunds-cape.md) machinery;
  **F884 – EXEMPT HTS NOT ALLOWED FOR SECTION 338** (v53, CERT and PROD
  **2026-08-26**; CSMS # 69915227 as corrected by # 69941677) — rejects the
  9903.03.15 carve-out on a line without a dutiable
  [Section 338](/tariff/tariff-actions-2025-2026.md) Ch. 99 HTS; and the
  **v54** Entry Type 13 set (878–882, 867/868, 877, 885, B49 renamed —
  CSMS # 69915001), detailed in [Entry Type 13 Test](/entry/entry-type-13-test.md).
- **Entry Summary Query (v26)** returns **Liquidation Reason Code 36 ("CAPE")**
  on entries refunded through the [CAPE tool](/tariff/ieepa-refunds-cape.md).
- **[Appendix H — Census Warning Messages and Override Codes](/sources/catair-appendix-h-census-overrides.md)**
  (2008 edition, still posted) — trade-statistics validations fire warnings
  that must be resolved or overridden with the codes listed there.

# Related Filing Machinery

Duty payment for accepted summaries runs through
[statements](/ace-filing/statements-duty-payment.md); Entry Type 09
reconciliation through the [RE filing](/ace-filing/reconciliation.md); entry
number construction and duty computation formulas are in the
[reference appendices](/ace-filing/catair-reference-appendices.md).

# Citations

[1] [Entry Summary Create/Update (AE/AX), rev 108 (superseded)](/sources/catair-entry-summary-ae-ax-rev-108.md)
[2] [Entry Summary Create/Update (AE/AX), rev 109 — 2025-11 edition (superseded)](/sources/catair-entry-summary-ae-ax-rev-109.md)
[3] [Entry Summary Status Notification (UC), v30](/sources/catair-entry-summary-status-notification-uc.md)
[4] [Appendix H — Census Warning Override Codes](/sources/catair-appendix-h-census-overrides.md)
[5] [ACE Error Dictionary — Entry Summary, v54 current](/sources/catair-entry-summary-error-dictionary.md)
[6] [ACE Error Dictionary — Entry Summary, v50 draft (superseded)](/sources/catair-entry-summary-error-dictionary-v50-draft.md)
[7] [CSMS # 69268077 — F875 deployed to production 2026-07-16](https://content.govdelivery.com/accounts/USDHSCBP/bulletins/420f26d)
[8] [CSMS # 69271650 — F866/F861 offset-license validations, 2026-07-18](https://content.govdelivery.com/accounts/USDHSCBP/bulletins/41e30a7)
[9] [CSMS # 69252300 — copper smelt & cast reporting, effective 2026-07-30](https://content.govdelivery.com/accounts/USDHSCBP/bulletins/420b4cc)
[10] [CSMS # 69711865 — copper F794 turns fatal 2026-09-14](https://content.govdelivery.com/accounts/USDHSCBP/bulletins/427b7f9)
[11] [CSMS # 69668138 — order of reporting for multiple HTS with Ch. 98/99](https://content.govdelivery.com/accounts/USDHSCBP/bulletins/4270d2a)
[12] [CSMS # 69635410 — error dictionary v52 adds F883](https://content.govdelivery.com/accounts/USDHSCBP/bulletins/4268d52)
[13] [Entry Summary Create/Update (AE/AX), rev 111 — current](/sources/catair-entry-summary-ae-ax-rev-111.md)
[14] [CSMS # 69915041 — CATAIR ES v110 (FY27 user fees) and v111 (ET13)](https://content.govdelivery.com/accounts/USDHSCBP/bulletins/42ad1a1)
[15] [CSMS # 69941677 — error dictionary v53 adds F884 (corrects # 69915227)](https://content.govdelivery.com/accounts/USDHSCBP/bulletins/42b39ad)
[16] [CSMS # 69915001 — error dictionary v54, Entry Type 13 errors](https://content.govdelivery.com/accounts/USDHSCBP/bulletins/42ad179)
[17] [Canada Import Exclusions (CSMS # 70050970) — error 886](/sources/csms-canada-import-exclusions.md)
[18] [CSMS # 69990649 — Section 301 China conforming amendment](https://content.govdelivery.com/accounts/USDHSCBP/bulletins/42bf8f9)
[19] [CSMS # 70261629 — updated Section 301 China conforming amendment (fifth exclusion)](https://content.govdelivery.com/accounts/USDHSCBP/bulletins/4301b7d)
[20] [CSMS # 70086122 — CATAIR ES posted with FY27 user fees, effective 2026-10-01](https://content.govdelivery.com/accounts/USDHSCBP/bulletins/42d6dea)
[21] [CSMS # 70526129 — ES CATAIR rev 113: new auto-parts offset license format, PROD 2026-12-17](https://content.govdelivery.com/accounts/USDHSCBP/bulletins/43424b1)
[22] [CSMS # 70409426 — foreign-IOR CATAIRs and error dictionaries, PROD 2027-01-05](https://content.govdelivery.com/accounts/USDHSCBP/bulletins/4325cd2)
[23] [CSMS # 70449794 — cargo manifest/in-bond/entry status query guide for the foreign-IOR enhancement](https://content.govdelivery.com/accounts/USDHSCBP/bulletins/432fa82)
[24] [CSMS # 70381183 — new 3461/7501 data fields under the foreign-IOR IFR](https://content.govdelivery.com/accounts/USDHSCBP/bulletins/431ee7f)
[25] [IFR — Heightened Requirements for Foreign Importers of Record (FR 2026-22735)](/sources/ifr-foreign-importers-of-record.md)
[26] [CSMS # 70422566 — polysilicon minimum import price testing; Appendix F codes L and M](https://content.govdelivery.com/accounts/USDHSCBP/bulletins/4329026)
[27] [CSMS # 70435061 — HSU 2627: Section 301 China exclusion extensions](https://content.govdelivery.com/accounts/USDHSCBP/bulletins/432c0f5)
[28] [CSMS # 70573802 — ACE Error Dictionary v57: 895 added, 888 updated, PROD 2027-01-05](https://content.govdelivery.com/accounts/USDHSCBP/bulletins/434deea)
[29] [CSMS # 70652318 — flexibility for initial implementation of the foreign-IOR IFR](https://content.govdelivery.com/accounts/USDHSCBP/bulletins/436119e)
[30] [CSMS # 70580692 — Section 232 polysilicon filing guidance, headings 9903.45.40–.53](https://content.govdelivery.com/accounts/USDHSCBP/bulletins/434f9d4)
