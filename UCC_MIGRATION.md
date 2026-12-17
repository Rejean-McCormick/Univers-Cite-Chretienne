# UCC — Guide de migration depuis UCKK

## Principe

Ne pas renommer le composant Moodle `local_uckk` sur une installation existante. Un changement de component aurait des conséquences sur les tables, capacités, configuration, services, URLs, caches et plugins dépendants.

## Identité canonique

1. Installer cette version comme mise à niveau de `local_uckk`.
2. Conserver les `voie_id`, codes courts, `idnumber` et URLs legacy existants.
3. Utiliser désormais `ucc_voie_id`, `ucc_course_id`, `domain_id` et `ucc_kristal_state_id` pour toute nouvelle intégration.
4. Pour une intégration externe, résoudre les anciens ids via `atlas/ucc_legacy_aliases.json` au lieu de les interpréter sémantiquement.

## Registre institutionnel

Les programmes par défaut sont désormais : Portique UCC + Kreative + KonnectED + KeenKonnect + Ethikos. Les dix voies ne doivent plus être réinjectées comme dix programmes concurrents.

Sur une base existante, ne supprimer ni ne renommer automatiquement les programmes déjà créés. Faire une migration contrôlée : créer les quatre domaines, rattacher progressivement les parcours/voies, puis archiver les doublons lorsque les dépendances ont été vérifiées.

## Atlas

Le contrat Atlas passe à `UCC-ATLAS-1.0`. Chaque voie conserve son identité legacy mais possède une identité UCC canonique. Le manifeste passe à `UCC-ATLAS-MANIFEST-1.0`.

Avant application sur Moodle :

- valider les 10 JSON de voies;
- effectuer un dry-run de synchronisation Atlas;
- vérifier les mappings catégorie/cours;
- exécuter PHPUnit et Behat dans l’environnement Moodle cible;
- faire une sauvegarde base + moodledata avant migration réelle.

## Kristal

Ne pas copier le Kristal dans les tables transactionnelles UCC. Épingler le state et matérialiser uniquement les projections nécessaires au runtime. Un changement de state Kristal doit produire une nouvelle projection et un diff de couverture avant activation.

## Médiathèque et CertifiKation

La migration n’a pas le droit de dupliquer les ressources de la Médiathèque ni de réécrire leurs identités. CertifiKation consomme les blueprints des cours; il ne devient pas propriétaire du corpus.

## Compatibilité

La suppression des aliases UCKK est volontairement hors de cette release. Elle ne doit être envisagée qu’après inventaire des références en base, URLs, scripts d’exploitation et intégrations externes.
