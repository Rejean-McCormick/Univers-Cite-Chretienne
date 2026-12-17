# Univers-Cité chrétienne (UCC)

**Encyclopédie relationnelle de la pensée humaine**

[Site officiel](https://ucc.uckk.org/) · [Wiki](https://github.com/Rejean-McCormick/Univers-Cite-Chretienne/wiki) · [Plans et lectures](https://uckk.org/local/uckk/ucc_study.php)

L'Univers-Cité chrétienne est une initiative indépendante qui relie les personnes, les œuvres, les sources, les idées et les mots qui traversent l'histoire. Le projet prend pour point de départ les héritages chrétiens, notamment catholiques, et a vocation à s'étendre aux penseurs et traditions intellectuelles marquants de l'humanité.

UCC privilégie une navigation par les personnes — auteurs, penseurs, collectifs, commentateurs et transmetteurs du savoir. Son glossaire explore le même corpus en sens inverse, à partir des concepts et des expressions qui unissent ou distinguent leurs œuvres et leurs positions.

## Découvrir UCC

| Espace | Rôle |
|---|---|
| [Penseurs](https://uckk.org/local/uckk/thinkers.php) | Entrer dans le corpus par les trajectoires humaines et intellectuelles. |
| [Glossaire](https://uckk.org/local/uckk/glossary.php) | Comparer les usages des mots et des concepts selon les auteurs, périodes et traditions. |
| [Corpus chrétien](https://uckk.org/local/uckk/christian.php) | Explorer le point de départ historique du projet. |
| [Voies et cours](https://uckk.org/local/uckk/programs.php) | Organiser les connaissances en parcours d'étude. |
| [Plans et lectures](https://uckk.org/local/uckk/ucc_study.php) | Consulter les plans de séminaire, leurs lectures, objectifs et évaluations. |
| [Médiathèque](https://uckk.org/local/uckk/mediatheque.php) | Retrouver les documents, œuvres, médias et références du corpus. |
| [Méthode](https://uckk.org/local/uckk/method.php) et [Transparence](https://uckk.org/local/uckk/transparency.php) | Comprendre la provenance éditoriale, les limites, et les distinctions d'autorité. |

## Principes éditoriaux

- **Relier plutôt qu'isoler** : situer les idées dans les personnes, œuvres, sources, époques et controverses qui leur donnent sens.
- **Distinguer les niveaux de lecture** : texte, histoire, interprétation, argumentation, symbolisme et confrontation critique.
- **Rendre les sources vérifiables** : indiquer les éditions, références, attributions, langues et incertitudes dans la mesure où elles sont établies.
- **Déclarer l'intervention de l'IA** : la sélection générale du corpus est assistée par l'intelligence artificielle. Ses propositions, synthèses et erreurs demeurent révisables.
- **Expliciter les choix du concepteur** : Pierre Teilhard de Chardin et *Le Dieu cosmique : À la recherche du Dieu d'Einstein*, de Jacques Languirand et Jean Proulx, sont deux ajouts déclarés. Ce dernier ouvrage sert de passerelle vers d'autres conceptions du divin, de la nature et du cosmos.
- **Préserver l'ouverture intellectuelle** : le corpus chrétien est un point de départ, pas une limite doctrinale définitive.

Le projet demeure indépendant. La présence d'une œuvre ou d'une doctrine dans le corpus ne signifie ni adhésion à toutes ses positions ni reconnaissance officielle du projet par une autorité ecclésiale. L'Univers-Cité chrétienne ne revendique pas de statut académique ou d'accréditation sur la seule base de cette documentation.

## Parcours d'étude : deux périmètres documentés

| | Site officiel — état annoncé le 17 décembre 2026 | Référentiel Atlas du dépôt |
|---|---|---|
| Voies | 11 | 10 |
| Unités | 110 plans de séminaire | 100 cours conceptuels |
| Organisation | Lectures, études et références éditoriales | 4 domaines Konnaxion et contrats pédagogiques |

Un plan de séminaire public ne se confond pas avec un cours Moodle ouvert ni avec un cours conceptuel Atlas. Les correspondances entre ces deux états doivent être réconciliées à partir des sources versionnées ; le dépôt ne prouve pas à lui seul la révision déployée du site.

## Architecture technique

Ce dépôt contient le composant Moodle historique `local_uckk`, dont le curriculum a adopté l'identité canonique UCC.

| Élément | Rôle |
|---|---|
| UCC / Atlas | Structure des voies et cours, progression et objectifs pédagogiques |
| Kristal | Références sémantiques et provenance, selon un state de corpus épinglé |
| Médiathèque | Ressources documentaires et leur état de publication |
| CertifiKation | Blueprints d'évaluation des maîtrises |
| Konnaxion | Organisation en domaines : Kreative, KonnectED, KeenKonnect, Ethikos |

Les identités canoniques UCC (par ex. `ucc:voie:arts-culture`, `UCC-ART-101`) sont distinctes des aliases historiques. Le composant technique `local_uckk` reste inchangé pour préserver la compatibilité des installations Moodle, de leurs données, capacités et services.

```mermaid
flowchart TD
    P[Penseurs, œuvres et concepts] --> E[Corpus et références]
    E --> V[Voies et plans UCC]
    V --> A[Atlas et campus Moodle]
    K[Kristal : projection de références] --> A
    M[Médiathèque : ressources] --> V
    A --> C[Activités et évaluations]
```

Ce schéma expose une organisation fonctionnelle, non une preuve de connexions opérationnelles entre tous les systèmes.

## Structure du dépôt

| Répertoire / fichier | Contenu |
|---|---|
| [`atlas/`](atlas/) | Manifestes, schémas, voies, registres, glossaire de projection et aliases |
| [`content/faculties/`](content/faculties/) | Profils facultaires JSON et contrats de présentation |
| [`classes/`](classes/) | Logique métier, registres, services Moodle et rendu |
| [`templates/`](templates/) · [`amd/src/`](amd/src/) | Templates Mustache et modules JavaScript |
| [`db/`](db/) | Schéma Moodle, capacités, événements, tâches et services |
| [`cli/`](cli/) | Validation, simulation de synchronisation et maintenance |
| [`lang/`](lang/) | Ressources d'interface observées en français et en anglais |
| [`tests/`](tests/) | Tests PHPUnit et scénarios Behat |
| [`version.php`](version.php) | Métadonnées du plugin Moodle |

## Installation et développement

Le dépôt est un plugin Moodle, pas une distribution Moodle autonome. La version examinée déclare :

- Composant : `local_uckk`
- Release : `2.0.0-UCC`
- Version numérique : `2026092402`
- Version Moodle minimale déclarée : `2025041400`

Avant tout déploiement, vérifier les dépendances, la compatibilité de l'installation cible, les sauvegardes et la correspondance exacte entre les sources et le site en production. Ne pas renommer le composant Moodle pour suivre un changement de marque.

Depuis la racine d'une installation Moodle de test correctement configurée, valider les profils et réaliser une simulation Atlas :

```bash
php local/uckk/cli/validate_faculties.php --strict --json
php local/uckk/cli/sync_atlas.php --dry-run --json
```

Exécuter ensuite les tests PHPUnit et Behat de l'installation cible. Une simulation ne réalise pas une synchronisation, et la présence des tests ne constitue pas une qualification de la release en production.

### Documentation technique

- [Architecture UCC](UCC_ARCHITECTURE_FINAL.md)
- [Curriculum Atlas 2.0](UCC_CURRICULUM.md)
- [Couverture documentaire](UCC_COVERAGE_REPORT.md)
- [Guide de migration](UCC_MIGRATION.md)
- [Notes de version](UCC_RELEASE_NOTES.md)
- [Rapport de validation historique](UCC_VALIDATION_REPORT.md)
- [Wiki du projet](https://github.com/Rejean-McCormick/Univers-Cite-Chretienne/wiki)

Les documents historiques et en-têtes du code conservent parfois des noms antérieurs. Ils servent de référence à leur révision et ne remplacent pas la présentation actuelle du projet : **Univers-Cité chrétienne**.

## Contribuer et signaler une correction

L'UCC accueille les corrections argumentées. Pour signaler une erreur, identifier la page ou l'entrée concernée, préciser la difficulté, joindre des références vérifiables et distinguer correction factuelle, clarification de traduction et désaccord interprétatif.

- [Ouvrir une demande sur GitHub](https://github.com/Rejean-McCormick/Univers-Cite-Chretienne/issues)
- [Contacter le projet](https://uckk.org/local/uckk/contact.php)

Les références, traductions, documents et médias demeurent soumis à leurs droits propres. Les fichiers du plugin comportent des mentions GNU GPL v3 ou ultérieure ; cela ne confère pas automatiquement cette licence à l'ensemble du corpus éditorial, aux œuvres ou aux documents tiers.

---

**Univers-Cité chrétienne** · [ucc.uckk.org](https://ucc.uckk.org/)  
Encyclopédie relationnelle en construction.
