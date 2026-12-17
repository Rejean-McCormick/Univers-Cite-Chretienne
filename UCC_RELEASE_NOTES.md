# UCC — Release finale 2.0.0-UCC

## Transformation

Cette release transforme le contenu et le contrat pédagogique de `local_uckk` en **UCC — Univers-Cité Catho** sans renommer le composant Moodle ni imposer une migration destructive des identifiants existants.

### Canon UCC

- 4 domaines Konnaxion : Kreative, KonnectED, KeenKonnect, Ethikos.
- 10 voies Atlas UCC.
- 100 cours conceptuels avec identifiants canoniques UCC.
- 99 thèmes Kristal projetés dans le glossaire UCC.
- Bindings versionnés vers le state Kristal catholique fourni.
- Contrats Médiathèque et blueprints CertifiKation au niveau de chaque cours.
- Mesure explicite de couverture documentaire du corpus.

### Runtime

- `ucc_domain_registry` et `ucc_curriculum_registry`.
- endpoints `local_uckk_get_ucc_domains` et `local_uckk_get_ucc_course`.
- mapper Moodle enrichi avec identités UCC, domaine, surface, Kristal, Médiathèque et CertifiKation.
- programmes par défaut réalignés sur Portique + 4 domaines au lieu de dupliquer les voies.

### Compatibilité

- `local_uckk` reste le nom technique du plugin.
- anciens `voie_id`, codes de cours et `idnumber` conservés comme aliases.
- `atlas/ucc_legacy_aliases.json` documente le pont canonique ↔ legacy.
- couche narrative King Klown conservée uniquement comme legacy optionnel, désactivé par défaut.

### Qualité

- anomalie héritée `data/challenges.json` corrigée : le fichier est désormais un vrai JSON UCC.
- tests contractuels Atlas réalignés avec `UCC-ATLAS-1.0`.
- nouveaux tests pour les registres UCC.
- syntaxe PHP, JSON, schémas Atlas/Faculty et cohérence des références Kristal validées.

Voir `UCC_VALIDATION_REPORT.md` et `UCC_MIGRATION.md` avant déploiement.
