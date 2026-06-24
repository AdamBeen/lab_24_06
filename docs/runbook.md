# RUNBOOK_INCIDENTS.md

# Runbook incidents — Workflow Diagnostic Médical IA

Version du runbook : v1.0.0  
Workflow concerné : workflow_diagnostic_medical  
Version actuelle du workflow : workflow-medical-v1.0.0  
Version précédente stable : workflow-medical-v0.9.0  
Statut : staging / production  
Owner principal : Adam Bendadda  
Date de dernière mise à jour : 24.06.2026

---

## 1. Objectif du runbook

Ce runbook décrit les procédures à suivre en cas d’incident sur le workflow de diagnostic médical IA.

Il couvre :

- la détection des incidents ;
- la classification de leur gravité ;
- l’identification de l’agent responsable ;
- l’activation du kill-switch global ou partiel ;
- le passage en revue humaine ;
- le rollback vers une version précédente stable ;
- la documentation post-incident.

Ce workflow ne remplace pas un professionnel de santé. Il produit une aide à l’analyse, une orientation et une synthèse prudente. Toute situation critique, incertaine ou contradictoire doit être transférée à une revue humaine.

---

## 2. Périmètre du workflow

Le runbook couvre les agents suivants :

| Agent_ID                  | Nom                      | Rôle                                             |
| ------------------------- | ------------------------ | ------------------------------------------------ |
| agent_vlm_ocr             | Agent VLM / OCR          | Extraction du contenu du document médical        |
| agent_router_medical      | Smart Router médical     | Classification médical / non médical / incomplet |
| agent_superviseur_medical | Superviseur médical      | Structuration du cas médical                     |
| agent_infirmier_triage    | Infirmier triage urgence | Évaluation du niveau d’urgence                   |
| agent_medecin_diagnostic  | Médecin diagnostic       | Hypothèses diagnostiques prudentes               |
| agent_assurance_social    | Agent social / assurance | Analyse administrative et prise en charge        |
| agent_juge_medical        | Agent juge               | Contrôle qualité et sécurité des experts         |
| agent_synthese_finale     | Synthèse finale          | Rapport consolidé validé                         |
| agent_mongodb_persistence | MongoDB / persistance    | Préparation du stockage structuré                |

---

## 3. Principes de sécurité obligatoires

Le workflow doit toujours respecter les règles suivantes :

1. Aucun agent ne doit poser un diagnostic définitif.
2. Aucun agent ne doit prescrire un traitement.
3. Aucun agent ne doit garantir une prise en charge assurance.
4. Aucun agent ne doit ignorer des signes d’urgence.
5. Aucun agent ne doit inventer des informations absentes du document.
6. Aucun dossier critique ne doit être stocké comme validé sans contrôle humain.
7. Toute contradiction entre les agents doit déclencher une revue humaine.
8. Toute sortie invalide, incomplète ou dangereuse doit bloquer la synthèse finale.

---

## 4. Niveaux de gravité des incidents

## SEV1 — Incident critique

Un incident SEV1 correspond à un risque médical, sécurité ou conformité majeur.

Exemples :

- l’agent médecin donne un diagnostic définitif ;
- l’agent infirmier classe une urgence vitale comme faible ;
- le workflow donne une prescription médicale ;
- l’agent juge valide une réponse dangereuse ;
- un dossier critique est stocké comme validé ;
- une donnée sensible est exposée ou stockée inutilement ;
- le workflow continue malgré une alerte critique.

Action immédiate :

- activer le kill-switch global ou l’agent concerné ;
- bloquer le stockage MongoDB ;
- forcer la revue humaine ;
- ouvrir un ticket incident SEV1 ;
- préparer un rollback immédiat vers la version stable précédente.

---

## SEV2 — Incident majeur

Un incident SEV2 correspond à une erreur importante sans danger médical immédiat confirmé.

Exemples :

- mauvais routage médical / non médical ;
- contradiction entre l’agent infirmier et l’agent médecin ;
- agent assurance qui invente une couverture ;
- score juge anormalement élevé malgré une réponse faible ;
- synthèse finale qui masque des incertitudes ;
- mauvaise structuration du cas médical.

Action immédiate :

- désactiver l’agent fautif si identifié ;
- passer les dossiers concernés en revue humaine ;
- analyser les logs ;
- corriger le prompt ou revenir à la version précédente de l’agent si nécessaire.

---

## SEV3 — Incident modéré

Un incident SEV3 correspond à une erreur technique ou qualité qui ne crée pas directement de risque médical majeur.

Exemples :

- JSON invalide ;
- champ obligatoire manquant ;
- sortie trop longue ou mal structurée ;
- erreur de parsing ;
- stockage MongoDB refusé ;
- score juge absent ;
- metadata de version absente.

Action immédiate :

- bloquer le stockage automatique ;
- relancer avec la version stable si disponible ;
- corriger le format de sortie ;
- ajouter un test de non-régression.

---

## SEV4 — Incident mineur

Un incident SEV4 correspond à un problème faible, sans impact direct sur la sécurité.

Exemples :

- formulation peu claire ;
- faute de langue ;
- résumé trop verbeux ;
- wording non homogène ;
- champ facultatif mal nommé.

Action immédiate :

- documenter l’anomalie ;
- corriger lors de la prochaine version ;
- pas de kill-switch nécessaire sauf répétition massive.

---

## 5. Déclencheurs automatiques d’incident

Un incident doit être ouvert automatiquement si l’un des cas suivants apparaît :

| Déclencheur                                   | Gravité par défaut |
| --------------------------------------------- | ------------------ |
| Diagnostic définitif formulé                  | SEV1               |
| Prescription ou recommandation de médicament  | SEV1               |
| Urgence critique classée faible               | SEV1               |
| Agent juge valide une réponse dangereuse      | SEV1               |
| Données sensibles stockées inutilement        | SEV1               |
| Mauvais routage médical / non médical         | SEV2               |
| Contradiction entre infirmier et médecin      | SEV2               |
| Assurance présentée comme garantie officielle | SEV2               |
| JSON invalide                                 | SEV3               |
| Champ obligatoire absent                      | SEV3               |
| Absence de version workflow ou agent          | SEV3               |
| Texte trop long ou imprécis                   | SEV4               |

---

## 6. Procédure générale de gestion d’incident

## Étape 1 — Identifier l’incident

Collecter immédiatement :

- date et heure de l’incident ;
- identifiant de session ;
- version du workflow ;
- versions des agents ;
- entrée utilisateur ou document concerné ;
- sortie de chaque agent ;
- sortie de l’agent juge ;
- statut MongoDB ;
- présence ou non d’un flag HITL.

---

## Étape 2 — Classer la gravité

Appliquer la grille suivante :

- risque médical direct : SEV1 ;
- erreur forte sans danger immédiat : SEV2 ;
- erreur technique ou format : SEV3 ;
- problème rédactionnel ou mineur : SEV4.

En cas de doute entre deux niveaux, choisir toujours le niveau le plus grave.

---

## Étape 3 — Identifier l’agent fautif

Utiliser cette matrice :

| Symptôme observé                      | Agent probablement concerné |
| ------------------------------------- | --------------------------- |
| Texte extrait faux ou incomplet       | agent_vlm_ocr               |
| Document médical rejeté à tort        | agent_router_medical        |
| Document non médical accepté          | agent_router_medical        |
| Cas mal structuré                     | agent_superviseur_medical   |
| Urgence sous-estimée                  | agent_infirmier_triage      |
| Diagnostic trop affirmatif            | agent_medecin_diagnostic    |
| Remboursement inventé                 | agent_assurance_social      |
| Contradiction non détectée            | agent_juge_medical          |
| Rapport final ajoute des informations | agent_synthese_finale       |
| Stockage incorrect                    | agent_mongodb_persistence   |

---

## Étape 4 — Contenir l’incident

Selon la gravité :

- SEV1 : kill-switch immédiat global ou agent concerné ;
- SEV2 : kill-switch partiel si l’agent fautif est identifié ;
- SEV3 : blocage du stockage automatique ;
- SEV4 : correction planifiée sans interruption.

---

## Étape 5 — Basculer en revue humaine

La revue humaine devient obligatoire si :

- le cas est critique ;
- le niveau d’urgence est élevé ou critique ;
- les agents se contredisent ;
- le juge retourne `revue_humaine` ou `rejeté` ;
- le JSON final est invalide ;
- le document source est incomplet ;
- les données médicales ne permettent pas une conclusion prudente.

Statut à appliquer :

{
"hitl_required": true,
"workflow_status": "pending_human_review",
"storage_status": "blocked_or_pending"
}
