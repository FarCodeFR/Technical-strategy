# ADR-0008 : Benchmark comparatif de stacks

- **Produit** : Looply
- **Type** : Applicatif
- **Statut** : Proposée / à validé / validé
- **Date du statut** : 2026-11-27
- **Auteurs** : Timothé (Tech Lead), Émilie (Architecte / Infra)

## 1. Contexte

### Situation actuelle

- Monolithe **Next.js + Firebase** (Auth, Firestore, Storage, Cloud Functions), lancé par un profil non technique en no-code / low-code
- Équipe : 2 développeurs, 1 designer, sans profil DevOps

### Contraintes

- **Pics de trafic ×10** (opérations commerciales, saisonnalité de la mode)
- **Budget limité** : chaque euro d'infra ou d'ops est un euro de moins pour le produit
- **Paiement en ligne** (PSD2) et **géolocalisation** : besoin de données fiables et de requêtes par distance
- **Équipe en croissance** : 2 devs → 6 devs à 1 an → équipe étendue à 3 ans (voir `../Architecture-cible.md`)

### Horizons

- **6 mois** : déjà réalisé (Next.js + Firebase), hors benchmark
- **1 an** : stack à retenir pour la montée en charge et l'arrivée des nouveaux devs
- **3 ans** : la stack choisie doit laisser ouverte la cible microservices

## 2. Parties prenantes

| Rôle                  | Personne |
| --------------------- | -------- |
| Tech Lead             | Timothé  |
| Architecte / Infra    | Émilie   |
| Sécurité / Conformité | Vic      |
| Produit / Business    | Julie    |

## 3. Énoncé du problème

Parmi trois stacks, laquelle répond le mieux aux contraintes de Looply (pics ×10, petite équipe en croissance, budget limité, sécurité) à l'horizon 1 an, tout en préparant la cible à 3 ans ?

## 4. Facteurs de décision

- **Scalabilité (pics ×10)** : contrainte n°1 ; une panne pendant un pic fait perdre des ventes et la confiance des utilisateurs
- **Coût (infra + équipe)** : budget de jeune entreprise, le coût d'exploitation pèse directement sur la survie du projet
- **Compétences de l'équipe (2 → 6 devs)** : une stack que l'équipe ne sait pas opérer devient un risque
- **Sécurité / conformité** : données personnelles, localisation et paiement (RGPD, PSD2), en partie déléguées au prestataire de paiement (ADR-0002)
- **Évolutivité vers la cible 3 ans** : la stack doit laisser ouverte la cible microservices
- **Dépendance fournisseur (lock-in)** : risque sur les prix et les limites techniques

## 5. Options envisagées

### Option A — Next.js + Firebase (managé, stack actuelle)

- **Description** : on garde la stack actuelle. Firebase fournit l'authentification, la base NoSQL (Firestore), le stockage des photos et les fonctions serverless ; le front est hébergé en managé.
- ✅ **Avantages** : déjà en place, aucune migration ; montée en charge automatique sans configuration ; aucun serveur à gérer, idéal pour 2 devs ; coût à l'usage, faible au départ ; authentification solide fournie.
- ❌ **Inconvénients** : Firestore (NoSQL) est mal adapté aux données relationnelles et transactionnelles d'une marketplace (commandes, paiements, avis) et limité pour les requêtes complexes ; sécurité reposant sur les règles Firestore, faciles à mal écrire ; coût à la lecture qui grimpe fortement avec le trafic ; forte dépendance à Google, migration coûteuse plus tard.

### Option B — Next.js + API Node (NestJS) + PostgreSQL sur conteneurs managés (Docker / Cloud Run)

- **Description** : le backend devient une API Node.js en TypeScript (NestJS), organisée en modules (modulith, architecture hexagonale — ADR-0005), packagée avec Docker et déployée sur des conteneurs managés (Cloud Run ou équivalent). Données dans PostgreSQL managé (avec PostGIS pour la géolocalisation — ADR-0004).
- ✅ **Avantages** : autoscaling automatique sans cluster à gérer ; PostgreSQL adapté aux données relationnelles et aux transactions (commandes, paiements) ; même langage (TypeScript) que le front, donc montée en compétence raisonnable ; conteneurs Docker portables (vers Kubernetes à 3 ans, ou un autre cloud) ; NestJS impose une structure en modules qui prépare l'extraction de microservices.
- ❌ **Inconvénients** : migration depuis Firebase à planifier (données, authentification) ; base PostgreSQL facturée en continu, même sans trafic ; il faut gérer les connexions à la base pendant les pics (pool de connexions) ; plus de code à écrire et à maintenir qu'avec Firebase.

### Option C — Next.js + microservices sur Docker + Kubernetes

- **Description** : chaque domaine (annonces, utilisateurs, paiement, messagerie) devient un microservice conteneurisé, orchestré par Kubernetes, derrière une API gateway.
- ✅ **Avantages** : scalabilité maximale et fine (chaque service monte en charge seul) ; contrôle total de l'infrastructure ; portabilité maximale (Kubernetes standard, tous clouds) ; correspond directement à la cible 3 ans.
- ❌ **Inconvénients** : complexité très élevée (réseau, observabilité, cohérence des données entre services) ; exige des compétences DevOps / Kubernetes absentes de l'équipe ; coût fixe du cluster et du temps d'exploitation, disproportionné pour 2 à 6 devs ; ralentit fortement la livraison de fonctionnalités ; architecture prématurée pour une jeune application.

## 6. Décision prise et impacts
