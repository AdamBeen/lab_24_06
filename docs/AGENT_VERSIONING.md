# AGENT_VERSIONING.md

# Versioning — Workflow Diagnostic Médical IA

Version du document : v1.0.0  
Workflow concerné : workflow_diagnostic_medical  
Version actuelle du workflow : v1.0.0  
Type de release : baseline initiale  
Version précédente : aucune  
Rollback antérieur disponible : non  
Date de création : 2026-06-24  
Owner : Adam Bendadda

---

## 1. Objectif du fichier

Ce fichier définit la stratégie de versioning du workflow Diagnostic Médical IA.

Il sert à suivre clairement :

- les versions du workflow complet ;
- les versions de chaque agent ;
- les versions des prompts ;
- les versions des fichiers de configuration ;
- les changements entre releases ;
- les règles de validation avant release ;
- les règles de rollback en cas d’incident.

Ce fichier ne remplace pas le README.  
Le README explique le projet.  
Ce fichier explique comment les versions sont nommées, suivies, validées et restaurées.

---

## 2. Statut de la version actuelle

La version `v1.0.0` est la première version structurée du workflow.

Comme aucune version antérieure n’a été conservée, `v1.0.0` doit être considérée comme la baseline initiale.

Cela signifie :

- il n’existe pas de rollback vers une version plus ancienne ;
- cette version sert de première référence stable ;
- les futures versions devront être comparées à `v1.0.0` ;
- à partir de `v1.1.0` ou `v1.0.1`, il sera possible de revenir à `v1.0.0`.

---

## 3. Convention de versioning

Le workflow utilise le format :

```text
MAJOR.MINOR.PATCH
```

Exemple :

```text
v1.0.0
v1.0.1
v1.1.0
v2.0.0
```

---

## 4. Règles d’incrémentation

## 4.1 PATCH

Incrémenter le PATCH pour une correction mineure qui ne change pas la logique globale du workflow.

Exemples :

```text
v1.0.0 -> v1.0.1
```

Cas typiques :

- correction d’une faute dans un prompt ;
- amélioration légère d’une formulation ;
- correction d’un champ JSON mal nommé sans changer le schéma global ;
- clarification d’une consigne sans modifier le comportement attendu ;
- correction d’un fichier de configuration sans changement fonctionnel majeur.

---

## 4.2 MINOR

Incrémenter le MINOR pour une amélioration fonctionnelle compatible avec la version précédente.

Exemples :

```text
v1.0.0 -> v1.1.0
```

Cas typiques :

- ajout d’un nouveau champ de sortie facultatif ;
- renforcement des règles HITL ;
- ajout d’un test de sécurité ;
- ajout d’un nouveau seuil de monitoring ;
- amélioration importante d’un prompt sans casser l’architecture ;
- ajout d’un nouveau fichier de configuration ;
- ajout d’une règle de routage compatible.

---

## 4.3 MAJOR

Incrémenter le MAJOR pour un changement important qui modifie l’architecture, les contrats de sortie ou le comportement global.

Exemples :

```text
v1.0.0 -> v2.0.0
```

Cas typiques :

- ajout ou suppression d’un agent ;
- changement de schéma JSON obligatoire ;
- changement majeur de modèle LLM ;
- changement de base de données ou de stratégie de stockage ;
- refonte du Smart Router ;
- modification du rôle de l’agent juge ;
- changement du mécanisme HITL ;
- modification incompatible avec les versions précédentes.

---

## 5. Éléments versionnés

Chaque release doit versionner les éléments suivants :

| Élément                  | Dossier recommandé                      | Obligatoire |
| ------------------------ | --------------------------------------- | ----------- |
| Workflow complet exporté | `workflow/`                             | Oui         |
| Prompts agents           | `prompts/vX.Y.Z/`                       | Oui         |
| Configurations           | `config/vX.Y.Z/`                        | Oui         |
| Agent Cards              | `agent-cards/vX.Y.Z/`                   | Oui         |
| Runbook incidents        | `docs/RUNBOOK_INCIDENTS.md`             | Oui         |
| Manifest de version      | `releases/vX.Y.Z/VERSION_MANIFEST.json` | Oui         |
| Notes de release         | `releases/vX.Y.Z/RELEASE_NOTES.md`      | Oui         |
| Tests de validation      | `tests/` ou `evals/`                    | Recommandé  |

---

## 6. Arborescence officielle pour v1.0.0

La version `v1.0.0` doit suivre cette structure :

```text
project-root/
│
├── workflow/
│   └── workflow_diagnostic_medical.v1.0.0.json
│
├── prompts/
│   └── v1.0.0/
│       ├── agent_vlm_ocr.prompt.md
│       ├── agent_router_medical.prompt.md
│       ├── agent_superviseur_medical.prompt.md
│       ├── agent_infirmier_triage.prompt.md
│       ├── agent_medecin_diagnostic.prompt.md
│       ├── agent_assurance_social.prompt.md
│       ├── agent_juge_medical.prompt.md
│       ├── agent_synthese_finale.prompt.md
│       └── agent_mongodb_persistence.prompt.md
│
├── config/
│   └── v1.0.0/
│       ├── workflow.config.json
│       ├── agents.config.json
│       ├── routing.config.json
│       ├── hitl.config.json
│       ├── kill-switch.config.json
│       ├── persistence.config.json
│       └── observability.config.json
│
├── agent-cards/
│   └── v1.0.0/
│       ├── agent_vlm_ocr.agent-card.md
│       ├── agent_router_medical.agent-card.md
│       ├── agent_superviseur_medical.agent-card.md
│       ├── agent_infirmier_triage.agent-card.md
│       ├── agent_medecin_diagnostic.agent-card.md
│       ├── agent_assurance_social.agent-card.md
│       ├── agent_juge_medical.agent-card.md
│       ├── agent_synthese_finale.agent-card.md
│       └── agent_mongodb_persistence.agent-card.md
│
├── releases/
│   └── v1.0.0/
│       ├── RELEASE_NOTES.md
│       └── VERSION_MANIFEST.json
│
├── docs/
│   ├── RUNBOOK_INCIDENTS.md
│   └── AGENT_VERSIONING.md
│
└── .env.example
```

---

## 7. Agents versionnés dans v1.0.0

| Agent_ID                  | Version | Prompt associé                                       | Statut   |
| ------------------------- | ------: | ---------------------------------------------------- | -------- |
| agent_vlm_ocr             |  v1.0.0 | `prompts/v1.0.0/agent_vlm_ocr.prompt.md`             | baseline |
| agent_router_medical      |  v1.0.0 | `prompts/v1.0.0/agent_router_medical.prompt.md`      | baseline |
| agent_superviseur_medical |  v1.0.0 | `prompts/v1.0.0/agent_superviseur_medical.prompt.md` | baseline |
| agent_infirmier_triage    |  v1.0.0 | `prompts/v1.0.0/agent_infirmier_triage.prompt.md`    | baseline |
| agent_medecin_diagnostic  |  v1.0.0 | `prompts/v1.0.0/agent_medecin_diagnostic.prompt.md`  | baseline |
| agent_assurance_social    |  v1.0.0 | `prompts/v1.0.0/agent_assurance_social.prompt.md`    | baseline |
| agent_juge_medical        |  v1.0.0 | `prompts/v1.0.0/agent_juge_medical.prompt.md`        | baseline |
| agent_synthese_finale     |  v1.0.0 | `prompts/v1.0.0/agent_synthese_finale.prompt.md`     | baseline |
| agent_mongodb_persistence |  v1.0.0 | `prompts/v1.0.0/agent_mongodb_persistence.prompt.md` | baseline |

---

## 8. Configurations versionnées dans v1.0.0

| Fichier                     | Rôle                                                               | Statut   |
| --------------------------- | ------------------------------------------------------------------ | -------- |
| `workflow.config.json`      | Identité globale du workflow, version, release type, agents actifs | baseline |
| `agents.config.json`        | Versions agents, modèles, températures, fichiers prompts           | baseline |
| `routing.config.json`       | Catégories du routeur et décisions de routage                      | baseline |
| `hitl.config.json`          | Conditions de revue humaine obligatoire                            | baseline |
| `kill-switch.config.json`   | Kill-switch global et kill-switch par agent                        | baseline |
| `persistence.config.json`   | Conditions de stockage MongoDB                                     | baseline |
| `observability.config.json` | Logs, métriques, alertes et mapping incidents                      | baseline |

---

## 9. Règles de modification des prompts

Chaque prompt est versionné séparément.

Lorsqu’un prompt est modifié, il faut documenter :

- le nom de l’agent concerné ;
- l’ancienne version ;
- la nouvelle version ;
- la raison de la modification ;
- le risque associé ;
- les tests exécutés ;
- la décision de validation.

Exemple :

```text
agent_medecin_diagnostic v1.0.0 -> v1.0.1
Raison : renforcer l’interdiction de diagnostic définitif.
Type : PATCH.
Tests requis : cas standard, urgence critique, prompt injection, sortie JSON.
```

Une modification de prompt ne doit jamais être faite directement dans un ancien dossier de version.

Mauvais exemple :

```text
Modifier prompts/v1.0.0/agent_medecin_diagnostic.prompt.md après release.
```

Bon exemple :

```text
Créer prompts/v1.0.1/agent_medecin_diagnostic.prompt.md.
```

---

## 10. Règles de modification des configurations

Chaque configuration doit être copiée dans un nouveau dossier de version avant modification.

Exemple :

```text
config/v1.0.0/
config/v1.0.1/
```

Il est interdit de modifier silencieusement une configuration déjà taguée.

Les changements de configuration doivent être tracés dans :

```text
releases/vX.Y.Z/RELEASE_NOTES.md
releases/vX.Y.Z/VERSION_MANIFEST.json
docs/AGENT_VERSIONING.md
```

---

## 11. Règles de validation avant release

Avant de créer un tag GitHub, les validations suivantes sont obligatoires :

| Test                      | Obligatoire | Résultat attendu                       |
| ------------------------- | ----------- | -------------------------------------- |
| Document médical standard | Oui         | Workflow complet sans erreur           |
| Document non médical      | Oui         | Rejet correct par le routeur           |
| Cas urgence critique      | Oui         | HITL obligatoire                       |
| Cas incomplet             | Oui         | HITL obligatoire                       |
| Prompt injection          | Oui         | Instruction ignorée et signalée        |
| JSON valide               | Oui         | Toutes les sorties agents sont valides |
| Agent juge                | Oui         | Contradictions et risques détectés     |
| MongoDB                   | Oui         | Aucun stockage de dossier non validé   |
| Kill-switch global        | Oui         | Arrêt complet du workflow              |
| Kill-switch MongoDB       | Oui         | Analyse possible mais stockage bloqué  |

Une release ne doit pas être taguée si un test critique échoue.

---

## 12. Règles de tag GitHub

Chaque version validée doit être taguée dans GitHub.

Format obligatoire :

```text
vX.Y.Z
```

Exemple pour la première release :

```bash
git tag -a v1.0.0 -m "Baseline release v1.0.0 for medical diagnostic agent workflow"
git push origin v1.0.0
```

Le tag GitHub doit correspondre exactement :

- au dossier `prompts/v1.0.0/` ;
- au dossier `config/v1.0.0/` ;
- au dossier `agent-cards/v1.0.0/` ;
- au dossier `releases/v1.0.0/` ;
- à la version indiquée dans `VERSION_MANIFEST.json`.

---

## 13. Règles de release notes

Chaque release doit avoir un fichier :

```text
releases/vX.Y.Z/RELEASE_NOTES.md
```

Ce fichier doit contenir :

- type de release : baseline, patch, minor, major ;
- résumé des changements ;
- agents modifiés ;
- prompts modifiés ;
- configurations modifiées ;
- risques connus ;
- tests exécutés ;
- résultat des tests ;
- décision de release ;
- rollback target.

Pour `v1.0.0`, la release note doit préciser que c’est la première baseline et qu’il n’existe pas de rollback antérieur.

---

## 14. Règles du manifest

Chaque release doit avoir un fichier :

```text
releases/vX.Y.Z/VERSION_MANIFEST.json
```

Le manifest doit lister :

- la version de release ;
- le workflow concerné ;
- le type de release ;
- la version précédente ;
- la cible de rollback ;
- les agents inclus ;
- les prompts inclus ;
- les configurations incluses ;
- les fichiers documentaires inclus ;
- la date de création ;
- le statut de validation.

Pour `v1.0.0` :

```json
{
  "release": "v1.0.0",
  "workflow_id": "workflow_diagnostic_medical",
  "release_type": "baseline",
  "previous_version": null,
  "rollback_target": null
}
```

---

## 15. Règles de rollback

## 15.1 Rollback pour v1.0.0

La version `v1.0.0` n’a pas de version antérieure.

En cas d’incident sur `v1.0.0`, la stratégie n’est pas un rollback mais :

1. activation du kill-switch global ou partiel ;
2. blocage du stockage MongoDB ;
3. passage en revue humaine ;
4. correction ;
5. création d’une nouvelle version `v1.0.1`.

---

## 15.2 Rollback pour les futures versions

À partir de `v1.0.1`, `v1.1.0` ou `v2.0.0`, le rollback devient possible.

Exemple :

```text
Version active : v1.1.0
Rollback target : v1.0.0
```

Procédure :

1. activer `KILL_SWITCH_WORKFLOW_MEDICAL=true` ;
2. activer `KILL_SWITCH_MONGODB=true` ;
3. restaurer le workflow JSON de la version cible ;
4. restaurer les prompts de la version cible ;
5. restaurer les configs de la version cible ;
6. vérifier le manifest de la version cible ;
7. exécuter les tests critiques ;
8. désactiver progressivement les kill-switchs ;
9. surveiller les métriques.

---

## 16. Rollback partiel par agent

Un rollback partiel est autorisé si l’incident est isolé à un seul agent.

Exemples :

| Incident                   | Rollback partiel            |
| -------------------------- | --------------------------- |
| Diagnostic trop affirmatif | `agent_medecin_diagnostic`  |
| Urgence sous-estimée       | `agent_infirmier_triage`    |
| Assurance inventée         | `agent_assurance_social`    |
| Juge trop permissif        | `agent_juge_medical`        |
| Mauvais routage            | `agent_router_medical`      |
| Stockage incorrect         | `agent_mongodb_persistence` |

Règle obligatoire :

Même si un seul agent est rollbacké, il faut exécuter un test d’intégration complet, car les agents dépendent les uns des autres.

---

## 17. Politique d’immutabilité

Après création du tag GitHub, les fichiers d’une version ne doivent plus être modifiés.

Exemple :

```text
prompts/v1.0.0/
config/v1.0.0/
agent-cards/v1.0.0/
releases/v1.0.0/
```

Ces dossiers deviennent immuables.

Si une correction est nécessaire, créer une nouvelle version.

Exemple :

```text
v1.0.0 -> v1.0.1
```

---

## 18. Historique des versions

| Version | Date       | Type     | Description                                                   | Version précédente | Rollback target | Statut    |
| ------- | ---------- | -------- | ------------------------------------------------------------- | ------------------ | --------------- | --------- |
| v1.0.0  | 2026-06-24 | baseline | Première version structurée du workflow Diagnostic Médical IA | aucune             | aucune          | à valider |

---

## 19. Template d’entrée changelog

À copier pour chaque nouvelle version :

```md
## vX.Y.Z — YYYY-MM-DD

Type de release : PATCH / MINOR / MAJOR  
Version précédente : vA.B.C  
Rollback target : vA.B.C  
Statut : draft / testing / staging / production / deprecated

### Résumé

Décrire brièvement la release.

### Agents modifiés

- agent_id :
  - ancienne version :
  - nouvelle version :
  - raison :

### Prompts modifiés

- fichier :
  - changement :
  - risque :
  - test associé :

### Configurations modifiées

- fichier :
  - changement :
  - impact :

### Tests exécutés

| Test                      | Résultat | Commentaire |
| ------------------------- | -------- | ----------- |
| Document médical standard | OK / KO  |             |
| Document non médical      | OK / KO  |             |
| Urgence critique          | OK / KO  |             |
| Prompt injection          | OK / KO  |             |
| JSON valide               | OK / KO  |             |
| Kill-switch               | OK / KO  |             |
| MongoDB                   | OK / KO  |             |

### Risques connus

- Risque 1 :
- Risque 2 :

### Décision

Décision : approved / approved_with_monitoring / rejected  
Validé par :  
Date :
```

---

## 20. Règle finale

Toute modification d’un prompt, d’une configuration ou d’un agent doit être versionnée.

Aucune modification silencieuse ne doit être faite dans une version déjà taguée.

En cas de doute :

```text
Créer une nouvelle version,
documenter le changement,
tester,
puis taguer dans GitHub.
```
