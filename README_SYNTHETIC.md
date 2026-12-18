# CAPAGO — Pack de données synthétiques pour l’évaluation CRM Specialist

Ce pack est **synthétique**. Il a été construit pour reproduire des objets métier, des flux de parcours candidat et des cas d’usage CRM / centre de contact proches de l’environnement CAPAGO. Il ne correspond pas à des résultats de production.

## Source data

Les fichiers CSV à la racine constituent le jeu de données fourni. `data_dictionary.csv` décrit les champs. Les grains diffèrent selon les tables : dossier, rendez-vous, événement, ligne de campagne, appel, ticket, tâche ou ligne de demande de mise à jour. Utiliser `travel_project_uid` pour les rapprochements au niveau dossier et ne pas additionner les volumes issus de grains différents.

## Candidate deliverables

Les livrables finaux corrigés sont préparés dans le cadre de la conversation ChatGPT :
- Executive assessment note — PDF (3 pages, below the 6-page limit)
- Calculation appendix — Excel workbook with formulas, denominators, campaign mix, event-quality and governance screening
- Methodological note — PDF
- Question-by-question explanations — supplementary PDF

The final note supersedes the earlier Markdown draft in `deliverables/Ahmid_CRM_Assessment_Note.md`. The earlier no-show-first recommendation and 15–20% no-show assumption were withdrawn: the final analysis prioritizes initiated-payment completion and document submission, and explicitly cautions that the raw no-show ratio is not a mature cohort rate.

The attached files are the submission versions. The Markdown files remain working/supporting notes and should not be sent in place of the requested PDF/XLSX formats.

## Evidence discipline

- **{FACT}**: directly observed in the supplied synthetic data.
- **{ASSUMP}**: scenario arithmetic, not a forecast.
- **{HYP}**: a proposition to validate in a pilot.

No external or production CAPAGO data was used.