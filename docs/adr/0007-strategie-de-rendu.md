# ADR-0007 : Stratégie de rendu des pages

- **Produit** : Looply
- **Type** : Applicatif
- **Statut** : À valider
- **Date du statut** : 2026-12-08
- **Auteurs** : Timothé (Tech Lead), Julie (Produit / Business)

## 1. Contexte

Looply utilise Next.js et doit afficher des annonces publiques indexables, une recherche géographique et des espaces privés comme le compte, la messagerie et le paiement. Ces pages n'ont pas les mêmes exigences de fraîcheur et de confidentialité. Générer chaque page à chaque visite augmenterait le travail serveur pendant les pics ×10 ; figer toutes les pages ne conviendrait pas aux disponibilités et aux données personnelles.

- **À 6 mois** : le dossier décrit Next.js + Firebase ; aucune version de Next.js ni configuration de cache n'est fournie dans ce dépôt documentaire.
- **À 1 an** : conserver Next.js devant l'API NestJS modulaire et PostgreSQL managé, avec une politique de rendu explicite pour chaque famille de pages.
- **À 3 ans** : conserver cette politique si des modules métier deviennent des services. Le navigateur ne doit pas connaître leur découpage interne.

Les choix ci-dessous décrivent des exigences. Les options de configuration seront adaptées à la version et au routeur réellement utilisés, puis vérifiées en mode production ; aucun comportement de cache par défaut n'est supposé.

## 2. Parties prenantes

- **Julie — Produit / Business** : fixe les besoins de référencement, de rapidité et de fraîcheur perçue des annonces.
- **Timothé — Tech Lead** : définit les conventions Next.js, le chargement des données et la mise à jour des pages après une mutation.
- **Émilie — Architecte / Infra** : contrôle le CDN, les caches, la capacité serveur et la propagation des invalidations.
- **Vic — Sécurité / Conformité** : vérifie que les réponses et caches partagés ne contiennent aucune donnée privée.
- **Équipe de développement** : applique les mêmes règles aux nouvelles pages et vérifie leur comportement en production.

## 3. Énoncé du problème

Quel rendu choisir par type de page pour réduire la charge pendant les pics ×10, préserver le référencement des annonces et garantir l'isolation des données privées ainsi que la fiabilité des achats ?

## 4. Facteurs de décision

- **Scalabilité** : servir les contenus publics réutilisables depuis un cache et réserver les appels métier aux données qui doivent être fraîches.
- **Fiabilité** : distinguer une page éventuellement périmée de l'état transactionnel utilisé pour réserver et payer une annonce.
- **Sécurité** : vérifier les droits côté serveur et exclure les données personnelles des caches partagés, y compris les réponses de l'API.
- **Évolution métier** : permettre la modification d'une annonce, sa réservation et sa modération sans reconstruction complète du site.
- **Maintenabilité** : définir quelques règles par famille de pages, documentées et applicables par 6 développeurs.
- **Coût** : réduire les rendus et lectures répétées sans multiplier les mécanismes de cache difficiles à exploiter.

## 5. Options envisagées

### Option 1 — Tout rendre côté serveur à chaque requête (SSR)

- **Principe** : produire chaque réponse à la demande à partir de l'API.
- **Avantages** : contenu présent dans le HTML ; accès aux données récentes ; modèle simple pour les pages personnalisées.
- **Limites** : travail serveur et dépendance à l'API à chaque visite ; coût plus élevé sur les contenus publics répétés ; le SSR n'empêche ni une mauvaise configuration du cache ni une erreur d'autorisation.

### Option 2 — Tout générer en statique (SSG), puis charger les données dans le navigateur

- **Principe** : servir un socle statique et charger les annonces, recherches et données personnelles avec des appels client.
- **Avantages** : diffusion efficace du socle par CDN ; faible charge de rendu ; convient aux pages éditoriales stables.
- **Limites** : le navigateur attend les données pour afficher le contenu utile ; davantage d'états de chargement ; fiches publiques moins directement disponibles dans le HTML si elles sont entièrement chargées côté client ; les appels API et leur protection restent nécessaires.

### Option 3 — Combiner rendu statique, régénération et rendu dynamique

- **Principe** : utiliser SSG pour les pages stables, ISR pour les annonces publiques et SSR ou appels client authentifiés pour les espaces dynamiques. L'ISR permet de régénérer un contenu public sans reconstruire tout le site. [Source : guide ISR de Next.js](https://nextjs.org/docs/app/guides/incremental-static-regeneration).
- **Avantages** : réduit la charge des consultations publiques ; fournit un HTML utile au référencement ; réserve la fraîcheur immédiate aux parcours qui l'exigent.
- **Limites** : impose un inventaire des pages, des règles d'invalidation et des vérifications des caches ; un changement de statut peut rester brièvement absent d'une page déjà consultée.

### Synthèse du comparatif

- **Charge et coût** : SSG et ISR réutilisent les contenus publics ; tout SSR multiplie les rendus ; le rendu client reporte les lectures vers l'API sans les supprimer.
- **Référencement** : SSR et fiches pré-rendues fournissent directement le contenu public ; un socle vide dépend davantage du chargement JavaScript.
- **Fraîcheur** : le rendu dynamique convient aux espaces privés ; l'ISR demande une invalidation ; aucun rendu ne remplace la vérification transactionnelle au paiement.
- **Maintenance et sécurité** : le rendu mixte ajoute des règles, mais elles suivent les besoins des pages ; les trois options exigent des autorisations serveur et des caches correctement isolés.

## 6. Décision prise et impacts

**Option retenue pour validation : option 3, une stratégie par famille de pages.** Elle associe diffusion efficace du catalogue public et fraîcheur des actions métier, tout en conservant Next.js.

### Règles par type de page

- **Accueil, aide et pages légales** : SSG avec publication d'une nouvelle version lors d'une modification. Un contenu éditorial régulièrement mis à jour peut utiliser l'ISR avec une invalidation explicite.
- **Catégories et sélections publiques** : ISR et CDN pour les pages éditoriales identifiées ; éviter de pré-générer toutes les combinaisons de filtres.
- **Fiches d'annonces publiques** : ISR et CDN uniquement pour les champs publics. Invalider les fiches et listes concernées après modification, vente, retrait ou modération. Prévoir une durée de cache de secours documentée et des reprises d'invalidation ; cette durée sera fixée avec le produit.
- **Recherche et filtres de proximité** : rendu dynamique pour la recherche initiale, puis mises à jour client possibles. Exclure les réponses personnalisées ou contenant la position de recherche de l'acheteur de tout cache partagé. Une page publique de catégorie reste un parcours distinct d'une recherche personnelle.
- **Compte, favoris, commandes et messagerie** : rendu dynamique authentifié et appels API autorisés ; réponses privées avec une politique `private, no-store` et absence de données personnelles dans les caches partagés. Vider les données client liées à la session lors d'une déconnexion ou d'un changement de compte.
- **Réservation et paiement** : parcours dynamique sans cache partagé. Le serveur relit le prix, le vendeur, la disponibilité et les droits avant de créer une réservation ou un paiement. Un contrôle atomique de disponibilité et des opérations idempotentes empêchent qu'une ancienne fiche permette une double vente.

### Gestion des caches et de la fraîcheur

1. Répertorier pour chaque route les données publiques, les données privées et les caches utilisés. La configuration doit être explicite selon la version Next.js retenue ; les mécanismes de cache et de revalidation dépendent notamment de l'utilisation ou non de Cache Components. [Source : documentation du cache Next.js](https://nextjs.org/docs/app/guides/caching).
2. Déclencher l'invalidation après validation de la transaction métier. Conserver une tâche durable à retenter si la propagation échoue, sans annuler une vente déjà confirmée.
3. Coordonner le cache Next.js entre instances et le CDN. Une invalidation du cache serveur ne purge pas nécessairement une copie conservée par un CDN externe ; prévoir une purge adaptée ou une durée de cache compatible avec le besoin de fraîcheur. [Sources : CDN et Next.js](https://nextjs.org/docs/app/guides/cdn-caching), [hébergement de Next.js](https://nextjs.org/docs/app/guides/self-hosting).
4. Pour une annonce retirée pour confidentialité ou modération, purger les variantes publiques et les médias concernés ; empêcher toute nouvelle exposition depuis l'origine. Une revalidation différée seule ne suffit pas à ce parcours.
5. Afficher un état de chargement, d'indisponibilité ou de vente terminée lorsque les données fraîches ne permettent plus l'action proposée par une fiche. La page publique reste informative ; l'API fait autorité sur la transaction.

### Mise en œuvre et vérifications prévues

- Vérifier en mode production les réponses HTML, les réponses de navigation et les en-têtes de cache avec deux comptes distincts. Aucune donnée du premier ne doit apparaître dans la session du second.
- Simuler un pic ×10 de consultation, de recherche et de paiement ; suivre latence, erreurs, coût, taux de réponses servies depuis le cache et délai d'invalidation. Ces essais sont à réaliser, aucun résultat n'est disponible dans le dépôt.
- Vérifier la propagation d'une modification, d'une vente et d'un retrait jusqu'au CDN ; simuler un échec d'invalidation et sa reprise.
- Tester deux tentatives simultanées d'achat de la même annonce ainsi qu'un retour sur une ancienne fiche : seule la réservation autorisée doit permettre la suite du paiement.

### Impacts et réexamen

- **Impacts positifs** : moins de rendus répétitifs, annonces publiques indexables, règles de confidentialité explicites et indépendance entre affichage et validation d'une vente.
- **Risques et coûts** : politique de cache plus exigeante, purge à coordonner, fraîcheur parfois différée et suivi nécessaire des changements de version Next.js.
- **Impact équipe** : Timothé maintient les conventions ; Émilie vérifie leur fonctionnement avec l'hébergement ; Julie fixe la fraîcheur acceptable ; Vic contrôle l'isolation des sessions.
- **Condition de réexamen** : revoir une famille de pages si les essais ×10 échouent aux objectifs convenus, si le délai d'invalidation dépasse la tolérance produit ou si un changement de Next.js ou d'hébergement modifie les garanties du cache. Toute fuite entre sessions impose une correction immédiate et la suspension du cache concerné.

### Impacts

- [ADR-0001 — Stack technique](0001-stack-technique.md)
- [ADR-0002 — Service de paiement](0002-service-paiement.md)
- [ADR-0003 — Infrastructure et scalabilité](0003-infrastructure-kubernetes.md)
- [ADR-0004 — Géolocalisation](0004-geolocalisation.md)
- [ADR-0006 — Données personnelles et sécurité](0006-donnees-personnelles-securite.md)
- [Architecture cible](../Architecture-cible.md)
