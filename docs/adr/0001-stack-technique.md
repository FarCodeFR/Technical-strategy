# ADR-0001 : Choix de la stack technique

- **Produit** : Looply
- **Type** : Applicatif
- **Statut** : Proposée
- **Date du statut** : 2026-11-27
- **Auteurs** : Timothé (Tech Lead), Émilie (Architecte / Infra)

## 1. Contexte

### Situation actuelle (6 mois — déjà réalisé)

- Monolithe Next.js + Firebase, construit au départ par un profil non technique (no-code / low-code)
- Équipe : 2 développeurs, 1 designer

### Contraintes

- Pics de trafic ×10 / Plus de commandes
- Budget et équipe
- Paiement en ligne (PSD2) et géolocalisation
- Évolution de l'équipe : 2 à 6

## 2. Parties prenantes

| Rôle                  | Personne |
| --------------------- | -------- |
| Tech Lead             | Timothé  |
| Architecte / Infra    | Émilie   |
| Sécurité / Conformité | Vic      |
| Produit / Business    | Julie    |

## 3. Énoncé du problème

Faut-il garder, faire évoluer ou remplacer la stack actuelle (Next.js + Firebase) pour tenir les horizons 1 an et 3 ans ?

## 4. Facteurs de décision

- **Scalabilité** (pics ×10) : Avoir une application qui pourra encaisser un important trafic.
- **Fiabilité / disponibilité** : 7J sur 7J 24h sur 24h
- **Sécurité** : Assurance pour les transactions clients et le vendeur, RGPD, Paiement
- **Évolution métier** : Profils TECHs + Lead dev
- **Maintenabilité** : Avoir une architecture maintenable et sécurisé sur le long terme
- **Coût** : 2 000 000€ de budget
- **Compétences de l'équipe** : Architecte/Infra Sécurité/Conformité Tech Lead Produit/Business
- **Support / communauté** : Application PWA accessible à tout le monde

## 5. Options envisagées

### Option 1 — Garder le monolithe Next.js + Firebase

- Description : Garder Next.js pour le SSR, SSG, ISR, l'optimisation, le referencement et la possibilité dans faire une PWA + Firebase pour gérer l'authentification et une architecture monolithe

- ✅ Avantages : Rendu dynamique, adaptabilité et rapidité, une base de données partagée adaptée pour une petit équipe et une complexité faible.

<!-- - ❌ Inconvénients : Code mélangé  -->

### Option 2 — Modulith

- Description : Découper le monolithe en plusieurs modules

- ✅ Avantages : Adaptée pour une équipe, On peut voir tout les points (Axes d'amélioration, voir ou sa il y a un problème ou ça coince, pouvoir améliorer plus facilement)

<!-- - ❌ Inconvénients : Une complexité moyenne -->

### Option 3 — Microservices

- Description : Séparé par service

- ✅ Avantages : Base de données 1 par service, adaptée pour une grande équipe

- ❌ Inconvénients : Complexité élevée

## 6. Décision prise et impacts

### Option retenue

**Option 2**, Pour les 1 an pour avoir une vue plus global des points de frixions et nous permettre d'améliorer nos axes

**Option 3**, Pour les 3 ans nous aurons plus de recul sur le fonctionnement de l'application et de connaissance métier et technique afin de pouvoir anticiper les évolutions de Looply

### Impacts

- ✅ Positifs : Une amélioration constente de l'application que ce soit pour l'architecture la maintenabilité, la sécurité en fonction de la popularité de Looply

- ❌ Négatifs / risques : Risque d'une évolution rapide, de forte afluences, base de données insufisante donc évolution de l'offre à anticiper.

- Impact équipe / budget : Plus d'équipe(personnels) donc augmentation du budget, des outils(licences), organisationel
