---
type: Regulatory Change
title: Regulatory Watch
description: Rolling record of recent operative CBP/CSMS announcements affecting this bundle — newest first; entries leave the list once fully absorbed into concepts and no longer time-critical.
tags: [watch, csms, monitoring]
timestamp: 2026-12-15T18:00:00Z
---

Dated one-liners of recent regulatory and operational announcements — mostly
from CBP's **Cargo Systems Messaging Service (CSMS)** — that affect the
knowledge in this bundle. This page tracks *the world changing*;
[log.md](/log.md) tracks *this bundle changing*. An entry is pruned once its
content is fully reflected in the concepts it names and its dates have passed.
Messages are cited as `CSMS # <number>` with their public GovDelivery
bulletin.

# Watch List

## 2027-01-05 → 05-06 — Foreign-IOR rule: live 01-05 with phased enforcement, hard rejects after 05-05

The EO 14411 §2 interim final rule
([91 FR 69977, CBP Dec. 26-19](/sources/ifr-foreign-importers-of-record.md),
published 2026-11-06) takes effect **2027-01-05**:

- A new **19 CFR Part 110** defines **U.S. vs. foreign IOR**. A U.S.
  entity must be U.S. organized and located, and either at least 51% owned
  and controlled by citizens or LPRs, or own significant U.S. real
  property.
- A **foreign IOR** may make formal or **ET11/12/13** informal entry only
  if it is **CTPAT-validated** or uses a **CTPAT-validated broker**.
- Every entry and summary **declares U.S.-IOR status**. A non-CTPAT broker
  acting as IOR names the principal on the POA.
- **ACE:** three new 3461/7501 fields from 2027-01-05 (CSMS # 70381183).
  The ES rev 112 15-record and Cargo Release v41.1 SE-20 drafts have been
  in CERT since 2026-11-12 (CSMS # 70409426, # 70449794). Error Dictionary
  **v57** adds **895** (U.S. IOR record indicator missing) and rewords
  **888**; PROD 2027-01-05 ([CSMS # 70573802](https://content.govdelivery.com/accounts/USDHSCBP/bulletins/434deea)).
- **Flexibility announced 2026-12-11** ([CSMS # 70652318](https://content.govdelivery.com/accounts/USDHSCBP/bulletins/436119e)). The
  rule text and the 01-05 effective date are unchanged, but:
  - **Phased enforcement:** the U.S./foreign IOR declaration is still
    required from 01-05, but ACE issues **warnings instead of rejects
    until 2027-05-05**.
  - **Temporary broker exemption:** a foreign IOR may use a broker that is
    **CTPAT certified**, not only CTPAT validated. CBP will announce a
    cutoff date by which the broker must have applied to CTPAT. No date
    was posted on cbp.gov as of 2026-12-15.
- **Brokers:** must verify each client's U.S.-IOR status (§ 111.29(a)(2)).
  Delayed-compliance requests close 2027-01-05, and **everyone must comply
  by 2027-05-06**, with no further extensions
  ([CSMS # 70614528](https://content.govdelivery.com/accounts/USDHSCBP/bulletins/4357e00)). Comments are due 2027-01-05.
- **Deferred:** the outright informal-entry ban, which CBP will monitor
  and may adopt in the final rule, the bond and asset minimums, and the
  penalty floor.

Also under EO 14411:

- **IOR voiding** has been live since 2026-09-18
  ([91 FR 53627](/sources/notice-ior-data-accuracy.md)).
- The **supply-chain disclosure ANPRM** comment period was extended to
  **2027-01-15** ([91 FR 76652](https://www.federalregister.gov/d/2026-24149);
  [ANPRM](/sources/anprm-supply-chain-visibility.md)).

Reflected in [EO 14411](/enforcement/eo-14411-enforcement.md),
[Right to Make Entry](/entry/right-to-make-entry.md),
[Entry Types](/entry/entry-types.md),
[Entry Type 13 Test](/entry/entry-type-13-test.md),
[Customs Bonds](/entry/bonds.md),
[Entry Summary Filing](/ace-filing/entry-summary-filing.md),
[Cargo Release Filing](/ace-filing/cargo-release.md) and
[5106 / MID](/ace-filing/importer-manufacturer-ids.md). Status: **watch**.
Look for the CSMS that sets the broker CTPAT-application cutoff and says
how long the certified-broker exemption lasts.

Watch for:
- the final version of the ES and cargo release CATAIRs before 01-05;
- CBP guidance on whether the emailed **IMDW** is covered (the rule names
  only 3461/7501 filings);
- the final rule and any informal-entry ban;
- a separate bond, asset or penalty-floor rule;
- the ANPRM's follow-on NPRM.

## 2026-12-04 — Section 232 polysilicon duties live: ad valorem plus minimum import price

Proclamation 11052 duties have applied since **2026-12-04**, and CBP's
filing guidance ([CSMS # 70580692](https://content.govdelivery.com/accounts/USDHSCBP/bulletins/434f9d4)) confirms the production
headings **9903.45.40–.53**, which are in 2026HTSRev24. Each covered line
carries **two** Chapter 99 numbers:

- an **ad valorem** duty of 15% (10% for UK goods; 15% combined with the
  column 1 rate for the EU, Japan, South Korea, Switzerland, Liechtenstein
  and Taiwan); and
- a **minimum import price** duty: $21/kg polysilicon, $100/kg ingots and
  doped wafers, $0.22/W cells, $0.38/W modules.

The anti-stockpiling import ban ended the same day. Commerce published HTS
clarifications ([91 FR 79933](https://www.federalregister.gov/d/2026-24712))
and onshoring-agreement procedures
([91 FR 80146](https://www.federalregister.gov/d/2026-24863)). Reflected in
[Tariff Actions 2025–2026](/tariff/tariff-actions-2025-2026.md) and
[Entry Summary Filing](/ace-filing/entry-summary-filing.md). Status:
**absorbed**.

## 2026-12-17 — Auto-parts offset license: new format

ES CATAIR draft **rev 113** gives the 54-record type 11 (Auto Parts Offset
License) a new 11-character alphanumeric format. It reached CERT on
2026-12-03 and goes to **PROD on 2026-12-17** (CSMS # 70526129). Reflected
in [Entry Summary Filing](/ace-filing/entry-summary-filing.md). Status:
**absorbed**. Prune after 12-17.

## 2026-10-22 → 2027-01-20 — Postal compliance cliff extended; ET13 PGA data optional; permanent regime proposed

Three Federal Register actions that never appeared in CSMS (caught by the
new Federal Register poll, 2026-11-04):

- **Compliance date extended** ([91 FR 66638](/sources/rule-postal-compliance-extension.md),
  2026-10-22): mail subject to PGA requirements or Ch. 98/99 duties, or
  claiming Ch. 98/FTA duty-free treatment, can stay on the IMDW until
  **2027-01-20** (was 2026-10-22).
- **ET13 accepts incomplete PGA data** ([91 FR 66707](/sources/notice-entry-type-13-modification.md),
  effective 2026-10-22). This is temporary, and its end will be announced
  in the Federal Register.
- **Low-Value Shipments NPRM** ([91 FR 64532](/sources/nprm-low-value-shipments.md),
  2026-10-08): the permanent regime. It covers electronic, bonded ET11; ET13
  replacing the IMDW; Ch. 99 goods informally enterable up to $2,500;
  blanket formal-entry authority; S10 tracking number on manifests;
  15-day abandonment of unentered mail; and $1,000 minimum bond damages.
  **Comments close 2026-12-07.**

Reflected in [Postal Informal Entry](/entry/postal-informal-entry-imdw.md),
[De Minimis Suspension](/entry/de-minimis-suspension.md),
[Entry Type 13 Test](/entry/entry-type-13-test.md) and
[Customs Bonds](/entry/bonds.md). Status: **absorbed**. Watch the 12-07
comment deadline, the final rule, the notice ending the PGA allowance, and
any further extension before 2027-01-20.

## 2026-10-26 — Bond conditions gain an outbound-data clause (CBP Dec. 26-15)

The rail export manifest final rule (91 FR 55224 / 55227, published
2026-08-26) took effect in 19 CFR on **2026-10-26**. New §123.93 requires
rail export manifest data 24 hours before departure (initial filing) and 2
hours before (full manifest). The rule also amends **all three bond
conditions** (§§113.62(k)(3), 113.63(g)(2), 113.64(d)(2)): a principal or
carrier that transmits advance outbound data agrees to file it correctly
and on time, with **$5,000 liquidated damages per violation**. The export
side is out of scope; the bond change is reflected in
[Customs Bonds](/entry/bonds.md). Status: **absorbed**. Truck export
manifest is still at the test stage (CSMS # 70005765, dismissed 2026-09-28).

## 2026-09-29 — WROs on Indonesian palm oil

CBP issued WROs against palm oil and derivatives from **Mitra Aneka
Rezeki** and **Hardaya Inti Plantation**, bringing the total to 60 WROs and
eight Findings (CSMS # 70061795). Reflected in
[Forced Labor Enforcement](/enforcement/forced-labor.md). Status:
**absorbed**. Derivatives reach cosmetics, soaps and food, so supplier
mapping matters for those categories.

## 2026-10-01 — FY27 customs user fees

COBRA user fees are adjusted for inflation (General Notice 91 FR 48398) for
importations from **2026-10-01**, as carried in Entry Summary CATAIR rev 110
(CSMS # 69915041): informal MPF (automated) **$2.77**, formal MPF
**$34.58–$670.86**, **Dutiable Mail Fee $7.61**, and manual surcharge $4.15.
The broker permit user fee goes from $185.38 to **$190.88**
(CSMS # 69847323), payable for 2027 by **2027-01-29** (91 FR 67594). Reflected in
[Entry Summary Filing](/ace-filing/entry-summary-filing.md). Status:
**absorbed**. The new amounts are live from 2026-10-01, and ES CATAIR with them is in Current Capabilities (CSMS # 70086122). The FY28 adjustment will land around 2027-07/08.

## 2026-08-22 → 10-30 — Section 338 on Canada: duties, rescopes, exclusion

First-ever use of Section 338 (19 U.S.C. 1338), in four steps so far:

- **2026-08-22:** 50% additional duties on certain Canadian alcoholic
  beverages, dairy and motor vehicles (Proclamations 11046–11048; headings
  9903.03.12–.16; CSMS # 69606660), after the 08-19 → 08-22 suspension
  (Proclamation 11056). Reporting order puts 338 between 301 and 232
  (CSMS # 69668138).
- **2026-09-15:** rescoped by Proclamations 11064/11065. The alcohol and
  motor-vehicle lists gain 122 lines and lose 10, and the 9903.03.15
  carve-out is limited to dairy goods, enforced by **F884**
  (CSMS # 69851916, # 69941677; HSU 2624).
- **2026-09-29 12:01 a.m. ET:** Proclamations 11061–11063 **exclude from
  importation** packaged alcohol, whey/certain sugars, and motorcycles over
  800 cc. The goods are barred from FTZs, warehouses and in-bond, and ACE
  rejects them with **335** (release), **239** (FTZ) and **886**
  (summary), cancelling unreleased entries (CSMS # 70050970, # 70050117).
- **2026-10-30:** second rescope of the motor-vehicle list (9903.03.14),
  which gains 100 lines and loses 22, mostly packaging, plywood and some
  machinery (Proclamation of 2026-10-23, CSMS # 70314289).

Reflected in [Tariff Actions 2025–2026](/tariff/tariff-actions-2025-2026.md),
[Cargo Release Filing](/ace-filing/cargo-release.md) and
[Entry Summary Filing](/ace-filing/entry-summary-filing.md); lists archived
as [Section 338](/sources/csms-section-338-canada.md) and
[import-exclusion](/sources/csms-canada-import-exclusions.md) sources.
Status: **absorbed**. The scope now shifts every few weeks, mostly by
expanding, so always use the latest list. 886 had not appeared in a
published error dictionary as of the last check; cbp.gov blocked the
2026-11-04 recheck.

## 2026-09-24 → 12-04 — Polysilicon: stockpiling import ban

The ban ends as the duties start (see the 12-04 entry above). Commerce's Temporary Final Rule under Section 232 Proclamation 11052
(91 FR 51975; FR 2026-19537) lets Commerce bar an IOR that it flags for
importing far above its historic volumes, or a new IOR above the weekly
limits, from entering covered polysilicon products **until 2026-12-04**.
Warehousing is allowed, and waivers go through Commerce (CSMS # 69994928).
Noted in [Tariff Actions 2025–2026](/tariff/tariff-actions-2025-2026.md).
Status: **absorbed**. Prune once the 12-04 duties entry is settled.

## 2026-09-23 — Section 301 China exclusions re-mapped to new stat lines

USTR's conforming amendments (91 FR 56538, then 91 FR 64211) point five
9903.88.69 exclusions at the 2026-07-01 statistical lines (8413.91.90xx pump
parts, 3926.90.99xx plastics, and 8479.90.9591). ACE accepted the first four
from 2026-09-23 noon and the fifth from 2026-10-23 6 p.m. Entries from 07-01
that paid 301 duties in the meantime can be refunded by **PSC**
(CSMS # 69990649, # 70261629). USTR then extended **all 178 remaining
China exclusions through 2027-01-09**
([91 FR 72610](https://www.federalregister.gov/d/2026-22925); HSU 2627,
CSMS # 70435061). Reflected in
[Entry Summary Filing](/ace-filing/entry-summary-filing.md) and
[Tariff Actions](/tariff/tariff-actions-2025-2026.md). Status:
**absorbed**. The refund depends on the PSC window, which is time-critical.
Watch for a further extension, or a lapse, at **2027-01-09**.

## 2026-09-03 / 2027-02-09 — Section 232 reaches drones

Proclamation 11055 (91 FR 53699) takes effect for drones, docking stations
and certain parts: **100%** for heavy drones, docking stations and
thermal-imaging drones, **25%** for other drones, via headings
**9903.08.20–.26** (CSMS # 69738151; HSU 2623). From **2027-02-09** the 25%
extends to other drone parts. UK (10%) and EU/Japan/Korea/Swiss/Taiwan
(15% combined) headings exist but are "do not report until further
guidance". Reflected in
[Tariff Actions 2025–2026](/tariff/tariff-actions-2025-2026.md). Status:
**absorbed**. Watch for the reduced-rate headings to go live and for the
second stage.

## 2026-08-05 — Section 201 safeguard on quartz surface products

91 FR 50645 ("To Facilitate Positive Adjustment to Competition from Imports
of Quartz Surface Products") establishes a safeguard **quota**; ACE HTS
records via HSU 2620 (CSMS # 69578857, detail in # 69509193). Noted in
[Tariff Actions 2025–2026](/tariff/tariff-actions-2025-2026.md). Status:
**watch item only** — quota mechanics out of scope for parcel traffic.

## 2026-08-10 — Enhanced ACAS phased enforcement extended to 2027-05-01

The Enhanced Air Cargo Advance Screening IFR's phased enforcement period
(90 FR 52796; originally 2025-11-21 → 2026-11-21) is extended to
**2027-05-01** (CSMS # 69486540) — full ACAS enforcement for air carriers and
eligible filers slips ~6 months. Status: **watch item only** — no ACAS
concept in the bundle yet; air security filing rides at the carrier level
(see [Importer Security Filing](/ace-filing/importer-security-filing.md)).

## 2026-11-24 — "Flying Trucks" process terminated

CBP rescinds the legacy process that let express carriers present
truck-borne border cargo on **air manifests**, as violating 19 CFR 123.92
(truck eManifest required per actual crossing modality). 90-day transition;
termination effective **2026-11-24** (CSMS # 69657207). Status: **watch item
only** — no truck-manifest concept in the bundle, but express-consignment
routings that air-manifest trucked cargo (e.g. via Canadian airports) must
move to truck eManifest by the date.

## 2026-07-31 / 09-29 — Section 232 reaches patented pharmaceuticals

Proclamation 11020 (91 FR 18183) takes effect: up to **100% combined** duty on
patented pharmaceuticals and their ingredients (HTSUS Ch. 29/30) via headings
**9903.04.60–.69**, for products of **Annex III companies from 2026-07-31**
and **all other companies from 2026-09-29**. Reporting a Chapter 99 heading is
required from 2026-07-31 regardless of company — zero-duty **9903.04.61** in
the interim. Reduced rates: 15% for Japan/EU/South Korea/Switzerland/
Liechtenstein, **0% for the UK** (cut from 10% on the start date,
CSMS # 69415934). Generics excluded. Records loaded via HSU 2618.
Reflected in [Tariff Actions 2025–2026](/tariff/tariff-actions-2025-2026.md);
HTS list archived as a [source](/sources/csms-section-232-pharmaceuticals.md).
The **second stage took effect 2026-09-29**. 9903.04.61 is closed, and
Commerce's 91 FR 60360 added 9903.04.70 (clinical/R&D, 0%), defined the
9903.04.66 jurisdictions, and corrected Annexes I and IV (CSMS # 70054007;
HSU 2625). Status: **absorbed**. Watch for Annex III amendments and
onshoring-plan designations (9903.04.64/.65 had no eligible companies at
the time of writing).

## 2026-07-24 — Section 301: 10%–12.5% on 60 economies (forced labor)

USTR's Forced Labor Investigation Program action, effective with entries on or
after 2026-07-24 12:01 a.m. ET: headings **9903.05.20–.84** by economy —
**12.5%** for most (China, Hong Kong, Vietnam, Brazil…), **10%** for 17
(India, Mexico, Canada, UK…), threshold pairs for the EU/Japan/South
Korea/Switzerland/Taiwan. Carve-outs at 9903.05.90 prevent stacking on the
Section 232 metals/vehicles/wood/semiconductor programs; USMCA and CAFTA-DR
free-entry goods exempt; **in-transit window closed with entries before
2026-07-28**. Records loaded via HSU 2617. Reflected in
[Tariff Actions 2025–2026](/tariff/tariff-actions-2025-2026.md) and
[Forced Labor Enforcement](/enforcement/forced-labor.md); HTS list archived as
a [source](/sources/csms-section-301-forced-labor.md). Status: **absorbed** —
the breadth is the story; forced labor is now a duty question as well as an
admissibility one.

## 2026-07-28/29 — CPSC docs go production; ET13 flags go draft

The CPSC IG and PGA Flag Enforcement Table moved from *Draft Chapters* into the
production **PGA Message Set Documents** section (CSMS # 69368723), while a
*new* draft table added the **Entry Type 13** enforcement flag
(CSMS # 69379627) and the PE/PX prior-notice chapter gained ET13 guidance
(CSMS # 69379504). CPSC's advisory-only stance was also pinned down: ACE
accepts entries with no or partial CPSC data, but CPSC may reject the CPSC data
in an **SO message** and retains enforcement (CSMS # 69382435). Reflected in
[CPSC eFiling](/ace-filing/cpsc-efiling.md),
[PGA Message Set Filing](/ace-filing/pga-message-set.md), and
[Entry Type 13 Test](/entry/entry-type-13-test.md). Status: **absorbed** —
watch for the ET13 table leaving draft before the 2026-09-22 go-live.

## 2026-07-22 — Section 301: 25% on products of Brazil

USTR's first big Section 301 country action of the successor regime
(91 FR 45516): 25% on all Brazil products via heading 9903.05.01, exemptions
9903.05.02–.09 — including an **in-transit window that closes with entries on
2026-07-29**. Reflected in
[Tariff Actions 2025–2026](/tariff/tariff-actions-2025-2026.md); exemption
HTS list archived as a [source](/sources/csms-section-301-brazil.md). Status:
**absorbed**; the in-transit deadline is the time-critical part.

## 2026-07-24 / 09-22 — Entry Type 13 lands in ACE (CERT, then PROD)

The ET13 build (INT-057/CBP-290) deployed to Certification **2026-07-24**,
with production scheduled for **2026-09-22** (CSMS # 69289734, # 69298180).
The final pre-production specs followed: Entry Summary CATAIR rev 111
(CSMS # 69915041), error dictionary v54 with 878–885 (# 69915001), and
cargo release condition codes 334 added / 325 removed (# 69763204). All
were posted as current capabilities by 2026-09-24. CBP **confirmed the
go-live on 2026-09-22** and moved all the ET13 guides to production sections
(CSMS # 70076746). From 2026-10-15 cargo release also rejects ET13 filings
missing the invoice description (**336**, # 70188060). Reflected in
[Entry Type 13 Test](/entry/entry-type-13-test.md). Status: **absorbed**.
The test is live; watch for volume or scope changes and for the notice
ending it.

## 2026-07-30 / 09-14 — Copper smelt & cast reporting: mandatory, then enforced

Per Proclamation 11021, entry summary lines for copper articles under HTS
8544.42.10/.20/.90 and 8544.49.10 must report primary country of smelt and
country of cast from **2026-07-30** (CSMS # 69252300). From **2026-09-14**
ACE rejects summaries missing the copper 54 record with fatal **F794**
(CSMS # 69711865). Reflected in
[Entry Summary Filing](/ace-filing/entry-summary-filing.md). Status:
**upcoming** — prune after the enforcement date.

## 2026-07-16/18 — IOR auto-deactivation live; offset-license validations live

ACE now auto-deactivates IORs with no entry in 366 days ("Inactive for Entry
Purposes", 2026-07-16; CSMS # 69241265) and rejects their filings (cargo
release 333 / entry summary F875, error dictionary v50; CSMS # 69268077).
The Section 232 auto-parts offset license is validated from 2026-07-18
(F866/F861, v51; CSMS # 69271650). Reflected in
[Right to Make Entry](/entry/right-to-make-entry.md) and
[Entry Summary Filing](/ace-filing/entry-summary-filing.md). Status:
**absorbed**.

## 2026-07 — CPSC eFiling live; CPSC is advisory-only

CPSC's PGA Message Set went to production **2026-07-08**; CSMS # 69177694
clarifies CPSC will **not** reject entries for missing data (advisory flags
only). Reflected in [CPSC eFiling](/ace-filing/cpsc-efiling.md) and
[PGA Message Set](/ace-filing/pga-message-set.md).

## 2026-07-08 — CSMS # 69183472 — Updated Global Guidance for International Mail

CBP's operational guidance and the **official IMDW template** for the postal
informal entry process effective **2026-07-24**. Archived as a
[source](/sources/cbp-global-guidance-international-mail.md); reflected in
[Postal Informal Entry (IMDW)](/entry/postal-informal-entry-imdw.md).

## 2026-06 — Forced-labor operational guidance + Jordan WROs

CBP consolidated its 19 U.S.C. 1307 / UFLPA / CAATSA guidance
(CSMS # 68927213) and issued WROs on Jordan garment producers
(CSMS # 69031301). Captured in [Forced Labor Enforcement](/enforcement/forced-labor.md).

## 2026-04 → ongoing — IEEPA refunds via CAPE

Court-ordered refunds of invalidated IEEPA duties are processed through the
CAPE tool (launched 2026-04-20; reconciliation-flagged entries from 06-29;
warehouse-entry rule from 07-07). Captured in
[IEEPA Duty Refunds & the CAPE Tool](/tariff/ieepa-refunds-cape.md).

## 2026-04 → ongoing — Section 232 metals duties live

Proclamation 11021 (10–50% on aluminum/steel/copper, effective 2026-04-06),
Annex IV technical corrections, and Taiwan/MHDV modifications. Captured in
[Tariff Actions 2025–2026](/tariff/tariff-actions-2025-2026.md); covered-HTS
lists archived as a [source](/sources/csms-section-232-metals.md).

## Ongoing — recurring feeds folded into concepts

- **Harmonized System Updates (HSU 2607–2627):** ACE tariff-record loads,
  absorbed by the [HTS](/tariff/hts.md) JSON refresh. The ones that load a
  trade action (2621/2624 Section 338, 2623 Section 232 drones, 2625
  Section 232 pharma) are cited with that action. 2625 also moved CPSC
  flags (see [CPSC eFiling](/ace-filing/cpsc-efiling.md)). 2626 carried
  Section 232 metals records for producers committing to new U.S. steel or
  aluminum production (FR 2026-07987). 2627 carried the Section 301 China
  exclusion extensions to 2027-01-09.
- **Commodity quota bulletins** (cotton TRQ openings, etc.): out of scope
  for parcel traffic; now dropped by the feed filter.
- **Entry-summary error dictionary additions** (864, F865, F60D, 876, F875,
  F866/F861, F883, F884, the ET13 set — v54 current):
  [Entry Summary Filing](/ace-filing/entry-summary-filing.md).
- **PGA Message Set / flag-enforcement / error-dictionary revisions:**
  [PGA Message Set](/ace-filing/pga-message-set.md).

## 2026-02 → 2026-12 — AGOA / Haiti HOPE-HELP reauthorized

H.R.7148 extended duty-free treatment through **2026-12-31** with retroactive
refunds for the 2025-10-01 → 2026-02-03 lapse (CSMS # 68987884). Watch item
only — no preference-program concept in the bundle yet; revisit before the
December expiry.
