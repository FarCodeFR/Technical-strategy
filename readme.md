# Looply — Dossier d'architecture (ADR)

> Marketplace de seconde main pour les vêtements et les objets déco, avec recherche de proximité et paiement en ligne entre particuliers.

Ce dépôt documente les décisions d'architecture de Looply sous forme d'ADR (*Architecture Decision Record*). Chaque document expose un problème, les options comparées, le choix proposé, ses conséquences et les conditions de réexamen.

- **Cours** : Stratégie technique — M2 Lead Developer Front-End, ECV Nantes, groupe B.
- **Auteurs** : Julie (Produit / Business), Émilie (Architecte / Infra), Vic (Sécurité / Conformité), Timothé (Tech Lead).
- **Dernière mise à jour** : 18/12/2026.
- **État du dossier** : les ADR 0001 à 0007 sont au statut **À valider** ; l'ADR-0008 (benchmark) reste **Proposée**. La validation collective et les vérifications sur l'application restent à réaliser.

## Sommaire

1. [Objectif du dépôt](#1-objectif-du-dépôt)
2. [Contexte du projet](#2-contexte-du-projet)
3. [Structure du dépôt](#3-structure-du-dépôt)
4. [Livrables et avancement](#4-livrables-et-avancement)
5. [Registre des ADR](#5-registre-des-adr)
6. [Convention de rédaction](#6-convention-de-rédaction)
7. [Principes d'architecture](#7-principes-darchitecture)
8. [Architecture cible](#8-architecture-cible)
9. [Workflow de contribution](#9-workflow-de-contribution)
10. [Checklist de restitution](#10-checklist-de-restitution)

## 1. Objectif du dépôt

Garder une trace claire, datée et justifiée de chaque décision structurante : pourquoi ce choix, avec quelles contraintes, quels compromis et quand le réexaminer.

**Un ADR = une décision structurante.** La [synthèse du dossier](docs/adr.md) relie les décisions ; l'[architecture cible](docs/Architecture-cible.md) décrit leur trajectoire, l'équipe et les hypothèses économiques.

## 2. Contexte du projet

### Besoins fonctionnels

- Géolocalisation et recherche d'annonces à proximité.
- Paiement en ligne, suivi des commandes et reversement aux vendeurs.
- Gestion des profils, des annonces, des disponibilités et des échanges.

### Contraintes

- Projet lancé par un profil non technique en no-code / low-code, sur Next.js et Firebase.
- Pics de trafic ×10 à absorber ; volumes absolus et durée des pics à mesurer.
- Ressources limitées, avec une croissance de 2 à 6 profils de développement à un an.
- Protection des données personnelles et exigences liées au paiement, traitées dans les ADR dédiés.
- Migration progressive pour conserver la capacité de livrer des fonctionnalités.

Les cinq axes transversaux sont la **scalabilité**, la **fiabilité**, la **sécurité**, l'**évolution métier** et la **maintenabilité**. Le coût global, les compétences, la disponibilité et le support complètent l'analyse.

## 3. Structure du dépôt

```text
.
├── readme.md
└── docs/
    ├── adr.md
    ├── Architecture-cible.md
    └── adr/
        ├── 0001-stack-technique.md
        ├── 0002-service-paiement.md
        ├── 0003-infrastructure-kubernetes.md
        ├── 0004-geolocalisation.md
        ├── 0005-architecture-hexagonale.md
        ├── 0006-donnees-personnelles-securite.md
        ├── 0007-strategie-de-rendu.md
        └── 0008-benchmark-stacks.md
```

**Nommage** : `NNNN-titre-en-kebab-case.md`, avec une numérotation séquentielle sur quatre chiffres, jamais réutilisée. Le nom historique du fichier 0003 est conservé ; son contenu compare Kubernetes aux solutions managées.

## 4. Livrables et avancement

- **[Synthèse des décisions](docs/adr.md)** : rédigée, avec contexte, options, choix proposés et ordre de mise en œuvre ; à valider.
- **[Architecture cible](docs/Architecture-cible.md)** : trajectoire, organisation et critères de déclenchement documentés ; coûts partiels calculés à partir des hypothèses initiales. Rémunérations, locaux, charges employeur et devis de services restent à confirmer.
- **ADR 0001 à 0007** : contextes, parties prenantes, facteurs, options, décisions et conséquences complétés ; à valider.
- **[Benchmark 0008](docs/adr/0008-benchmark-stacks.md)** : version atelier / main conservée (statut **Proposée**, 27/11/2026) ; à relire en groupe.
- **Restitution finale** : support pour la séance 6 non présent dans le dépôt.

L'avancement distingue la rédaction terminée, la validation par le groupe et la mise en œuvre dans l'application. Aucun test de charge ni déploiement n'est attesté par ce dépôt documentaire.

## 5. Registre des ADR

Les ADR 0001 à 0007 sont au statut **À valider** (dates du 01/12 au 12/12/2026). L'ADR-0008 est **Proposée** (27/11/2026). Les décisions concernent principalement les horizons un et trois ans, les six mois constituant l'existant déclaré.

### ADR-0001 — [Choix de la stack technique](docs/adr/0001-stack-technique.md)

- **Type** : Applicatif.
- **Question** : conserver, faire évoluer ou remplacer Next.js + Firebase ?
- **Options** : conserver l'existant ; adopter un monolithe modulaire ; passer aux microservices.
- **Choix proposé** : Next.js + API NestJS modulaire + PostgreSQL, avec migration progressive et maintien possible de Firebase Auth et Storage.

### ADR-0002 — [Service de paiement](docs/adr/0002-service-paiement.md)

- **Type** : Applicatif.
- **Question** : comment gérer paiement, commission et reversement sans construire les services financiers ?
- **Options** : intégration directe dans le monolithe ; module dédié avec prestataire marketplace ; service d'orchestration autonome.
- **Choix proposé** : module Paiement avec Stripe Connect et parcours hébergés, alternatives prestataires documentées ; extraction conditionnelle.

### ADR-0003 — [Infrastructure et scalabilité](docs/adr/0003-infrastructure-kubernetes.md)

- **Type** : Applicatif.
- **Question** : comment absorber les pics ×10 et exploiter l'application ?
- **Options** : hébergement managé actuel ; Kubernetes ; conteneurs et base managés.
- **Choix proposé** : Cloud Run et PostgreSQL managé, avec observabilité, capacité SQL et reprise ; Kubernetes soumis à un besoin démontré.

### ADR-0004 — [Géolocalisation et recherche de proximité](docs/adr/0004-geolocalisation.md)

- **Type** : Fonctionnel.
- **Question** : comment chercher par distance sans révéler l'adresse d'un particulier ?
- **Options** : geohash dans Firestore ; PostGIS ; index de recherche externe.
- **Choix proposé** : PostGIS dans le PostgreSQL commun, avec localisation publique approximative.

### ADR-0005 — [Organisation du code](docs/adr/0005-architecture-hexagonale.md)

- **Type** : Applicatif.
- **Question** : comment isoler les règles métier et préparer les évolutions ?
- **Options** : couches techniques ; architecture hexagonale ; regroupement par fonctionnalité sans règles de dépendance.
- **Choix proposé** : modules métier avec ports et adaptateurs, adoption progressive et frontières de données explicites.

### ADR-0006 — [Données personnelles et sécurité](docs/adr/0006-donnees-personnelles-securite.md)

- **Type** : Applicatif.
- **Question** : comment protéger profils, localisation, messages et données de transaction ?
- **Options** : protections Firebase seules ; renfort applicatif ; délégation maximale aux fournisseurs.
- **Choix proposé** : contrôles applicatifs et mesures organisationnelles en complément des prestataires, avec minimisation, conservation et suppression documentées.

### ADR-0007 — [Stratégie de rendu](docs/adr/0007-strategie-de-rendu.md)

- **Type** : Applicatif.
- **Question** : comment concilier SEO, fraîcheur et tenue en charge ?
- **Options** : tout SSR ; tout statique avec client ; rendu adapté au type de page.
- **Choix proposé** : SSG/ISR pour les contenus publics appropriés, rendu dynamique pour les espaces privés, caches et invalidation explicites.

### ADR-0008 — [Benchmark comparatif de stacks](docs/adr/0008-benchmark-stacks.md)

- **Statut** : Proposée (27/11/2026).
- **Type** : Applicatif.
- **Question** : quelle stack backend et quel hébergement répondent le mieux aux critères pondérés ?
- **Options** : Next.js + Firebase ; Next.js + API + PostgreSQL sur conteneurs managés ; microservices sur Kubernetes.
- **Choix proposé** : candidat B à un an, avec **3,80 / 5**, sous réserve du budget et des compétences. Les notes ne sont pas des résultats de performance.

Ajouter une entrée au registre pour chaque nouvel ADR.

## 6. Convention de rédaction

### Statuts

- **Proposée** : rédaction en cours.
- **À valider** : rédaction prête pour relecture par le groupe.
- **Validée** : décision adoptée collectivement, avec date de validation.
- **Remplacée** : décision remplacée par un nouvel ADR identifié et lié.
- **Dépréciée** : décision qui n'est plus applicable, avec motif documenté.

La date du statut est mise à jour à chaque changement. Compléter un document ne vaut pas validation collective.

### Types

- **Applicatif** : décision technique, d'infrastructure, de sécurité ou d'organisation du code.
- **Fonctionnel** : décision sur le comportement produit ou les règles métier.

### Immutabilité

Le contenu décisionnel d'un ADR validé n'est pas réécrit. Un nouvel ADR décrit le changement, sa date et le lien vers la décision remplacée. L'ancien reçoit uniquement le statut « Remplacée » et un lien vers son successeur.

### Gabarit de rédaction

```markdown
# ADR-NNNN : Titre de la décision

- **Produit** : Looply
- **Type** : Applicatif ou Fonctionnel
- **Statut** : Proposée
- **Date du statut** : AAAA-MM-JJ
- **Auteurs** : personnes et rôles

## 1. Contexte

Décrire l'existant, les besoins, les contraintes et les horizons concernés.

## 2. Parties prenantes

Lister les personnes, leurs rôles et leur intérêt dans la décision.

## 3. Énoncé du problème

Formuler la question précise à trancher.

## 4. Facteurs de décision

Relier les critères aux besoins, à l'équipe et au coût global.

## 5. Options envisagées

Présenter au moins deux options réelles, dont le maintien de l'existant.
Pour chacune : description, avantages, limites et adéquation aux critères.

## 6. Décision prise et impacts

Indiquer le choix, ses raisons, la trajectoire, les conséquences positives
et négatives, ainsi que les conditions de réexamen.

## Liens

Ajouter les ADR liés et les sources techniques ou réglementaires utilisées.
```

### Règles de qualité et de lisibilité

- Une décision structurante par fichier, justifiée par les critères.
- Des options réelles, avec conséquences négatives et condition de réexamen explicites.
- Une distinction entre faits du dossier, hypothèses proposées et résultats mesurés.
- Des listes ou sous-sections pour les descriptions longues ; des tableaux uniquement pour des données courtes comparables, comme les notes du benchmark.
- Des liens Markdown relatifs entre fichiers et des références officielles pour les points techniques ou réglementaires.
- Une cohérence avec l'architecture cible et les autres ADR.

## 7. Principes d'architecture

- **Monolithe modulaire à un an** : définir les domaines avant de multiplier les déploiements.
- **Architecture hexagonale** : le métier dépend d'interfaces ; les adaptateurs portent les intégrations base, framework et prestataires.
- **Intégrité métier** : contrôler prix, disponibilité, réservation et transitions de paiement côté serveur, indépendamment du cache.
- **Protection des données** : limiter les informations collectées et publiées, vérifier les droits et isoler les contenus privés des caches partagés.
- **Évolution fondée sur des besoins observés** : extraire des services et envisager Kubernetes seulement avec une justification et une capacité d'exploitation.

## 8. Architecture cible

### À 6 mois — existant déclaré

- Monolithe Next.js + Firebase.
- 2 développeurs et 1 designer, soit 3 personnes.
- Salaire initial indiqué : 3 000 € brut par personne ; pas de loyer ni d'achat matériel prévus.

### À 1 an — recommandation

- Next.js + API NestJS modulaire, PostgreSQL / PostGIS et conteneurs managés.
- 5 développeurs, 1 Lead Developer et 1 designer, soit 7 personnes.
- Montant salarial initial : 1 800 € par personne, nature à confirmer ; loyer envisagé de 1 500 € par mois et postes de travail à financer.

### À 3 ans — évolution conditionnelle

- Services autonomes ciblés, point d'entrée commun et données sous la responsabilité de chaque service ; maintien du modulith pour les autres domaines.
- 12 développeurs, 1 Lead Developer, 1 Lead Tech, 2 designers, 1 PO, 1 Scrum Master et 1 testeur, soit 19 personnes.
- Montant salarial initial : 1 800 € par personne ; loyer de 700 € par mois à justifier au regard de l'effectif ; équipement et exploitation à financer.

Les [détails de l'architecture cible](docs/Architecture-cible.md) explicitent les calculs, les limites des hypothèses et les conditions de déclenchement. Les montants hérités sont conservés pour traçabilité ; ils ne sont pas présentés comme une grille salariale ou un budget validés.

## 9. Workflow de contribution

1. Créer une branche `adr/NNNN-titre-court`.
2. Copier le gabarit dans un fichier numéroté et rédiger au statut **Proposée**.
3. Compléter options, conséquences, sources et renvois, puis passer à **À valider**.
4. Faire relire par au moins un autre membre du groupe ; le Tech Lead vérifie la cohérence globale.
5. Après validation collective, passer à **Validée** et mettre à jour la date.
6. Mettre à jour le registre et l'avancement ; créer un nouvel ADR si une décision validée change.

Responsabilités :

- **Timothé — Tech Lead** : cohérence, registre, contrats métier et restitution.
- **Émilie — Architecte / Infra** : stack, infrastructure, capacité, coûts techniques et reprise.
- **Vic — Sécurité / Conformité** : paiement, données personnelles et contrôles d'accès.
- **Julie — Produit / Business** : besoins, priorités, parcours et arbitrages économiques.

## 10. Checklist de restitution

### Rédaction des ADR

- [x] ADR 0001 à 0008 renseignés : métadonnées et six sections attendues.
- [x] Options, choix justifiés, conséquences négatives et conditions de réexamen documentés.
- [x] Cinq axes d'analyse couverts dans le dossier.
- [x] Pondération préexistante conservée, scores du benchmark vérifiés et limites explicites.
- [x] Grands tableaux remplacés par des listes ; tableau chiffré compact conservé.
- [x] Registre, synthèse et renvois internes mis à jour.
- [ ] Relecture du groupe et validation collective de chaque ADR.

### Dossier global et préparation de la mise en œuvre

- [x] Trajectoire et conditions de déclenchement documentées à un et trois ans.
- [x] Effectifs harmonisés et sous-totaux budgétaires explicités.
- [ ] Hypothèses salariales, locaux, charges employeur et devis confirmés.
- [ ] Prototype, tests de charge ×10, contrôles du paiement et restauration réalisés dans le projet applicatif.
- [ ] Support de restitution pour la séance 6 préparé.
