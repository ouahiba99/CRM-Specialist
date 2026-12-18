# Final submission package — status

**Candidate:** Ahmid  
**Role:** Contact Center CRM Specialist — CAPAGO Alger  
**Prepared:** 18 December 2026  
**Language:** English

## Final submission files (attach these to the CAPAGO email)

| File | Format | Role |
|------|--------|------|
| `Ahmid_CRM_Assessment_Note.pdf` | PDF, 3 pages | Executive assessment note (sections A–E) |
| `Ahmid_CRM_Assessment_Appendix.xlsx` | Excel | Calculation appendix with live formulas |
| `Ahmid_CRM_Methodological_Note.pdf` | PDF, 1 page | Methodological note |

These three files are the **only** deliverables to send to CAPAGO. Markdown drafts in this folder are working notes only.

## Corrections applied (final)

- **Priority 1:** Payment completion — 293 files (`INITIATED` 186 + `EXPIRED` 107), aligned with `PAYMENT_J3`.
- **Priority 2:** Document submission — 338 `UPLOADED_NOT_SUBMITTED` (heavy ticket/call load; Product blockers for form/summary).
- **No-show demoted:** raw 51/1,800 = 2.8%; among terminal outcomes (460) ≈ 11.1%. Not a mature cohort rate; no 15–20% assumption.
- **Action to stop:** low-priority `COURTESY_CALL` on already `ATTENDED` files (mean priority ~41 vs 92–100 for payment/docs).
- **Systems request:** timestamped `consent_status` table + campaign→outcome join key + owner for ERP quality flags.
- Evidence labels: `{FACT}` / `{ASSUMP}` / `{HYP}` used throughout.
- Grains separated; scenario lifts (+5 pp payment, +10 pp document) labelled as illustrative only.

## Appendix workbook sheets

1. `01_Summary_KPIs` — denominators, payment/doc/appointment funnels, scenario assumptions  
2. `02_Campaign_Mix` — execution vs priority, channel mix  
3. `03_Priority_Segments` — S1 payment / S2 docs / S3 no-show secondary + opt-in profile  
4. `04_ERP_Quality_Events` — quality flags, blocker events, governance screening  
5. `05_Method_Notes` — calculation rules  

43 formulas, 0 errors after recalculation.

## Repo note

Binary PDF/XLSX files should live under `deliverables/` (or repo root). Upload via GitHub web UI if the API connector cannot accept binary content. Markdown files remain supporting notes and must **not** replace the PDF/XLSX in the CAPAGO submission.

No production CAPAGO data was used.
