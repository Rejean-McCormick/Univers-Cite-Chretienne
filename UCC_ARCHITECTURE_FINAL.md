# UCC — Architecture finale v2.0

## Décision centrale

UCC est l’identité canonique de l’univers pédagogique. Le composant Moodle reste `local_uckk` pour préserver la compatibilité des installations, tables, capacités, URLs et données existantes.

```text
World Konnaxion
└── Universe: UCC
    ├── Kristal catholique (référence épistémique, lecture seule)
    ├── 4 domaines Konnaxion
    │   ├── Kreative / Créer
    │   ├── KonnectED / Comprendre
    │   ├── KeenKonnect / Servir
    │   └── Ethikos / Gouverner
    ├── Atlas UCC
    │   ├── 10 voies
    │   └── 100 cours conceptuels
    ├── Médiathèque UCC
    └── CertifiKation
```

## Identités

Les nouveaux consommateurs utilisent exclusivement les identifiants canoniques UCC : `ucc:voie:*` pour les voies et `UCC-XXX-NNN` pour les cours. Les anciens `voie_*`, `GJS101`, `ME101`, etc. sont des aliases de migration, documentés dans `atlas/ucc_legacy_aliases.json`.

Les catégories/cours Moodle existants ne sont pas renommés de force : le mapper injecte les identifiants UCC dans les champs de métadonnées tout en conservant les `idnumber` historiques jusqu’à une migration explicite.

## Contrat Kristal

Le curriculum pointe sur un state Kristal épinglé :

- corpus : `corpus-catholique-theophile-v0.2.1`
- state : `sha256:5b5f48af42f5644d4d8817138c08f4f228832b364decd18cd830d0ad99a6ed93`
- mode : projection sémantique en lecture seule

Une référence sémantique est une URN (`urn:theophile:theme:*`), jamais seulement un libellé humain. Les preuves associées (positions, sources, arguments, cas d’évaluation) restent épinglées au state.

Le corpus source est un corpus de travail. UCC conserve explicitement la distinction entre couverture documentaire, validation épistémique, doctrine, interprétation et éventuelle reconnaissance d’autorité.

## Runtime

Deux registres read-only sont ajoutés :

- `ucc_domain_registry` : 4 domaines et rattachement exact des 10 voies;
- `ucc_curriculum_registry` : index canonique des 100 cours, résolution des aliases, recherche par domaine et par thème Kristal.

Deux fonctions externes Moodle exposent cette projection :

- `local_uckk_get_ucc_domains`
- `local_uckk_get_ucc_course`

## Programmes, voies et parcours

Le modèle final évite de confondre les niveaux :

- **programme-domaines** : Portique + les 4 portes Konnaxion;
- **voies Atlas** : 10 spécialisations curriculaires;
- **cours** : 100 unités conceptuelles;
- **pathway Moodle** : parcours réel assignable à un apprenant, pouvant composer les cours et voies selon les besoins.

## Médiathèque

Chaque cours transporte un `mediatheque_contract` avec références Kristal et rôles de ressources (`source`, `primary`, `context`, `counterpoint`). Le manifeste de la Médiathèque reste autorité sur l’identité et la publication d’une ressource; le binding Kristal fournit le sens.

## CertifiKation

Chaque cours transporte un blueprint `UCC-CERT-1.0`. Il évalue quatre capacités : identifier, expliquer, appliquer, argumenter. Les items doivent rester vérifiables contre le state Kristal épinglé et préserver source/provenance. Une reconstruction éditoriale ne peut pas être transformée silencieusement en fait ou doctrine.

## Couche legacy

La couche King Klown et les anciens identifiants restent disponibles uniquement pour compatibilité/histoire. La couche narrative est **désactivée par défaut** dans UCC. Elle n’est pas une autorité du modèle UCC.
