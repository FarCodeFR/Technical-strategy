# ADR-0001 : Choix de la stack technique

- **Produit** : Looply
- **Type** : Applicatif
- **Statut** : À valider
- **Date du statut** : 2026-12-01
- **Auteurs** : Timothé (Tech Lead), Émilie (Architecte / Infra)

## 1. Contexte

Looply est une marketplace de vêtements et d'objets de décoration de seconde main, avec recherche de proximité et paiement entre particuliers. Le dossier décrit, à six mois, un monolithe Next.js avec Firebase Auth, Firestore, Storage et Cloud Functions, développé par deux développeurs et un designer après un démarrage en no-code / low-code.

À un an, l'équipe prévue comprend cinq développeurs, un Lead Developer et un designer. Elle doit ajouter des fonctionnalités, protéger les transactions et absorber des pics de trafic ×10 avec un budget limité. Aucune mesure de charge, facture d'exploitation ou implémentation applicative n'est fournie dans ce dépôt : les performances attendues restent à vérifier.

À trois ans, la cible ouvre la possibilité de services indépendants. Cette échéance ne suffit pas à justifier leur extraction : leur utilité dépendra des besoins de déploiement, de charge et d'organisation observés.

## 2. Parties prenantes

- **Timothé — Tech Lead** : cohérence des modules, contrats d'API et qualité des migrations ; organise la relecture technique.
- **Émilie — Architecture / Infra** : déploiement, capacité, sauvegardes et suivi des coûts.
- **Vic — Sécurité / Conformité** : contrôle d'accès, protection des données et limites de responsabilité des prestataires.
- **Julie — Produit / Business** : ordre des migrations et arbitrage entre fonctionnalités, coût et risque d'interruption.
- **Équipe de développement** : entretien du code, montée en compétence SQL et exploitation quotidienne.

## 3. Énoncé du problème

Quelle évolution de la stack permet de développer Looply à six développeurs, de fiabiliser les ventes et de tenir les pics ×10, tout en conservant la possibilité d'extraire des services à trois ans ?

## 4. Facteurs de décision

- **Scalabilité** : rendre le backend réplicable, limiter les requêtes coûteuses et vérifier la capacité de la base sous charge.
- **Fiabilité / disponibilité** : assurer la cohérence des annonces, réservations et commandes, avec restauration testée et retour arrière documenté.
- **Sécurité** : vérifier les droits côté serveur et isoler les accès aux données et aux prestataires.
- **Évolution métier** : faire évoluer les commissions, réservations et recherches sans réécrire tous les parcours.
- **Maintenabilité** : attribuer une responsabilité claire à chaque module pour faciliter le travail en parallèle.
- **Coût global** : intégrer la migration, la base managée, l'observabilité et le temps d'exploitation.
- **Compétences** : conserver TypeScript ; prévoir un apprentissage de SQL, de NestJS et des conteneurs.
- **Support / pérennité** : choisir des versions maintenues et documenter les dépendances, leurs mises à jour et les procédures de sortie.

## 5. Options envisagées

### Option 1 — Conserver Next.js et Firebase

Le frontend et le backend restent dans le projet Next.js ; Firebase assure l'identité, les données, les fichiers et les traitements événementiels.

- **Avantages** : pas de migration immédiate ; peu d'infrastructure à exploiter ; continuité avec les compétences et le produit existants.
- **Limites** : relations entre données et recherches complexes à organiser dans le modèle documentaire ; dépendance aux API Firebase ; coût lié au profil des lectures et écritures.
- **Fiabilité** : Firestore propose des transactions atomiques. Il peut donc gérer des mises à jour cohérentes ; PostgreSQL n'est pas choisi parce que Firebase serait dépourvu de transactions. [Documentation Firestore](https://firebase.google.com/docs/firestore/manage-data/transactions).
- **Pertinence** : option de repli si l'équipe reste à deux développeurs ou si la migration ne produit aucun bénéfice mesurable.

### Option 2 — Next.js et backend modulaire NestJS avec PostgreSQL

Next.js reste le frontend. Une API TypeScript NestJS regroupe les domaines dans un seul backend déployable, organisé en modules : c'est le modulith. PostgreSQL managé devient la base métier, avec PostGIS pour la recherche de proximité. L'API est conteneurisée et hébergée sur Cloud Run.

- **Avantages** : langage commun avec le frontend ; frontières métier explicites ; accès aux données centralisé ; requêtes relationnelles et contraintes d'intégrité adaptées aux commandes et réservations. [Contraintes PostgreSQL](https://www.postgresql.org/docs/current/ddl-constraints.html).
- **Limites** : migration des données, coût permanent de la base, gestion des connexions et apprentissage de nouveaux outils.
- **Maintenabilité** : les modules NestJS permettent de contrôler les services exposés aux autres modules ; l'isolation du métier doit néanmoins être imposée par les conventions du projet. [Modules NestJS](https://docs.nestjs.com/modules).
- **Pertinence** : compromis retenu pour l'équipe de six développeurs et les besoins relationnels de la marketplace.

### Option 3 — Passer immédiatement aux microservices

Chaque domaine dispose de son déploiement et de ses données ; les échanges passent par des API ou des événements. Kubernetes est une possibilité d'hébergement, pas une condition nécessaire aux microservices.

- **Avantages** : évolutions et capacité indépendantes lorsque les domaines ont des contraintes différentes ; responsabilités adaptées à plusieurs équipes autonomes.
- **Limites** : contrats réseau, pannes partielles, cohérence distribuée, supervision et déploiements multiplient le travail d'exploitation.
- **Coût / compétences** : disproportionné tant que la petite équipe doit surtout développer le produit et stabiliser ses frontières métier.
- **Pertinence** : cible possible à trois ans, après identification de domaines réellement autonomes.

### Comparaison au regard des priorités

- **Livraison et coût à court terme** : l'option 1 évite la migration ; l'option 2 demande un investissement limité et progressif ; l'option 3 ajoute le plus de travail transversal.
- **Fiabilité des ventes et évolution métier** : l'option 2 regroupe les transactions dans une base relationnelle ; l'option 1 demande une modélisation documentaire adaptée ; l'option 3 exige des mécanismes de coordination entre services.
- **Pics de trafic** : les trois options nécessitent des tests et des limites de capacité. L'option 2 permet de répliquer l'API ; l'option 3 ne devient avantageuse que si certains domaines doivent monter en charge séparément.
- **Sécurité** : aucune stack ne garantit la conformité. L'option 2 concentre les règles d'accès dans l'API ; l'option 3 multiplie les identités et échanges à sécuriser.
- **Équipe et portabilité** : l'option 2 prépare des frontières de service et réduit la dépendance au modèle Firestore, tout en gardant un seul backend à exploiter.

## 6. Décision prise et impacts

### Choix soumis à validation

**Retenir l'option 2 à l'horizon un an**, conformément au [benchmark ADR-0008](0008-benchmark-stacks.md). Le gain attendu porte sur la structure du code et les besoins relationnels, sans imposer immédiatement le coût des systèmes distribués.

Firebase Auth et Storage peuvent être conservés derrière des adaptateurs. La migration de Firestore n'impose donc ni le changement simultané d'authentification ni le déplacement immédiat des photos. Les règles d'autorisation restent à appliquer dans l'API, même lorsque Firebase fournit l'identité.

### Trajectoire de migration

1. **Préparer** : cartographier les collections, propriétaires de données, règles d'accès et contrats utilisés par Next.js ; isoler les règles métier selon l'[ADR-0005](0005-architecture-hexagonale.md).
2. **Prouver** : réaliser un premier module limité, puis mesurer son fonctionnement sous charge et le coût de son exploitation selon l'[ADR-0003](0003-infrastructure-kubernetes.md).
3. **Migrer par périmètre cohérent** : transférer ensemble les données qui partagent des invariants, notamment annonces, réservations et commandes. Exporter, importer puis rapprocher les identifiants, volumes et états métier.
4. **Basculer les écritures** : conserver une seule source faisant autorité par périmètre. Pour la première migration, privilégier une courte fenêtre de gel des écritures, une copie finale et une vérification avant ouverture. Une migration sans interruption demanderait un journal durable et une reprise idempotente explicitement conçus.
5. **Sécuriser le retour arrière** : conserver la source précédente en lecture seule pendant une durée définie. Après de nouvelles écritures dans PostgreSQL, un retour exige leur réconciliation ; un simple changement de configuration ne suffit plus.
6. **Retirer l'ancien accès** : supprimer les écritures directes des clients dans les collections migrées et contrôler les droits, les sauvegardes et les parcours critiques.

À trois ans, extraire d'abord un domaine dont la charge ou la fréquence de déploiement pénalise les autres, par exemple les notifications ou la recherche. Le paiement peut devenir un service d'orchestration interne tout en restant délégué à un prestataire pour les opérations financières. Chaque extraction nécessite un propriétaire, des contrats stables, une supervision et une procédure de reprise.

### Impacts

- **Positifs** : structure commune pour l'équipe ; contraintes métier plus explicites ; tests indépendants des fournisseurs ; possibilité d'extractions ciblées.
- **Négatifs / risques** : deux systèmes à maintenir pendant la transition ; risque de divergence des données ; coût fixe de PostgreSQL ; apprentissage SQL et exploitation de l'API.
- **Équipe / budget** : Julie et Timothé réservent de la capacité à la migration ; Émilie chiffre la base, l'hébergement et l'observabilité avant bascule. Aucun montant ni gain de performance n'est considéré comme acquis.

### Conditions de réexamen

Réexaminer à chaque revue trimestrielle de la trajectoire, ou plus tôt si l'équipe reste à deux développeurs, si les besoins relationnels ne se confirment pas, si le pilote échoue au test ×10 ou si le coût dépasse l'enveloppe validée. Un domaine n'est extrait qu'après comparaison du gain attendu avec son coût d'exploitation autonome. La migration vers Kubernetes relève séparément de l'ADR-0003.

## Liens

- [Note de cadrage](../adr.md)
- [Architecture cible, équipe et budget](../Architecture-cible.md)
- [ADR-0002 — Paiement](0002-service-paiement.md)
- [ADR-0003 — Infrastructure](0003-infrastructure-kubernetes.md)
- [ADR-0004 — Géolocalisation](0004-geolocalisation.md)
- [ADR-0005 — Architecture hexagonale](0005-architecture-hexagonale.md)
- [ADR-0008 — Benchmark comparatif](0008-benchmark-stacks.md)
