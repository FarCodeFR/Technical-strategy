# Looply — Synthèse des décisions d'architecture

## 1. Informations générales

- **Produit** : Looply, marketplace de vêtements et d'objets déco de seconde main entre particuliers.
- **Auteurs du dossier** : Julie, Émilie, Timothé, Vic.
- **Date de création** : 2026-10-23.
- **Dernière mise à jour** : 2026-12-18.
- **Statut** : À valider — propositions rédigées, adoption collective encore nécessaire.

Cette note relie les décisions détaillées dans les ADR 0001 à 0008. Le dépôt contient un dossier d'architecture, sans code applicatif ni mesures de production : l'existant est celui décrit par le groupe, et les cibles restent des recommandations.

## 2. Contexte et objectifs

### Besoins fonctionnels

- Publier et modifier des annonces avec photos, catégorie, prix et disponibilité.
- Gérer les profils et les échanges entre acheteurs et vendeurs.
- Rechercher des annonces proches sans publier l'adresse exacte d'un particulier.
- Réserver un article, payer en ligne et organiser le reversement au vendeur avec une commission éventuelle.
- Suivre les commandes, les remboursements et les incidents de paiement.

### Contraintes

- Le produit a démarré en no-code / low-code, avec une stack Next.js et Firebase.
- Les pics peuvent atteindre **10 fois le trafic habituel** ; le trafic absolu et la durée d'un pic restent à mesurer avant dimensionnement.
- L'équipe passe de **2 développeurs à 5 développeurs et 1 Lead Developer** à un an. Aucune capacité d'exploitation Kubernetes n'est documentée.
- Les moyens sont limités : la migration doit laisser du temps pour les fonctionnalités et le support.
- Le paiement et les données personnelles imposent des contrôles dédiés ; utiliser un prestataire ne dispense pas Looply de ses propres responsabilités, détaillées dans les [ADR paiement](adr/0002-service-paiement.md) et [sécurité](adr/0006-donnees-personnelles-securite.md).

### Horizons

- **6 mois — existant déclaré** : monolithe Next.js + Firebase, 2 développeurs et 1 designer.
- **1 an — cible recommandée** : Next.js + API NestJS organisée en modules, PostgreSQL avec PostGIS, conteneurs managés ; 5 développeurs, 1 Lead Developer et 1 designer.
- **3 ans — cible d'évolution** : extraire certains modules en services autonomes si leurs besoins et l'organisation le justifient. L'équipe envisagée comprend 14 profils de développement et de direction technique, ainsi que 5 autres rôles.

Les effectifs détaillés, les hypothèses salariales et la méthode de calcul des coûts figurent dans [l'architecture cible](Architecture-cible.md). Les montants des notes initiales ne constituent pas un budget employeur complet.

## 3. Facteurs de décision

- **Scalabilité** : servir les pages publiques depuis le cache et dimensionner conjointement API, base et traitements différés pour les pics ×10.
- **Fiabilité et disponibilité** : empêcher la double vente, traiter les événements de paiement sans doublon et pouvoir restaurer les données.
- **Sécurité** : vérifier les droits sur chaque ressource, minimiser les données personnelles et isoler les secrets.
- **Évolution métier** : ajouter des règles de commission, de réservation ou de remboursement sans réécrire tous les parcours.
- **Maintenabilité et compétences** : permettre à six développeurs de travailler par domaine avec des interfaces et des tests compréhensibles.
- **Coût global et support** : inclure hébergement, migration, formation, maintenance et incidents ; privilégier des composants documentés et maintenus.

## 4. Options considérées

Les choix de stack, d'hébergement et de paiement répondent à des questions différentes. Kubernetes et Stripe ne sont donc pas des alternatives à Next.js : ils sont évalués dans leurs ADR respectifs.

### Option A — Conserver Next.js + Firebase

- **Atouts** : continuité avec l'existant, peu de migration, exploitation largement déléguée.
- **Limites** : modélisation et requêtes plus délicates quand les relations entre annonces, réservations, commandes et paiements se multiplient ; dépendance aux services Firebase.
- **Usage retenu** : conserver l'existant pendant la transition, et plus longtemps si la migration n'apporte pas de bénéfice mesurable.

### Option B — Next.js + API modulaire + PostgreSQL sur hébergement managé

- **Atouts** : modules métier explicites, relations et contraintes SQL, recherche de proximité dans la même base, exploitation sans cluster à gérer.
- **Limites** : migration des données, coût permanent de la base, apprentissage SQL et exploitation des conteneurs.
- **Usage retenu** : cible à un an, avec une migration par domaine et des critères de passage documentés.

### Option C — Microservices sur Kubernetes

- **Atouts** : déploiement et dimensionnement indépendants des services ; séparation des responsabilités entre équipes.
- **Limites** : réseau, cohérence distribuée, supervision et exploitation plus complexes ; coût humain élevé pour l'équipe prévue à un an.
- **Usage retenu** : possibilité à trois ans, à réexaminer sur des preuves de besoin et une capacité d'exploitation effective.

Le [benchmark pondéré](adr/0008-benchmark-stacks.md) recommande B avec **3,80 / 5**, devant A (**3,55**) et C (**3,10**). Ces notes expriment une appréciation d'architecture, pas des performances mesurées.

## 5. Décision proposée et déclinaison

1. **Stack** : conserver Next.js et évoluer vers un backend NestJS modulaire en TypeScript avec PostgreSQL. Firebase Auth et Storage peuvent être conservés pour limiter le périmètre de migration. Voir [ADR-0001](adr/0001-stack-technique.md).
2. **Paiement** : déléguer les flux financiers à un prestataire pour marketplaces, avec Stripe Connect comme choix proposé. L'orchestration métier reste dans un module Looply. Voir [ADR-0002](adr/0002-service-paiement.md).
3. **Infrastructure** : utiliser Cloud Run pour l'API et PostgreSQL managé, avec observabilité, sauvegardes et limites de capacité explicites. Kubernetes reste conditionnel. Voir [ADR-0003](adr/0003-infrastructure-kubernetes.md).
4. **Géolocalisation** : utiliser PostGIS dans le PostgreSQL commun et exposer une position approximative. Voir [ADR-0004](adr/0004-geolocalisation.md).
5. **Organisation du code** : isoler le métier dans chaque module grâce aux ports et adaptateurs ; l'architecture hexagonale ne signifie pas multiplier les services. Voir [ADR-0005](adr/0005-architecture-hexagonale.md).
6. **Sécurité et données personnelles** : compléter les protections des fournisseurs par des contrôles applicatifs, un registre des traitements et une politique de conservation. Voir [ADR-0006](adr/0006-donnees-personnelles-securite.md).
7. **Rendu** : combiner pages publiques statiques ou revalidées et pages privées dynamiques, avec une politique de cache explicite. Voir [ADR-0007](adr/0007-strategie-de-rendu.md).
8. **Évaluation** : conserver les critères pondérés du benchmark et réexaminer la recommandation si l'équipe, les besoins ou le coût réel diffèrent des hypothèses. Voir [ADR-0008](adr/0008-benchmark-stacks.md).

## 6. Mise en œuvre, impacts et réexamen

### Ordre de mise en œuvre proposé

1. Mesurer le trafic courant, les erreurs, les latences et le coût ; sécuriser les accès et les parcours de paiement existants.
2. Introduire les frontières métier et les interfaces dans le code actuel avant de déplacer les données.
3. Installer l'API et PostgreSQL managé ; migrer un domaine à la fois avec rapprochement des données, un seul système autorisé à écrire pour ce domaine et un plan de retour arrière.
4. Activer PostGIS, les politiques de cache et les traitements différés selon les ADR ; conserver Auth et Storage tant que leur remplacement n'est pas justifié.
5. Vérifier les parcours critiques sous un trafic représentatif ×10, la restauration et le traitement des événements de paiement rejoués avant généralisation.

### Conséquences

- **Bénéfices attendus** : règles métier plus lisibles, intégrité des commandes, recherche locale intégrée et capacité à répartir le travail entre développeurs.
- **Coûts et risques** : coexistence temporaire de deux systèmes, migration susceptible d'introduire des écarts, formation et surveillance des connexions SQL.
- **Organisation** : Timothé coordonne la cohérence technique ; Émilie suit capacité et exploitation ; Vic suit sécurité et données ; Julie arbitre périmètre, coût et parcours.

### Conditions de réexamen

- L'équipe reste à deux développeurs ou le budget ne permet pas de maintenir la cible : différer la migration et renforcer Firebase.
- Les tests de charge échouent ou les coûts dépassent l'enveloppe validée : identifier le goulot d'étranglement avant de changer de plateforme.
- Un module a besoin d'un cycle de livraison, d'une isolation ou d'une capacité indépendante : évaluer son extraction avec un responsable d'exploitation et un budget.
- Les parcours de paiement, les pays couverts ou les traitements de données changent : réexaminer les ADR concernés.

La relecture collective porte sur ces propositions et leurs hypothèses. Elle seule permettra de passer les ADR au statut **Validée**.
