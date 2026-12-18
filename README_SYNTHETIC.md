# CAPAGO — Synthetic data pack for CRM Specialist assessment

This pack is **synthetic**. It was built to reproduce business objects, applicant journey flows, and CRM / contact-centre use cases close to the CAPAGO environment. It does **not** correspond to production results.

## Source data

CSV files at the repository root are the provided dataset. `data_dictionary.csv` describes the fields. Grains differ by table (dossier, appointment, event, campaign line, call, ticket, task, update line). Use `travel_project_uid` for dossier-level joins. Do not sum volumes from different grains.

## Final submission (18 December 2026)

| File | Description |
|------|-------------|
| `deliverables/Ahmid_CRM_Assessment_Note.pdf` | Executive note, 3 pages (under 6-page limit) |
| `deliverables/Ahmid_CRM_Assessment_Appendix.xlsx` | Calculation workbook (formulas, denominators, campaign mix, segments, ERP quality) |
| `deliverables/Ahmid_CRM_Methodological_Note.pdf` | Methodological note |

**Priorities in the final note:** (1) payment completion, (2) document submission. No-show is secondary. Low-priority `COURTESY_CALL` on already attended files should be reduced. Request to Data/Product/Ops: timestamped consent table + campaign→outcome join key.

Markdown files under `deliverables/` are working/supporting notes only — do not send them instead of the PDF/XLSX package.

## Evidence discipline

- **{FACT}**: directly observed in the supplied synthetic data  
- **{ASSUMP}**: scenario arithmetic, not a forecast  
- **{HYP}**: proposition to validate in a pilot  

No external or production CAPAGO data was used.
