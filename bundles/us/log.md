# US Bundle Update Log

## 2026-12-28

* **Update**: Auto-refreshed the eCFR Title 19 XML to point-in-time 2026-12-22 (latest amendment 2026-12-07).

## 2026-12-21

* **Update**: Auto-refreshed the eCFR Title 19 XML to point-in-time 2026-12-17 (latest amendment 2026-12-07).

## 2026-12-15

* **Triage**: Worked the 12-item queue: 10 CSMS messages (2026-12-02 → 12-11) and 2 Federal Register documents. The headline is CBP's **flexibility for the foreign-IOR rule** ([CSMS # 70652318](https://content.govdelivery.com/accounts/USDHSCBP/bulletins/436119e), 2026-12-11; confirmed on cbp.gov the same week). The bundle said ACE would reject non-compliant foreign-IOR filings from 2027-01-05 and that only a CTPAT-validated broker would do.
  * **Phased enforcement:** the U.S./foreign IOR declaration is still required from 2027-01-05, but ACE issues warnings instead of rejects until **2027-05-05**.
  * **Temporary broker exemption:** a foreign IOR may use a **CTPAT certified** broker as well as a validated one. CBP has yet to announce the CTPAT-application cutoff date or how long the exemption lasts.
  * The rule text and effective date are unchanged. The reminder message (CSMS # 70614528) confirms that the 2027-05-06 broker deadline will not be extended.
  * **Error Dictionary v57** adds validation 895 and rewords 888, PROD 2027-01-05 (CSMS # 70573802).
  * Distilled into the [IFR stub](/sources/ifr-foreign-importers-of-record.md), EO 14411, Right to Make Entry, Entry Types, ET13, the De Minimis timeline, Entry Summary Filing and Cargo Release, with the [Regulatory Watch](/regulatory-watch.md) entry rewritten.
* **Triage, polysilicon**: CBP's filing guidance (CSMS # 70580692) confirms the production headings **9903.45.40–.53**, checked against 2026HTSRev24. The bundle described only the minimum-import-price duty with two floors. [Tariff Actions](/tariff/tariff-actions-2025-2026.md) now carries the full table: a separate 10–15% ad valorem duty, four floors ($21/kg, $100/kg, $0.22/W, $0.38/W, with modules newly in scope), the certified vs. uncertified heading pairs, and the stacking rules. [Entry Summary Filing](/ace-filing/entry-summary-filing.md) has the two-heading reporting rule and CBP's worked example. Two Commerce notices (91 FR 79933, 91 FR 80146) were verified via the FR API and cited.
* **Dismissed**:
  * Routine tariff-table housekeeping: HSU 2628 (non-expiring end dates, # 70574932) and HSU 2629 (2027 honey and mushroom assessment rates, # 70574968).
  * Out of scope: the Spring 2027 broker exam moved to 2027-05-05 (# 70630384, FR 2026-25197), the user fee airport list (FR 2026-24804), and the quarterly Schedule K port codes (# 70595063).
  * Outage noise: air manifest notification delays and their resolution (# 70594638, # 70596590).
  * Deny filters were added for "delays in outbound notifications", "schedule k" and "broker license exam" (CSMS), and for "user fee airports" and "customs broker's license examination" (FR).
* **Update**: Bumped the bundle-root `index.md` as-of date to 2026-12-15. A fresh CSMS poll and a Federal Register API check found nothing further from CBP through 2026-12-15.

## 2026-12-14

* **Update**: Auto-refreshed the eCFR Title 19 XML to point-in-time 2026-12-11 (latest amendment 2026-12-07).
* **Update**: Auto-refreshed the HTS JSON export to 2026HTSRev24 (Revision 24 (2026), 35,819 records). Official full-revision PDF refreshed to Revision 24 (2026) (Publication 5828).

## 2026-12-07

* **Update**: Auto-refreshed the eCFR Title 19 XML to point-in-time 2026-12-03 (latest amendment 2026-12-03).

## 2026-12-03

* **Update**: Added "Who Prepares the Entry and Collects the Duty" to [Postal Informal Entry (IMDW)](/entry/postal-informal-entry-imdw.md). The bundle didn't describe the pre-2025-08-29 model, in which a CBP officer prepared the entry and the recipient paid at the post office, so it couldn't answer whether USPS still collects duties. The new section is a three-row comparison drawn from the mail IFR's own account (FR 2026-12669) and the current 19 CFR 145.12(b) text. It notes as unconfirmed whether USPS still collects in residual cases.
* **Update**: Refreshed the [De Minimis Suspension](/entry/de-minimis-suspension.md) status snapshot, which still dated from 2026-07-03 and listed the EO 14324 QP spreadsheet as the postal pathway. It now shows the IMDW and ET13 pathways, the 2027-01-05 foreign-IOR and 2027-01-20 postal-compliance dates, and the NPRM. A new paragraph says $800 no longer marks a clearance line below $2,500 and quotes the 19 CFR 145.31(b) mail suspension, checked against the local eCFR copy. Bumped the bundle-root `index.md` as-of date from 2026-08-03 to 2026-12-02 after a Federal Register API check found no CBP documents after 2026-11-27 that bear on it.

## 2026-12-02

* **Triage**: Worked the 18-item queue: 15 CSMS messages (2026-11-05 → 11-25) and 3 Federal Register documents. The headline is the **foreign-IOR interim final rule** ([91 FR 69977, CBP Dec. 26-19](/sources/ifr-foreign-importers-of-record.md), published 2026-11-06, effective **2027-01-05**), which implements EO 14411 §2. The bundle still said no rule had appeared and that foreign IORs would lose informal entry on 2026-11-30.
  * The rule is narrower than the EO. A new **19 CFR Part 110** defines U.S. vs. foreign IOR. A foreign IOR may make formal or **ET11/12/13** entry only if it is CTPAT-validated or uses a **CTPAT-validated broker** (§ 141.21).
  * Every entry declares U.S.-IOR status (§ 141.22), and brokers must verify it (§ 111.29(a)(2); full compliance by 2027-05-06).
  * The outright informal-entry ban, the bond and asset minimums, and the penalty floor are **deferred**.
  * ACE plumbing: three new 3461/7501 fields with rejects from 01-05 (CSMS # 70381183), plus the ES rev 112 15-record and Cargo Release v41.1 SE-20 drafts in CERT since 11-12 (# 70409426, # 70449794).
  * The rule is distilled into EO 14411, Right to Make Entry, Entry Types, the De Minimis timeline, ET13 (which flags the IMDW's unclear status), Bonds, Entry Summary Filing, Cargo Release and 5106/MID, with a new [Regulatory Watch](/regulatory-watch.md) entry replacing the "pending" one.
* **Triage, other operative items**:
  * The **supply-chain ANPRM** comment period is extended to **2027-01-15** (91 FR 76652). The PDF is archived with the [ANPRM stub](/sources/anprm-supply-chain-visibility.md).
  * **Section 232 polysilicon duties start 2026-12-04**. They work through minimum import prices ($21/kg polysilicon, $0.22/W cells) and new Appendix F duty computation codes L and M (# 70422566). The production Ch. 99 headings were not confirmed: only simulated CERT lines exist, and nothing is in HTS Rev 23.
  * The **auto-parts offset license** gets a new 11-character format (ES rev 113, PROD 2026-12-17, # 70526129).
  * **HSU 2627** carries USTR's extension of all 178 Section 301 China exclusions to **2027-01-09** (91 FR 72610, verified via the FR API; # 70435061).
* **Dismissed**:
  * Already absorbed: the broker permit fee (# 70431575).
  * Admin and UI: Protest UI refresh (# 70449396), ACE deployment schedule (# 70475682), broker CE/TSR reminder (# 70373554), ACE Portal account mergers (# 70362316).
  * Out of scope: rail instruments-of-international-traffic reminder (# 70460453), softwood lumber assessment (# 70430751), Jones Act waiver extension (# 70435180), the truck export manifest test correction (FR C1-2026-19414), and the used-vehicle export DIS pilot renewal (FR 2026-22728).
  * Deny filters were added for "jones act" and "development and deployment schedule" (CSMS), and for "export manifest" and "used self-propelled vehicles" (FR).

## 2026-11-30

* **Update**: Auto-refreshed the eCFR Title 19 XML to point-in-time 2026-11-25 (latest amendment 2026-11-23).

## 2026-11-23

* **Update**: Auto-refreshed the eCFR Title 19 XML to point-in-time 2026-11-19 (latest amendment 2026-11-06).

## 2026-11-16

* **Update**: Auto-refreshed the eCFR Title 19 XML to point-in-time 2026-11-12 (latest amendment 2026-11-06).

## 2026-11-12

* **Update**: Auto-refreshed the eCFR Title 19 XML to point-in-time 2026-11-09 (latest amendment 2026-11-06).
* **Update**: Auto-refreshed the HTS JSON export to 2026HTSRev23 (Revision 23 (2026), 35,805 records). Official full-revision PDF refreshed to Revision 23 (2026) (Publication 5814).

* **Update**: Revocation checks are back. [CROSS](/regulations/cross-rulings.md) now documents **AMCROSS** (amcross.us), MetaPhase's mirror of CROSS with a documented, keyless API, as the route for programmatic search. Its `/related` graph shows which rulings revoke or modify a given ruling. The concept gives the checks to apply: the ruling's own status isn't reliable, edges are only as complete as CBP's metadata, check the mirror's reconciliation count, and confirm in CROSS and cite CROSS. `scripts/check_rulings.py` now checks existence against CROSS and revocations and modifications against AMCROSS, and warns "revocation status unverified" when AMCROSS doesn't hold a ruling or can't be reached.
* **Correction**: Since 2026-11-12 the CROSS search API (`/api/search`) requires a reCAPTCHA token and returns HTTP 403 to direct requests. The single-ruling endpoint (`/api/ruling/<number>`) is still open, but its revocation and modification link fields come back null. [CROSS](/regulations/cross-rulings.md) now says search goes through the web UI, and that revocation status has to be checked there by hand. `scripts/check_rulings.py` falls back to the single-ruling endpoint: a missing ruling is still an error, and an existing one is a "revocation status unverified" warning.
* **Addition**: An agent asked about duty drawback for postal and Type 13 entries found nothing. The regulations were in the eCFR copy, but no concept covered returns. New concept [Postal Returns, Refunds & Drawback](/entry/postal-returns-refunds-drawback.md) distills the custody line (19 U.S.C. 1558, § 158.45), undeliverable mail (§§ 145.5, 145.71), and Part 190 drawback (rejected, returned retail, and unused merchandise; proof of export by mail, § 190.74). It flags that no published procedure covers cancelling a broker-filed IMDW or ET13 entry for a parcel refused before delivery. [19 CFR](/regulations/cfr-title-19.md) gains Parts 158 and 190 in its table, and the IMDW and ET13 concepts link to the new page. Note: the CROSS search API now requires a reCAPTCHA token on every request ("Security parameters are missing"), so rulings precedent was not checked. The single-ruling endpoint still answers without one.

## 2026-11-09

* **Update**: Auto-refreshed the eCFR Title 19 XML to point-in-time 2026-11-05 (latest amendment 2026-10-29).

## 2026-11-04

* **Correction**: The bundle still said the postal formal-entry compliance cliff was **2026-10-22**. CBP extended it to **2027-01-20** that same day ([91 FR 66638](/sources/rule-postal-compliance-extension.md)) and simultaneously made complete PGA data optional on ET13 filings ([91 FR 66707](/sources/notice-entry-type-13-modification.md)). Neither was announced in CSMS, so the triage feed missed both. The fix is in [Postal Informal Entry](/entry/postal-informal-entry-imdw.md), [De Minimis Suspension](/entry/de-minimis-suspension.md), [Entry Type 13](/entry/entry-type-13-test.md), and the IFR and ET13 notice stubs.
* **Addition**: The **Low-Value Shipments NPRM** ([91 FR 64532](/sources/nprm-low-value-shipments.md), 2026-10-08; comments close 2026-12-07) proposes the permanent regime: electronic, bonded ET11 and ET13; ET13 replacing the IMDW; Ch. 99 goods informally enterable up to $2,500; blanket formal-entry authority; S10 tracking number on manifests; 15-day abandonment of unentered mail; and $1,000 minimum bond damages. It is distilled into the mail concepts and [Customs Bonds](/entry/bonds.md), and [Regulatory Watch](/regulatory-watch.md) has a new entry. All three FR PDFs are archived as sources.
* **Process**: To close the gap, a weekly Federal Register poll of CBP documents now feeds the same triage queue as CSMS. The 2026-07-01 backfill queued further CBP documents the bundle has not yet absorbed. Those include the Heightened Import Disclosures NPRM, the IOR-data accuracy notice, and the Customs-Enforcement Areas rule; they're pending triage.
* **Triage**: Worked the 8 Federal Register items left from the 2026-07-01 backfill. Two were operative and both implement [EO 14411](/enforcement/eo-14411-enforcement.md); neither appeared in CSMS. First, **IOR numbers with inaccurate 5106 data are voided from 2026-09-18**: the address, email, phone and EIN must be the IOR's own, and brokers need a POA directly with the IOR ([91 FR 53627](/sources/notice-ior-data-accuracy.md)). Second, the **supply-chain disclosure ANPRM** (comments close **2026-12-01**) covers foreign export documentation, MID replacement and mandatory GBIs, and marketplace and final-delivery-party identification ([91 FR 56408](/sources/anprm-supply-chain-visibility.md)). Both are distilled into EO 14411, [Right to Make Entry](/entry/right-to-make-entry.md) and [5106 / MID](/ace-filing/importer-manufacturer-ids.md). EO 14411 gains an "Implementation so far" section noting that no foreign-IOR rule has appeared ahead of the 2026-11-30 deadline. The broker permit fee due date (2027-01-29, 91 FR 67594) is folded into the FY27 watch entry. Already absorbed via CSMS: the PSC test modification (91 FR 41053). Dismissed as out of scope: Customs-Enforcement Areas (maritime anti-smuggling), Air Declaration Zone test (travelers), Philips origin final determination, and the CRTAP portal test. Deny filters were added for the last three patterns.

## 2026-11-02

* **Triage**: Worked the 15-message CSMS queue (2026-09-28 → 10-30) and reviewed the 19 CFR changes the weekly refreshes pulled in since September. **19 CFR:** the 2026-10-29 "latest amendment" is §4.94 (Malta added to the yacht cruising-license list, out of scope). The material change is **CBP Dec. 26-15**, effective 2026-10-26: the rail export manifest rule (new §123.93), which also adds a $5,000-per-violation outbound-data clause to all three bond conditions (§§113.62(k)(3), 113.63(g)(2), 113.64(d)(2)). That clause is now in [Customs Bonds](/entry/bonds.md). **CSMS:** [Entry Type 13](/entry/entry-type-13-test.md) is **confirmed live since 2026-09-22**, with all its guides moved to production (# 70076746). Cargo release error **336** (ET13 invoice description) applies from 10-15 (# 70188060), also in [Cargo Release](/ace-filing/cargo-release.md). The **Section 232 pharma second stage** took effect 09-29: 9903.04.61 closed, and 91 FR 60360 added 9903.04.70, defined the 9903.04.66 jurisdictions, and corrected the annexes (# 70054007, HSU 2625). The updated HTS list is archived in the [pharma source](/sources/csms-section-232-pharmaceuticals.md), whose stale UK-lag caution is removed. **Section 338** was rescoped again from 10-30 (9903.03.14 +100/−22, # 70314289), with the list archived in the [Section 338 source](/sources/csms-section-338-canada.md). Both actions were distilled into [Tariff Actions](/tariff/tariff-actions-2025-2026.md), and all 9903.04.60–.70 headings were verified against 2026HTSRev22. The **Section 301 China** re-mapping gained a fifth exclusion (8479.90.9591, 91 FR 64211, # 70261629), in [Entry Summary Filing](/ace-filing/entry-summary-filing.md). [Forced Labor](/enforcement/forced-labor.md) gains the **Indonesian palm oil WROs** (# 70061795), and [CPSC eFiling](/ace-filing/cpsc-efiling.md) gains HSU 2625's CP2 → CP1 flag change on batteries, lighters, vapes, fireworks and mattresses. [Regulatory Watch](/regulatory-watch.md) is refreshed: the ET13 go-live is closed out, the 338/pharma/301 entries updated, and new entries added for the bond clause and the palm oil WROs. Error 886 is still unconfirmed in a published dictionary; cbp.gov returned 403 on the recheck. Dismissed as routine: ACH-refund verification step and Financial Transactions tab (ACE Portal), deployment-schedule pointer, the 10-28/29 erroneous-statement incident, and the outbound-notification delay plus its resolution (deny filter added for "resolved:").
* **Update**: Auto-refreshed the eCFR Title 19 XML to point-in-time 2026-10-29 (latest amendment 2026-10-29).
* **Update**: Auto-refreshed the HTS JSON export to 2026HTSRev22 (Revision 22 (2026), 35,805 records). Official full-revision PDF refreshed to Revision 22 (2026) (Publication 5808).

## 2026-10-26

* **Update**: Auto-refreshed the eCFR Title 19 XML to point-in-time 2026-10-22 (latest amendment 2026-08-26).

## 2026-10-19

* **Update**: Auto-refreshed the eCFR Title 19 XML to point-in-time 2026-10-15 (latest amendment 2026-08-26).

## 2026-10-12

* **Update**: Auto-refreshed the eCFR Title 19 XML to point-in-time 2026-10-08 (latest amendment 2026-08-26).
* **Update**: Auto-refreshed the HTS JSON export to 2026HTSRev21 (Revision 21 (2026), 35,805 records). Official full-revision PDF refreshed to Revision 21 (2026) (Publication 5802).

## 2026-10-05

* **Update**: Auto-refreshed the eCFR Title 19 XML to point-in-time 2026-10-01 (latest amendment 2026-08-26).
* **Update**: Auto-refreshed the HTS JSON export to 2026HTSRev20 (Revision 20 (2026), 35,805 records). Official full-revision PDF refreshed to Revision 20 (2026) (Publication 5798).

## 2026-09-28

* **Triage**: Worked the 25-message CSMS queue (2026-09-01 → 09-28). This came after a four-week gap: the update-sources workflow failed every run from 2026-09-07 because the eCFR full-title endpoint began requiring compressed responses (HTTP 406), which also blocked the CSMS poll. It's fixed, and the eCFR/HTS refresh above is the catch-up. The headline is **Canada escalates from Section 338 duties to import exclusions**: from **2026-09-29** Proclamations 11061–11063 bar packaged alcohol, whey/certain sugars, and motorcycles over 800 cc of Canada from entry, FTZ, warehouse and in-bond, with new rejects 335/239/886 (CSMS # 70050970, # 70050117). A new [source stub](/sources/csms-canada-import-exclusions.md) archives the three annexes. The Section 338 lists were rescoped 2026-09-15 (+122/−10 lines, 9903.03.15 carve-out limited to dairy, F884; # 69851916), and the [Section 338 source](/sources/csms-section-338-canada.md) gains the modified list. **Section 232 reaches drones** from 2026-09-03 (Proclamation 11055, 9903.08.20–.26: 100% thermal-imaging/heavy, 25% other; second stage 2027-02-09; # 69738151). All new Chapter 99 headings were live-verified against 2026HTSRev19. These land in [Tariff Actions](/tariff/tariff-actions-2025-2026.md), along with the polysilicon stockpiling ban (watch-only, # 69994928). [Entry Summary Filing](/ace-filing/entry-summary-filing.md) moves to **CATAIR rev 111** (new [stub](/sources/catair-entry-summary-ae-ax-rev-111.md); rev 108/109 marked superseded), carrying the **FY27 user fees from 2026-10-01** (informal MPF $2.77, dutiable mail fee $7.61; # 69915041). It also gains error dictionary v53 F884 and **v54** (XLSX fetched from cbp.gov), plus the Section 301 China 9903.88.69 re-mapping with its PSC refund route (# 69990649). [Entry Type 13](/entry/entry-type-13-test.md) gains its production specs (SFP issuer, 50AN manifest ID, Final Delivered To Party, errors 878–885; # 69915001, # 69763204). [Cargo Release](/ace-filing/cargo-release.md) gains 334/335. [PGA Message Set](/ace-filing/pga-message-set.md) notes the Appendix PGA/APHIS IG move to production (# 69988954). [Regulatory Watch](/regulatory-watch.md) consolidates the Section 338 entry and adds FY27 fees, drones, polysilicon and the 301 re-mapping. HSUs 2621/2623/2624 are cited with their actions. Dismissed as routine or out of scope: HSU 2622 (honey/beef quota), FTZ error 238, broker CE deadline and org-license portal, deployment-schedule pointer, ACE Portal SMS login, AESTIR Nauru rename, survey reminder, and the truck export-manifest test. Deny filters were added for ACE feedback surveys, AESTIR, and export manifests.
* **Update**: Auto-refreshed the eCFR Title 19 XML to point-in-time 2026-09-24 (latest amendment 2026-08-26).
* **Update**: Auto-refreshed the HTS JSON export to 2026HTSRev19 (Revision 19 (2026), 35,804 records). Official full-revision PDF refreshed to Revision 19 (2026) (Publication 5792).

## 2026-08-31

* **Triage**: Worked the 22-message CSMS queue (2026-08-03 → 08-31). The headline is **Section 338 goes live on Canada** — the first-ever use of 19 U.S.C. 1338: Proclamations 11046–11048 impose 50% additional duties on certain Canada goods (alcoholic beverages, dairy, motor vehicles) via headings 9903.03.12–.16, suspended 2026-08-19 → 08-22 by Proclamation 11056 and applying to entries from 2026-08-22 (CSMS # 69606660) — new [source stub](/sources/csms-section-338-canada.md) with the HTS list, distilled into [Tariff Actions](/tariff/tariff-actions-2025-2026.md); all five headings live-verified against 2026HTSRev17. CBP's multi-HTS **reporting-order guidance** now slots Section 338 between 301 and 232 (# 69668138) — captured in [Entry Summary Filing](/ace-filing/entry-summary-filing.md), which also gains the copper smelt/cast **F794 fatal enforcement from 2026-09-14** (# 69711865) and **error dictionary v52** with F883 (PSC cannot modify IEEPA HTS on FTZ type 06, deployed 2026-08-21, # 69635410; v52 XLSX fetched from cbp.gov). The **UK pharma 0%** (9903.04.63) is now in the published schedule per Rev17 — the Rev14-era caution in [Tariff Actions](/tariff/tariff-actions-2025-2026.md) is resolved (HSU 2619, # 69440938). A **Section 201 quartz surface products quota** started 2026-08-05 (91 FR 50645, HSU 2620 # 69578857) — noted as watch-only. [Entry Summary in ACE](/entry/entry-summary-ace.md) gains the **PSC ACH-only payment rule** from 2026-08-05 (91 FR 41053, # 69428352); [Entry Type 13](/entry/entry-type-13-test.md) gains the revised draft Cargo Release CATAIR/condition codes for the 2026-09-22 production deployment (# 69498185). Watch-only entries added for the **Enhanced ACAS enforcement extension to 2027-05-01** (# 69486540) and the **"Flying Trucks" termination 2026-11-24** (# 69657207); the expired APHIS PIS watch entry pruned. Dismissed as routine/out-of-scope: ACE survey + reminder (deny filter added), AESTIR 802 export code, rail EEM final rule (export), drawback FD07 pair, ACH-refund report reminder, deployment-schedule pointer, and three resolved-incident notices.
* **Update**: Auto-refreshed the eCFR Title 19 XML to point-in-time 2026-08-28 (latest amendment 2026-08-26).
* **Update**: Auto-refreshed the HTS JSON export to 2026HTSRev17 (Revision 17 (2026), 35,796 records). Official full-revision PDF refreshed to Revision 17 (2026).

## 2026-08-24

* **Update**: Auto-refreshed the eCFR Title 19 XML to point-in-time 2026-08-20 (latest amendment 2026-08-12).

## 2026-08-17

* **Update**: Auto-refreshed the eCFR Title 19 XML to point-in-time 2026-08-13 (latest amendment 2026-08-12).
* **Update**: Auto-refreshed the HTS JSON export to 2026HTSRev16 (Revision 16 (2026), 35,791 records). Official full-revision PDF refreshed to Revision 16 (2026) (Publication 5780).

## 2026-08-10

* **Update**: Auto-refreshed the eCFR Title 19 XML to point-in-time 2026-08-06 (latest amendment 2026-07-24).
* **Update**: Auto-refreshed the HTS JSON export to 2026HTSRev15 (Revision 15 (2026), 35,789 records). Official full-revision PDF refreshed to Revision 15 (2026).

## 2026-08-03

* **Triage**: Worked the 13-message CSMS queue (2026-07-23 → 08-02). Two major tariff actions landed. **Section 232 reaches patented pharmaceuticals**: Proclamation 11020 effective 2026-07-31 for Annex III companies and 2026-09-29 for all others, up to 100% combined via headings 9903.04.60–.69, with Chapter 99 reporting required from 2026-07-31 either way and the UK heading cut 10%→0% on the start date (CSMS # 69395344, # 69415934, HSU 2618 # 69403181) — new [source stub](/sources/csms-section-232-pharmaceuticals.md) with the HTS list. All 9903.04.6x and 9903.05.2x–.9x headings were live-verified against the refreshed HTS export (2026HTSRev14); the UK reduction is **not** yet in the published schedule (9903.04.63 still reads +10%), noted as a caution in both places. **Section 301 forced-labor action**: 10%–12.5% on 60 economies effective 2026-07-24, headings 9903.05.20–.84, with anti-stacking carve-outs against the Section 232 programs (CSMS # 69326983, HSU 2617 # 69357309) — new [source stub](/sources/csms-section-301-forced-labor.md); both distilled into [Tariff Actions](/tariff/tariff-actions-2025-2026.md), and [Forced Labor Enforcement](/enforcement/forced-labor.md) now separates the admissibility and duty tracks. Filing layer: [CPSC eFiling](/ace-filing/cpsc-efiling.md) gains the SO-message/retained-enforcement mechanics behind "advisory-only" (# 69382435) and its docs' move to production (# 69368723); [PGA Message Set](/ace-filing/pga-message-set.md) gains the APHIS Plant Inspection Station changes (PROD 2026-08-27, # 69379587/# 69402038) and the flag-enforcement-table split; [Entry Type 13](/entry/entry-type-13-test.md) gains the ET13 enforcement flag and PE/PX prior-notice drafts (# 69379627, # 69379504). Dismissed: the ACE quota-processing incident (# 69395228, no assertion to change, follow-up promised) and the e214 FTZ error code (# 69368975, FTZ admissions out of scope).
* **Update**: Auto-refreshed the eCFR Title 19 XML to point-in-time 2026-07-30 (latest amendment 2026-07-24).
* **Update**: Auto-refreshed the HTS JSON export to 2026HTSRev14 (Revision 14 (2026), 35,789 records); official PDF swap from the [USITC archive](https://hts.usitc.gov/download/archive) pending (latest-only policy).
* **Update**: Completed that PDF swap — `hts-current.pdf` is now 2026 Revision 14, USITC Publication 5772 (July 2026, 4,521 pages), replacing Revision 11 / Pub. 5758. The README's manual-swap step now records the direct download URL (`reststop/file?release=currentRelease&filename=finalCopy`), since `www.usitc.gov` blocks scripted clients and its per-revision pages carry only CSV/XLSX/JSON.

## 2026-07-27

* **Update**: Auto-refreshed the eCFR Title 19 XML to point-in-time 2026-07-23 (latest amendment 2026-06-24).
* **Update**: Auto-refreshed the HTS JSON export to 2026HTSRev12 (Revision 12 (2026), 35,678 records); official PDF swap from the [USITC archive](https://hts.usitc.gov/download/archive) pending (latest-only policy).

## 2026-07-23

* **Triage**: Worked the 7-message CSMS queue (2026-07-20 → 07-23). **Section 301 goes live on Brazil**: 25% on all Brazil products effective 2026-07-22 (91 FR 45516; heading 9903.05.01, in-transit exemption window closing with entries 2026-07-29) — [Tariff Actions](/tariff/tariff-actions-2025-2026.md) updated and the exemption HTS list archived as a [source](/sources/csms-section-301-brazil.md). **ET13 implementation confirmed**: INT-057/CBP-290 deploy to CERT 2026-07-24 and PROD 2026-09-22, with draft implementation guides posted — new "Implementation in ACE" section in [Entry Type 13 Test](/entry/entry-type-13-test.md). HSU 2616 absorbed (carries the Brazil records). Dismissed three cotton TRQ quota bulletins and added "quota bulletin" to the feed deny list.

## 2026-07-20

* **Update**: Auto-refreshed the eCFR Title 19 XML to point-in-time 2026-07-16 (latest amendment 2026-06-24).

## 2026-07-18

* **Triage**: Worked the 7-message CSMS queue from the repaired feed (2026-07-13 → 07-17). IOR auto-deactivation reconciled to its actual deployment — "Inactive for Entry Purposes" live **2026-07-16** (366-day rule, 19 CFR 24.5(e); non-entry functions unaffected) — in [Right to Make Entry](/entry/right-to-make-entry.md) and [EO 14411](/enforcement/eo-14411-enforcement.md). [Entry Summary Filing](/ace-filing/entry-summary-filing.md) gains the **copper smelt & cast reporting** requirement (effective 2026-07-30) and the **F866/F861** auto-parts offset-license validations (2026-07-18); [CPSC eFiling](/ace-filing/cpsc-efiling.md) notes its CP1/CP2 flags loaded via HSU 2615. Dismissed: FWS shellfish flag relaxation (out of scope), deployment-schedule pointer (link added to [ABI & CATAIR overview](/ace-filing/abi-catair-overview.md) instead).
* **Update**: Rolled the entry summary **ACE Error Dictionary to v51** (2026-07-17, fetched from cbp.gov) — v50 marked deployed 2026-07-16 and superseded; version history table added to the [source stub](/sources/catair-entry-summary-error-dictionary.md).

## 2026-07-12

* **Update**: Auto-refreshed the eCFR Title 19 XML to point-in-time 2026-07-09 (latest amendment 2026-06-24).

* **Creation**: Built the CSMS ingestion pipeline — `scripts/check_csms.py` polls the self-hosted email→RSS feed weekly, filters titles via `scripts/csms-filters.json` (maintenance/CERT/webinar noise dropped), downloads attachments, and queues survivors privately for triage. Backfilled 50 messages (2026-04 → 2026-07): 2 dropped, 48 queued.
* **Creation**: Added [Regulatory Watch](/regulatory-watch.md) — a rolling, newest-first record of operative CSMS/regulatory announcements, distinct from this log (world changes vs bundle changes).
* **Creation**: First CSMS triage — archived [CBP Global Guidance for International Mail + the official IMDW template](/sources/cbp-global-guidance-international-mail.md) (CSMS # 69183472, 2026-07-08) and cited it from [Postal Informal Entry (IMDW)](/entry/postal-informal-entry-imdw.md).
* **Triage**: Worked the full 47-message CSMS backlog (2026-04 → 2026-07). New concepts: [IEEPA Duty Refunds & the CAPE Tool](/tariff/ieepa-refunds-cape.md) and [Forced Labor Enforcement](/enforcement/forced-labor.md). Updated [Tariff Actions](/tariff/tariff-actions-2025-2026.md) (Section 232 metals Proclamation 11021, now live; IEEPA refund mandate), [HTS](/tariff/hts.md) (HSU mechanism), [CPSC eFiling](/ace-filing/cpsc-efiling.md) (live 07-08, advisory-only), [PGA Message Set](/ace-filing/pga-message-set.md), [Entry Summary Filing](/ace-filing/entry-summary-filing.md) (CAPE errors 864/liq code 36), [Right to Make Entry](/entry/right-to-make-entry.md) + [EO 14411](/enforcement/eo-14411-enforcement.md) (IOR deactivation). Archived the [Section 232 metals HTS lists](/sources/csms-section-232-metals.md). Populated [Regulatory Watch](/regulatory-watch.md); dismissed routine items (HSUs absorbed by the HTS pipeline, out-of-scope PGA/export/drawback/portal notices).

## 2026-07-03

* **Initialization**: Created the US customs bundle — concepts covering entry pathways, the de minimis suspension, postal informal entry (IMDW), the Entry Type 13 test, entry summary in ACE, right to make entry, bonds, HTS, 2025–2026 tariff actions, customs valuation, EO 14411 enforcement, and 19 CFR.
* **Creation**: Imported 13 primary source documents into [sources](/sources/index.md) (Federal Register EOs and IFRs, CBP directives and ACE guides, HTS 2026 Rev 11, Valuation Encyclopedia, two analysis reports).
* **Update**: Downloaded eCFR Title 19 full-text XML, point-in-time 2026-07-01 (latest amendment 2026-06-24) via the eCFR Versioner API — see [eCFR Title 19 source](/sources/ecfr-title-19.md).
* **Update**: Downloaded the HTS current-release JSON export (2026 Revision 11) via the USITC `reststop` API — see [HTS source](/sources/hts.md).
* **Update**: Removed the trade-press article source (secondary analysis, member content); its factual content is fully covered by the [mail IFR](/sources/ifr-mail-de-minimis.md) — the bundle favors official primary documentation.
* **Update**: Adopted a latest-only policy for the HTS PDF: renamed to `sources/files/hts-current.pdf`, replaced in place per revision; prior editions live in git history and the USITC archive.
* **Update**: Refreshed the [internal report](/sources/report-regulation-changes.md) with a BoxC copyright-notice footer marking internal authorship — the convention for internally authored documents going forward.
* **Creation**: Added [CROSS — Customs Rulings](/regulations/cross-rulings.md) (legal force, verified JSON API, search strategy), a ruling-citation convention, and `scripts/check_rulings.py` — the weekly workflow now re-verifies every cited ruling and fails on revocations.
* **Creation**: Imported 39 CBP ACE ABI CATAIR source documents into [sources](/sources/index.md) — transaction chapters (cargo release SE v40, entry summary AE/AX rev 108 + pending rev 109, reconciliation, eBond, statements, 5106/MID, ISF), the PGA filing set (message set rev 28, Appendix PGA, error dictionary v16, flag enforcement tables, prior notice, corrections), CPSC eFiling IGs (v2.5 current + v2.3 superseded), and eleven general appendices. All are official CBP publications; every stub's `resource:` is a verified cbp.gov landing page.
* **Creation**: Added the [ACE Filing (ABI/CATAIR)](/ace-filing/abi-catair-overview.md) concept area — 11 concepts distilling the technical filing layer (cargo release, entry summary AE/AX, statements, reconciliation, eBond, 5106/MID, ISF, PGA message set, CPSC eFiling, reference appendices) — and cross-linked it from the overview, entry summary, and bonds concepts.
* **Update**: Time-sensitive facts recorded from CBP's CATAIR deployment schedule (as of 2026-07-03): CPSC eFiling v2.5 and the draft PGA flag enforcement table deploy to production **2026-07-08**; entry summary AE/AX rev 109 is published with deployment TBD (rev 108 remains production).
* **Creation**: Filled the gaps the CATAIR intake surfaced — fetched from cbp.gov and imported the [In-Bond chapter (Amendment 51)](/sources/catair-in-bond.md) with a new [In-Bond Filing](/ace-filing/in-bond-filing.md) concept, and the entry summary [ACE Error Dictionary v49](/sources/catair-entry-summary-error-dictionary.md) plus [draft v50](/sources/catair-entry-summary-error-dictionary-v50-draft.md) (deploys **2026-07-14**; adds error 875, the entry-summary counterpart of cargo-release reject 333).
