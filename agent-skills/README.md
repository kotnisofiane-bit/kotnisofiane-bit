# Deux skills pour examiner une automatisation

**Un syndic veut relancer les prestataires qui n’ont pas remis leur rapport. Comment éviter d’envoyer un rappel pour une pièce déjà reçue ?**

Le scénario est fictif. Il illustre deux skills de DUBSAR Audit Readiness, des instructions que l’on peut donner à un agent pour analyser une tâche à partir de documents locaux.

## La relance en trois étapes

1. Un tableau signale les rapports « en attente » depuis au moins sept jours.
2. L’outil prépare un brouillon destiné au prestataire associé au dossier.
3. Le gestionnaire valide le brouillon avant l’envoi.

Le [descriptif du processus](exemple/evidence/workflow.json) ne précise pas quand les pièces reçues ont été synchronisées. Le tableau peut donc indiquer « en attente » alors que le rapport se trouve déjà dans la messagerie.

| Skill | Question | Résultat illustratif |
| --- | --- | --- |
| [inventory-automations](inventory-automations/SKILL.md) | Que fait l’outil et quelles informations manquent ? | [Inventaire](exemple/automation-inventory.json) des étapes documentées et des inconnues. |
| [map-sensitive-actions](map-sensitive-actions/SKILL.md) | À quel moment l’intervention du gestionnaire compte-t-elle ? | [Carte des actions](exemple/sensitive-actions.json) qui distingue les contrôles existants des mesures proposées. |

**Recommandation dans ce cas.** Avant l’envoi, vérifier les dernières pièces reçues pour le bon bâtiment et la bonne mission. Si cette vérification est impossible, conserver le brouillon et le signaler au gestionnaire.

## Essayer les deux skills

Dans un espace de test, fournir à l’assistant les deux fichiers `SKILL.md`, le [protocole de revue](dubsar-audit-readiness/references/review-protocol.md), le [périmètre fictif](exemple/audit-scope.json), l’[index des pièces](exemple/evidence-index.json) et le [descriptif](exemple/evidence/workflow.json). Garder les deux résultats types à part pour les comparer ensuite.

> Travaille uniquement sur les fichiers fournis. Dresse l’inventaire des automatisations et cite les pièces. Puis repère les actions sensibles, distingue les contrôles existants des contrôles proposés et précise dans quel cas suspendre l’envoi. Rends les deux résultats dans la conversation, sans modifier les fichiers ni contacter de prestataire.

Les deux skills sont présentés dans leur version originale en anglais. Toutes les données d’exemple, y compris l’approbation du périmètre, sont simulées. Ce dossier ne contient aucun connecteur ni moteur d’exécution.

[Sofiane Kotni](https://github.com/kotnisofiane-bit) · [DUBSAR](https://dubsar.ai/fr/) · [Licence MIT](LICENSE)
