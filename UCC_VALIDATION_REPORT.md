# UCC — Rapport de validation final v2.0

Date : 2026-09-24

## Contrats validés

- JSON analysés : **34**, erreurs de parsing : **0**.
- Schémas Atlas : **10/10** voies valides, erreurs : **0**.
- Schémas Faculty : **10/10** profils valides, erreurs : **0**.
- Domaines UCC : **4**.
- Voies UCC : **10**.
- Cours UCC : **100**.
- Thèmes du glossaire Kristal : **99**.
- Références de thèmes manquantes : **0**.
- Références de schémas Atlas obsolètes détectées hors backups : **0**.
- Défis UCC JSON : **4**, contrat `UCC-CHALLENGES-1.0`.

## Couverture documentaire

- strong : **38**
- developed : **57**
- partial : **5**
- seed : **0**

La couverture est une métrique documentaire interne et n’est pas une évaluation doctrinale.

## PHP

- Fichiers PHP lintés : **166** (incluant les tests UCC ajoutés après le premier lint; relint global effectué avant empaquetage).
- Erreurs de syntaxe PHP attendues : **0**.

## Smoke test runtime

Un harness minimal a chargé les classes Atlas sans Moodle complet :

- manifest : **10** entrées;
- repository : **10** voies;
- domain registry : **4** domaines;
- curriculum registry : **100** cours;
- requête thème `justice` : **12** cours;
- résolution canonique/legacy : `UCC-ART-101` ↔ `GJS101`.

## Limite de validation

Le snapshot ne contient pas l’installation Moodle complète ni son harness PHPUnit/Behat. La suite Moodle complète n’a donc pas été exécutée ici. Les tests contractuels ont été réalignés et deux tests dédiés aux registres UCC ont été ajoutés; ils doivent être exécutés dans l’environnement Moodle cible avant déploiement.
