# ADR-0008 : Benchmark comparatif de stacks

- **Produit** : Looply
- **Type** : Applicatif
- **Statut** : À valider
- **Date du statut** : 2026-12-18
- **Auteurs** : Timothé (Tech Lead), Émilie (Architecte / Infra)

> Atelier 3 — trois candidats maximum. Les poids consignés dans le dossier du 27/11/2026 sont conservés. Les notes sont une appréciation comparative à relire en groupe, sans test de performance réalisé dans ce dépôt.

## 1. Contexte

### Périmètre comparé

Le benchmark compare la **stack backend et son hébergement** à un an. Le front reste en **Next.js** dans les trois cas. Les choix sont évalués comme des ensembles cohérents ; microservices et Kubernetes restent deux décisions distinctes, même s'ils sont réunis dans le candidat C.

- **Existant déclaré à six mois** : Next.js + Firebase Auth, Firestore, Storage et Cloud Functions ; 2 développeurs et 1 designer, après un démarrage no-code / low-code.
- **Contraintes** : pics de trafic ×10, budget limité, paiement entre particuliers, recherche de proximité et protection des données.
- **À un an** : 5 développeurs et 1 Lead Developer, avec un designer. Aucune expertise d'exploitation Kubernetes n'est documentée.
- **À trois ans** : équipe étendue et possibilité d'extraire des services métier. Cette perspective ne suffit pas à justifier une architecture distribuée dès maintenant.

Les volumes, temps de réponse et factures ne sont pas fournis. Le benchmark doit donc être confronté à un prototype et à un chiffrage avant engagement. Les versions et éditions des services devront aussi être fixées ; le candidat A désigne la configuration décrite dans le dépôt, pas toutes les offres possibles de Firebase.

## 2. Parties prenantes

- **Timothé — Tech Lead** : comparer la facilité de développement, de test et d'évolution des modules.
- **Émilie — Architecte / Infra** : évaluer montée en charge, exploitation, restauration et dépendances cloud.
- **Vic — Sécurité / Conformité** : vérifier les contrôles d'accès, la protection des données et la responsabilité de Looply.
- **Julie — Produit / Business** : arbitrer coût global, risque de migration et délai de livraison.
- **Équipe de développement** : confirmer les compétences réelles et le temps de formation nécessaire.

## 3. Énoncé du problème

Quelle stack backend répond le mieux aux contraintes de Looply à un an, sans fermer la possibilité de services autonomes à trois ans ni imposer une exploitation hors de portée de l'équipe ?

## 4. Facteurs de décision — pondération

La pondération préexistante est conservée pour éviter de modifier les poids en fonction du résultat :

- **Scalabilité — 25 %** : les pics ×10 affectent directement l'accès aux annonces et aux ventes.
- **Coût global — 20 %** : inclure infrastructure, migration, exploitation et formation.
- **Compétences / équipe — 20 %** : privilégier une solution que six développeurs peuvent maintenir et opérer.
- **Sécurité / conformité — 15 %** : comparer la facilité de mise en place des contrôles, sans assimiler un fournisseur à une conformité acquise.
- **Évolutivité à trois ans — 10 %** : conserver des frontières métier et des options d'extraction.
- **Indépendance fournisseur — 10 %** : limiter le coût d'un changement d'hébergeur ou de service.
- **Total — 100 %**.

La fiabilité est évaluée dans la tenue en charge et les contrôles de sécurité ; la maintenabilité dans les compétences et l'évolutivité ; l'évolution métier dans la modélisation des données et des modules. Les contrôles d'accès, la cohérence des commandes et une restauration vérifiée sont des **prérequis** : un bon score global ne compense pas leur absence.

## 5. Options envisagées

### Candidat A — Next.js + Firebase, configuration actuelle

- **Description** : conserver Firestore, Auth, Storage et les fonctions managées ; garder le front Next.js sur un hébergement managé.
- **Avantages** : migration réduite, continuité pour l'équipe et peu de serveurs à administrer.
- **Limites** : relations et contraintes entre commandes, réservations et annonces à gérer dans le modèle documentaire ; coût sensible aux opérations effectuées ; dépendance aux API Firebase.
- **Précision** : Firestore possède des transactions atomiques. Le choix de PostgreSQL porte sur la modélisation relationnelle, les contraintes et les requêtes géographiques, pas sur une prétendue absence de transactions. Voir la [documentation des transactions Firestore](https://firebase.google.com/docs/firestore/manage-data/transactions).

### Candidat B — Next.js + API NestJS + PostgreSQL sur conteneurs managés

- **Description** : API TypeScript organisée en modules métier, déployée sur Cloud Run ; PostgreSQL managé avec PostGIS. Firebase Auth et Storage peuvent rester en place.
- **Avantages** : relations et contraintes SQL, recherche géographique dans la même base, déploiement de conteneurs sans administrer un cluster.
- **Limites** : migration des données, coût permanent de la base, formation SQL et pilotage des connexions lors des pics.
- **Précision** : les [modules NestJS](https://docs.nestjs.com/modules) structurent le code mais n'imposent pas l'isolation du métier. Les règles de dépendance de l'ADR-0005 restent nécessaires. Cloud SQL permet l'utilisation de [PostGIS](https://docs.cloud.google.com/sql/docs/postgres/extensions).

### Candidat C — Next.js + microservices sur Kubernetes

- **Description** : services par domaine avec déploiements indépendants, orchestrés par Kubernetes et exposés derrière un point d'entrée commun.
- **Avantages** : dimensionnement et déploiement par service, contrôle fin des ressources et possibilité d'équipes autonomes.
- **Limites** : exploitation du cluster, échanges réseau, cohérence distribuée et observabilité plus complexes ; besoin de compétences dédiées.
- **Précision** : Kubernetes fournit une plateforme d'orchestration ; il ne rend pas automatiquement l'application fiable ni portable sans adaptation des services cloud. Voir la [présentation officielle de Kubernetes](https://kubernetes.io/docs/concepts/overview/).

### Notation

Échelle : **1 = peu adapté au contexte, 5 = très adapté**. Les notes déjà présentes dans le dossier sont conservées comme hypothèses ; il ne s'agit pas de mesures ni de garanties fournisseurs. Le tableau reste compact, avec les explications en dehors des cellules.

| Critère | Poids | A | B | C |
| --- | ---: | ---: | ---: | ---: |
| Scalabilité | 25 % | 4 | 4 | 5 |
| Coût global | 20 % | 4 | 3 | 1 |
| Compétences | 20 % | 5 | 4 | 1 |
| Sécurité | 15 % | 3 | 4 | 3 |
| Évolutivité | 10 % | 2 | 4 | 5 |
| Indépendance | 10 % | 1 | 4 | 5 |
| **Score / 5** | **100 %** | **3,55** | **3,80** | **3,10** |

Score pondéré = somme de chaque note multipliée par son poids.

- **A** : 4 × 0,25 + 4 × 0,20 + 5 × 0,20 + 3 × 0,15 + 2 × 0,10 + 1 × 0,10 = **3,55**.
- **B** : 4 × 0,25 + 3 × 0,20 + 4 × 0,20 + 4 × 0,15 + 4 × 0,10 + 4 × 0,10 = **3,80**.
- **C** : 5 × 0,25 + 1 × 0,20 + 1 × 0,20 + 3 × 0,15 + 5 × 0,10 + 5 × 0,10 = **3,10**.

### Justification des notes de A

- **Scalabilité 4** : capacité managée favorable, mais accès concurrents, index et points de contention à tester.
- **Coût 4** : pas de migration immédiate ; avantage supposé au trafic actuel, à confirmer sur facture.
- **Compétences 5** : continuité maximale avec l'existant ; cette note ne prouve pas une maîtrise complète de Firebase.
- **Sécurité 3** : règles d'accès côté client et droits serveur à configurer et tester. Les bibliothèques serveur contournent les règles Firestore et nécessitent IAM ainsi que les contrôles métier. Voir les [bibliothèques Firestore](https://firebase.google.com/docs/firestore/client/libraries).
- **Évolutivité 2** : le couplage actuel aux services Firebase peut rendre l'extraction coûteuse ; NoSQL n'interdit pas les microservices.
- **Indépendance 1** : modèle et intégrations propriétaires ; migration possible, mais plusieurs composants seraient concernés.

### Justification des notes de B

- **Scalabilité 4** : Cloud Run ajuste les instances, mais quotas, démarrage et connexions SQL restent à dimensionner. Voir les [conditions d'autoscaling](https://docs.cloud.google.com/run/docs/about-instance-autoscaling).
- **Coût 3** : migration et coût fixe de PostgreSQL, compensés en partie par l'exploitation managée.
- **Compétences 4** : continuité JavaScript / TypeScript supposée, avec SQL, NestJS et conteneurs à consolider.
- **Sécurité 4** : centralisation des autorisations dans l'API et contraintes SQL ; ces contrôles doivent être implémentés, la stack ne les fournit pas tous.
- **Évolutivité 4** : modules et contrats explicites permettent une extraction progressive, avec adaptation des transactions et des communications.
- **Indépendance 4** : conteneurs et PostgreSQL facilitent le déplacement ; IAM, réseau, stockage et Auth restent dépendants des services choisis.

### Justification des notes de C

- **Scalabilité 5** : potentiel de dimensionnement indépendant ; la base, les échanges et le modèle métier peuvent toujours limiter le débit.
- **Coût 1** : exploitation, observabilité et coordination coûteuses pour l'équipe prévue.
- **Compétences 1** : aucune expertise Kubernetes documentée ; note à réviser si cette capacité est démontrée.
- **Sécurité 3** : contrôles fins possibles, mais davantage de services et de configurations à protéger.
- **Évolutivité 5** : autonomie de livraison alignée sur la cible distribuée, si les frontières métier sont correctement choisies.
- **Indépendance 5** : meilleure portabilité relative des déploiements parmi ces candidats ; ne couvre pas automatiquement les données ni les services cloud annexes.

## 6. Décision prise et impacts

### Recommandation

Retenir **B à un an**, sous réserve de confirmer le budget et les compétences. Son score de **3,80 / 5** reflète le compromis attendu entre modèle de données, organisation de l'équipe et exploitation. La capacité à tenir ×10 reste à démontrer par des tests représentatifs.

L'avance sur A est de **0,25 point**. À poids constants, si les compétences de B sont notées 3 au lieu de 4 et son coût 2 au lieu de 3, son score tombe à **3,40** : A devient préférable. La recommandation dépend donc réellement des moyens disponibles.

### Trajectoire

- **6 mois** : conserver Next.js + Firebase, existant déclaré.
- **1 an** : découper le métier puis migrer les données par domaine vers B, en conservant si utile Firebase Auth et Storage. La migration doit définir une source d'écriture unique par domaine et un retour arrière.
- **3 ans** : extraire seulement les domaines ayant des besoins autonomes démontrés. Ils peuvent rester sur des conteneurs managés ; l'adoption de Kubernetes exige un examen distinct selon l'ADR-0003.

### Impacts

- **Positifs** : relations métier plus explicites, recherche PostGIS intégrée, organisation adaptée à six développeurs et possibilité d'extraire des services.
- **Négatifs / risques** : migration, coexistence temporaire des bases, besoin de formation et coût fixe de PostgreSQL.
- **Équipe / budget** : réserver de la capacité pour l'exploitation et la migration, même sans cluster. Désigner un responsable et un relais ; l'absence de poste DevOps dédié ne signifie pas l'absence de travail d'exploitation.

### Conditions de réexamen

- **Équipe maintenue à deux développeurs** : reconsidérer A si la migration compromet la livraison et le support.
- **Firestore répond aux besoins et reste économique** : conserver A tant que les bénéfices de B ne compensent pas le coût de migration.
- **Budget ou compétences SQL insuffisants** : différer B et renforcer l'existant.
- **Domaines réellement autonomes et limites démontrées du managé** : réévaluer C avec un prototype, un coût complet et une équipe capable de l'exploiter. Un recrutement ou un pic de trafic ne suffit pas seul à le sélectionner.
- **Résultats de charge, incidents ou factures contraires aux hypothèses** : réviser l'évaluation avant adoption ; après validation de cet ADR, consigner le changement dans un nouvel ADR.

## Liens

- [ADR-0001 — Stack technique](0001-stack-technique.md).
- [ADR-0002 — Paiement](0002-service-paiement.md).
- [ADR-0003 — Infrastructure](0003-infrastructure-kubernetes.md).
- [ADR-0004 — Géolocalisation](0004-geolocalisation.md).
- [ADR-0005 — Organisation du code](0005-architecture-hexagonale.md).
- [Architecture cible — équipe et budget](../Architecture-cible.md).
