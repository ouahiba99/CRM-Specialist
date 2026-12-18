# Capago – Pack de données synthétiques pour l’évaluation CRM Specialist

Ce pack de données est **synthétique**. Il a été construit pour reproduire des objets métier, des flux de parcours candidat et des cas d’usage CRM / centre de contact proches de l’environnement Capago.  
Il ne correspond pas à des résultats de production.

## 1. Objectif du pack

Le pack a été préparé pour permettre une analyse structurée du parcours candidat, de l’activation CRM et de la demande de support.  
Il doit être utilisé avec le document d’évaluation joint et avec le fichier `data_dictionary.csv`.

## 2. Fichiers inclus

- `travel_projects.csv`
- `appointments.csv`
- `erp_events.csv`
- `campaign_view.csv`
- `phone_calls.csv`
- `liveagent_tickets.csv`
- `task_report_lines.csv`
- `update_request_lines.csv`
- `agents.csv`
- `data_dictionary.csv`

## 3. Description des tables

### `travel_projects.csv`
Table principale au niveau dossier / demandeur.  
Elle regroupe les informations de base du parcours, les marqueurs de statut, les préférences de langue et de canal, ainsi que plusieurs indicateurs utiles pour l’activation CRM.

### `appointments.csv`
Table des rendez-vous liés aux dossiers.  
Elle permet d’analyser la planification, le statut du rendez-vous, les reprogrammations éventuelles et les issues associées.

### `erp_events.csv`
Journal d’événements liés au parcours portail / ERP5 / centre de contact.  
Cette table permet de reconstituer certaines séquences de parcours, de détecter des étapes clés et d’identifier des déclencheurs potentiels.

### `campaign_view.csv`
Vue CRM orientée activation.  
Elle rassemble les lignes de ciblage, les éléments de priorité, le canal prévu, le statut d’exécution et certaines informations liées aux règles de contact.

### `phone_calls.csv`
Historique synthétique des appels entrants et sortants.  
Elle permet d’étudier les volumes, motifs, résultats d’appel, affectations et suites commerciales ou opérationnelles éventuelles.

### `liveagent_tickets.csv`
Contacts de support issus de canaux écrits.  
Cette table couvre notamment les tickets, leur canal d’entrée, leur thème principal, leur statut et certains éléments de résolution.

### `task_report_lines.csv`
Tâches de suivi et callbacks.  
Elle permet d’analyser les actions opérationnelles de reprise, d’assignation et de clôture.

### `update_request_lines.csv`
Traces synthétiques liées aux offres, propositions, paiements et écritures de retour.  
Elle peut être utilisée pour relier certaines activations ou interactions à des suites business.

### `agents.csv`
Référentiel synthétique d’agents.  
Il fournit des attributs simples d’équipe, de centre, de langue et de supervision pour les analyses d’affectation ou de routage.

### `data_dictionary.csv`
Dictionnaire de données du pack.  
Il décrit les colonnes, leur type attendu, leur définition fonctionnelle et le contexte métier utile à leur lecture.

## 4. Clés et rapprochements utiles

Les rapprochements les plus fréquents dans ce pack reposent notamment sur :

- `travel_project_uid`
- `travel_project_reference`
- `appointment_id`
- `ticket_id`
- `call_id`
- `task_id`
- `agent_id`

Selon la question traitée, certaines analyses peuvent se faire au niveau :
- dossier,
- rendez-vous,
- événement,
- interaction de support,
- agent,
- ou ligne de campagne.

## 5. Lecture des dates et horodatages

Le pack contient :
- des dates calendaires,
- des timestamps d’événement,
- des dates de création / planification / complétion selon les tables.

Pour l’analyse, il est recommandé de distinguer clairement :
- les dates de parcours,
- les dates d’activation CRM,
- les dates d’interaction support,
- les dates de traitement opérationnel.

## 6. Utilisation attendue

Le candidat est libre d’utiliser les outils de son choix pour analyser le pack.  
Les réponses attendues doivent rester traçables : les principaux champs, règles de calcul et hypothèses doivent être explicités.

## 7. Rappel

Le document d’évaluation précise :
- les questions à traiter,
- le format de restitution,
- les éléments de méthode attendus.

Le fichier `data_dictionary.csv` doit être utilisé comme référence de lecture des colonnes.

## 8. Candidate assessment deliverables

The candidate's written analysis and supporting materials are available in `deliverables/`:

- [CRM Assessment Note](deliverables/Ahmid_CRM_Assessment_Note.md)
- [Calculation Appendix](deliverables/Ahmid_CRM_Assessment_Appendix.md)
- [Methodological Note](deliverables/Ahmid_CRM_Methodological_Note.md)
- [Question-by-question explanations](deliverables/Question_by_Question_Explanations.md)

The PowerPoint presentation is provided as a separate downloadable file in the ChatGPT conversation. The detailed explanations reconcile the recommendations against the cross-table audit and distinguish observed facts from assumptions and hypotheses.

These documents are candidate-authored analysis of the synthetic dataset; they are not production performance claims.
