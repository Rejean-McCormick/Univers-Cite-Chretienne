# UCC — Univers-Cité Catho
## Curriculum canonique final — v2.0

Ce document décrit le curriculum canonique livré avec le plugin Moodle `local_uckk`. **UCC** est l’identité fonctionnelle et éditoriale; `local_uckk` et les anciens codes UCKK restent une couche de compatibilité technique.

## Architecture

`World Konnaxion → UCC → 4 domaines → 10 voies → 100 cours → Kristal / Médiathèque / CertifiKation`

| Domaine | Porte | Fonction | Voies | Cours |
|---|---|---|---:|---:|
| **Kreative** | **Créer** | Explorer et produire les formes symboliques, artistiques, littéraires et culturelles liées au corpus. | 2 | 20 |
| **KonnectED** | **Comprendre** | Étudier les concepts, sources, positions, arguments et controverses du corpus. | 3 | 30 |
| **KeenKonnect** | **Servir** | Relier le corpus aux métiers, aux institutions, aux sciences appliquées et aux œuvres de service. | 3 | 30 |
| **Ethikos** | **Gouverner** | Former au jugement, à la délibération, au droit, à la gouvernance et au bien commun sans confondre doctrine, faits et choix politiques. | 2 | 20 |

## Contrat de chaque cours

Chaque cours possède un identifiant canonique `UCC-XXX-NNN`, un alias technique hérité, un domaine principal et des surfaces liées. Il contient également :

- un `kristal_alignment` épinglé sur un `state_id`, avec `theme_ref` canoniques et preuves disponibles;
- un `corpus_readiness` qui mesure uniquement la **couverture documentaire** du state Kristal courant;
- un `learning_design` (question directrice, objectifs, séquence pédagogique);
- un `mediatheque_contract` (concepts, rôles de ressource, provenance et portée);
- un `assessment_blueprint` CertifiKation (compétences, types d’items, preuves et règle de réussite).

Le score de couverture n’est **ni une mesure de vérité, ni une note doctrinale, ni une reconnaissance ecclésiale**.

## Créer — Kreative

**Question directrice :** Comment le corpus s’exprime-t-il dans les arts, les lettres, les langues et la culture?

### ART — Voie des Arts, de la beauté et de la culture

Identité canonique : `ucc:voie:arts-culture` · alias legacy : `voie_grand_jeu_social` / `GJS`

| Cours | Titre | Couverture |
|---|---|---|
| `UCC-ART-101` | Beauté, création et contemplation | strong (79) |
| `UCC-ART-102` | Image, icône et représentation | developed (59) |
| `UCC-ART-103` | Architecture, espace et sacré | strong (80) |
| `UCC-ART-104` | Musique, chant et liturgie | strong (85) |
| `UCC-ART-105` | Littérature et imagination chrétienne | strong (77) |
| `UCC-ART-106` | Théâtre, cinéma et récit | developed (73) |
| `UCC-ART-107` | Art populaire, dévotion et culture | developed (69) |
| `UCC-ART-108` | Modernité, rupture et création | developed (65) |
| `UCC-ART-109` | Artistes catholiques et trajectoires publiques | developed (61) |
| `UCC-ART-110` | Projet : atlas culturel catholique | developed (64) |

### LET — Voie du Langage, des lettres et de la transmission

Identité canonique : `ucc:voie:langage-lettres` · alias legacy : `voie_linguistique_architecture_du_sens` / `LI`

| Cours | Titre | Couverture |
|---|---|---|
| `UCC-LET-101` | Langage, signe et parole | developed (69) |
| `UCC-LET-102` | Écriture, texte et interprétation | developed (62) |
| `UCC-LET-103` | Langues de transmission : grec, latin et vernaculaires | developed (70) |
| `UCC-LET-104` | Traduction et fidélité du sens | developed (69) |
| `UCC-LET-105` | Rhétorique, prédication et argumentation | developed (66) |
| `UCC-LET-106` | Littératures chrétiennes et mondes francophones | developed (62) |
| `UCC-LET-107` | Langues, peuples et contextes culturels | developed (68) |
| `UCC-LET-108` | Terminologie théologique et distinctions doctrinales | strong (77) |
| `UCC-LET-109` | Glossaires, ontologies et Kristal | strong (82) |
| `UCC-LET-110` | Projet : corpus linguistique catholique situé | developed (65) |

## Comprendre — KonnectED

**Question directrice :** Que dit le corpus, quelles sont ses sources et comment les connaissances s’articulent-elles?

### SCI — Voie de la Création, des sciences et de l’écologie

Identité canonique : `ucc:voie:creation-sciences-ecologie` · alias legacy : `voie_ecologie` / `ECL`

| Cours | Titre | Couverture |
|---|---|---|
| `UCC-SCI-101` | Création, nature et cosmos | strong (97) |
| `UCC-SCI-102` | Science et foi | strong (80) |
| `UCC-SCI-103` | Controverses scientifiques et réception historique | developed (70) |
| `UCC-SCI-104` | Évolution, humanité et création | strong (78) |
| `UCC-SCI-105` | Écologie et interdépendance du vivant | strong (75) |
| `UCC-SCI-106` | Ressources, pauvreté et justice environnementale | developed (74) |
| `UCC-SCI-107` | Progrès, technique et limites | developed (67) |
| `UCC-SCI-108` | Vie, corps et soin | developed (59) |
| `UCC-SCI-109` | Communauté, territoire et responsabilité | developed (74) |
| `UCC-SCI-110` | Projet : dossier science-foi-écologie | strong (79) |

### THE — Voie de la Théologie, de l’Écriture et de la Tradition

Identité canonique : `ucc:voie:theologie-tradition` · alias legacy : `voie_ecosysteme_digital_koa` / `KOA`

| Cours | Titre | Couverture |
|---|---|---|
| `UCC-THE-101` | Lire l’Écriture : texte, canon et interprétation | developed (62) |
| `UCC-THE-102` | Révélation, Tradition et développement doctrinal | strong (84) |
| `UCC-THE-103` | Trinité et langage sur Dieu | strong (82) |
| `UCC-THE-104` | Christologie : personne, incarnation et salut | strong (83) |
| `UCC-THE-105` | Grâce, salut et résurrection | strong (84) |
| `UCC-THE-106` | Eucharistie, liturgie et présence | partial (50) |
| `UCC-THE-107` | Marie et mariologie | developed (67) |
| `UCC-THE-108` | Autorité, doctrine et réception | strong (76) |
| `UCC-THE-109` | Mystique, contemplation et vie intérieure | strong (82) |
| `UCC-THE-110` | Projet : dossier théologique sourcé | developed (72) |

### PHI — Voie de la Philosophie, de la métaphysique et de la personne

Identité canonique : `ucc:voie:philosophie-personne` · alias legacy : `voie_metaphysique` / `ME`

| Cours | Titre | Couverture |
|---|---|---|
| `UCC-PHI-101` | Être, réel et causalité | strong (93) |
| `UCC-PHI-102` | Vérité, connaissance et certitude | strong (91) |
| `UCC-PHI-103` | Personne, âme et corps | developed (66) |
| `UCC-PHI-104` | Conscience, liberté et responsabilité | strong (80) |
| `UCC-PHI-105` | Bien, bonheur et vertus | strong (81) |
| `UCC-PHI-106` | Mal, souffrance et providence | strong (82) |
| `UCC-PHI-107` | Temps, création et devenir | developed (73) |
| `UCC-PHI-108` | Universaux, nature et loi naturelle | developed (62) |
| `UCC-PHI-109` | Philosophie chrétienne et pluralité des écoles | partial (51) |
| `UCC-PHI-110` | Projet : dossier philosophique Kristal | developed (62) |

## Servir — KeenKonnect

**Question directrice :** Comment le savoir se matérialise-t-il dans l’éducation, la santé et les œuvres de service?

### OEU — Voie des Œuvres, des institutions et de l’administration

Identité canonique : `ucc:voie:oeuvres-institutions` · alias legacy : `voie_architecture_sociotechnique` / `AS`

| Cours | Titre | Couverture |
|---|---|---|
| `UCC-OEU-101` | Œuvres catholiques : formes, missions et responsabilités | strong (75) |
| `UCC-OEU-102` | Gouvernance, rôles et autorité | strong (78) |
| `UCC-OEU-103` | Administration, procédures et continuité | developed (57) |
| `UCC-OEU-104` | Propriété, ressources et viabilité | developed (64) |
| `UCC-OEU-105` | Archives, données et provenance | strong (86) |
| `UCC-OEU-106` | Travail, équipes et justice organisationnelle | developed (67) |
| `UCC-OEU-107` | Infrastructures, technique et service | developed (65) |
| `UCC-OEU-108` | Audit, qualité et reddition de comptes | developed (69) |
| `UCC-OEU-109` | Crise, résilience et protection des personnes | developed (65) |
| `UCC-OEU-110` | Projet : concevoir une œuvre catholique de service | developed (67) |

### EDU — Voie de l’Éducation, des universités et de la transmission

Identité canonique : `ucc:voie:education-universites` · alias legacy : `voie_ia_gouvernable` / `IA`

| Cours | Titre | Couverture |
|---|---|---|
| `UCC-EDU-101` | Finalités de l’éducation et formation de la personne | developed (72) |
| `UCC-EDU-102` | Histoire des écoles catholiques | developed (71) |
| `UCC-EDU-103` | Universités catholiques, recherche et savoir | strong (86) |
| `UCC-EDU-104` | Pédagogie, liberté et conscience | strong (83) |
| `UCC-EDU-105` | Enseigner les humanités et la théologie | developed (62) |
| `UCC-EDU-106` | Sciences et formation professionnelle | developed (65) |
| `UCC-EDU-107` | Langues, culture et transmission | partial (54) |
| `UCC-EDU-108` | Pauvreté, accès et justice éducative | developed (70) |
| `UCC-EDU-109` | Apprentissage numérique, IA et responsabilité | developed (69) |
| `UCC-EDU-110` | Projet : cartographie mondiale des œuvres éducatives catholiques | developed (64) |

### SAN — Voie de la Santé, du soin et de la dignité

Identité canonique : `ucc:voie:sante-soin` · alias legacy : `voie_intervention_sociale_systemes_humains` / `IS`

| Cours | Titre | Couverture |
|---|---|---|
| `UCC-SAN-101` | Dignité de la personne et relation de soin | developed (61) |
| `UCC-SAN-102` | Corps, vulnérabilité et souffrance | developed (59) |
| `UCC-SAN-103` | Présence, empathie et accompagnement | strong (75) |
| `UCC-SAN-104` | Vie, violence et décisions difficiles | developed (68) |
| `UCC-SAN-105` | Pauvreté et déterminants sociaux du soin | developed (72) |
| `UCC-SAN-106` | Crise, deuil et continuité de vie | developed (70) |
| `UCC-SAN-107` | Vieillissement, handicap et inclusion | developed (64) |
| `UCC-SAN-108` | Hôpitaux, cliniques et gouvernance du soin | strong (80) |
| `UCC-SAN-109` | Œuvres catholiques de santé dans le monde | developed (61) |
| `UCC-SAN-110` | Projet : atlas mondial des œuvres cliniques catholiques | partial (54) |

## Gouverner — Ethikos

**Question directrice :** Comment analyser les responsabilités économiques, juridiques, politiques et institutionnelles?

### ECO — Voie de l’Économie, du travail et de la justice sociale

Identité canonique : `ucc:voie:economie-travail` · alias legacy : `voie_economie` / `EC`

| Cours | Titre | Couverture |
|---|---|---|
| `UCC-ECO-101` | Travail, dignité et vocation professionnelle | developed (62) |
| `UCC-ECO-102` | Propriété, usage et responsabilité | developed (71) |
| `UCC-ECO-103` | Économie, don et réciprocité | strong (86) |
| `UCC-ECO-104` | Marchés, échange et contrat | developed (69) |
| `UCC-ECO-105` | Pauvreté, redistribution et justice sociale | developed (74) |
| `UCC-ECO-106` | Entreprise, coopération et corps intermédiaires | developed (69) |
| `UCC-ECO-107` | Finance, dette et responsabilité | developed (69) |
| `UCC-ECO-108` | Communs, philanthropie et œuvres | developed (74) |
| `UCC-ECO-109` | Technique, plateformes et transformation du travail | developed (67) |
| `UCC-ECO-110` | Projet : dossier d’économie sociale catholique | developed (71) |

### GOV — Voie du Droit, de la politique et du bien commun

Identité canonique : `ucc:voie:droit-politique-bien-commun` · alias legacy : `voie_sciences_politiques` / `SP`

| Cours | Titre | Couverture |
|---|---|---|
| `UCC-GOV-101` | Autorité, légitimité et bien commun | strong (84) |
| `UCC-GOV-102` | Loi, loi naturelle et institutions | strong (80) |
| `UCC-GOV-103` | Subsidiarité, solidarité et corps intermédiaires | strong (76) |
| `UCC-GOV-104` | Droits, liberté religieuse et pluralisme | strong (79) |
| `UCC-GOV-105` | Représentation, participation et décision collective | strong (82) |
| `UCC-GOV-106` | Église, État et institutions publiques | strong (78) |
| `UCC-GOV-107` | Colonisation, pouvoir et réception historique | developed (60) |
| `UCC-GOV-108` | Guerre, paix et non-violence | partial (45) |
| `UCC-GOV-109` | Désaccord politique, prudence et conscience | strong (83) |
| `UCC-GOV-110` | Projet : dossier de gouvernance et bien commun | strong (79) |

## Frontières d’autorité

- **Kristal** : concepts, positions, sources, provenance et relations épistémiques.
- **UCC / Atlas** : structure pédagogique, voies, cours, progression et activités.
- **Médiathèque** : identité et état de publication des ressources.
- **CertifiKation** : évaluation de maîtrises à partir de blueprints épinglés.
- **Konnaxion** : surfaces de prolongement du même corpus — Kreative, KonnectED, KeenKonnect, Ethikos.

Pour les matières politiques et de gouvernance, l’UCC distingue doctrine, faits, interprétations, arguments et choix de politique publique; les contenus visent l’analyse et la délibération, pas une consigne politique.
