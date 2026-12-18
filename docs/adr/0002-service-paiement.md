# ADR-0002 : Service de paiement

- **Produit** : Looply
- **Type** : Applicatif
- **Statut** : À valider
- **Date du statut** : 2026-11-27
- **Auteurs** : Vic (Sécurité / Conformité), Timothé (Tech Lead)

## 1. Contexte

Looply met en relation des particuliers qui vendent des vêtements et des objets de décoration. L'acheteur paie en ligne ; le vendeur reçoit le produit de la vente, diminué de la commission éventuelle de Looply. Le dossier ne décrit pas d'intégration de paiement déjà déployée.

La plateforme organise le parcours commercial, mais les fonds destinés aux vendeurs doivent être traités par un prestataire de services de paiement (PSP), sans transiter par le compte bancaire d'exploitation de Looply. L'encaissement pour compte de tiers peut relever de services réglementés : la qualification dépend du circuit des fonds et des responsabilités contractuelles. [Source : ACPR, encaissement pour compte de tiers](https://acpr.banque-france.fr/en/node/26817).

- **Charge** : supporter un trafic ×10, sans double débit ni perte d'un événement de paiement. Un refus bancaire reste possible et doit être expliqué à l'utilisateur.
- **Équipe** : 2 développeurs aujourd'hui, puis 5 développeurs et 1 Lead Developer à un an ; aucune expertise interne du paiement n'est documentée.
- **Sécurité** : faire saisir les données de carte et les justificatifs d'identité directement chez le PSP. Looply conserve seulement les références et états utiles à ses commandes.
- **Budget** : arbitrer les frais du prestataire, le support, les litiges et le coût de développement ; aucun volume de transactions ni devis n'est disponible.
- **À 1 an** : intégrer le paiement au backend modulaire NestJS, avec PostgreSQL pour les commandes et leur suivi.
- **À 3 ans** : permettre l'extraction de l'orchestration en service autonome si le besoin est démontré ; le traitement des fonds reste délégué.

## 2. Parties prenantes

- **Timothé — Tech Lead** : garantit la cohérence entre commande, réservation, paiement et remboursement ; organise les tests de panne et de reprise.
- **Émilie — Architecture / Infra** : prépare les secrets, les traitements asynchrones, la supervision et la reprise après incident.
- **Vic — Sécurité / Conformité** : vérifie les responsabilités contractuelles, le parcours d'identification des vendeurs, l'authentification forte et le périmètre PCI DSS.
- **Julie — Produit / Business** : fixe la commission, le moment du reversement et les règles de remboursement ; évalue les frais et la charge du support.
- **Acheteurs et vendeurs** : attendent un état de commande compréhensible, des montants exacts et un suivi des sommes versées ou remboursées.

## 3. Énoncé du problème

Comment proposer un paiement de marketplace fiable et exploitable par une petite équipe, tout en maîtrisant les obligations de Looply et en préparant une éventuelle extraction du module ?

Le choix du PSP et l'emplacement du code sont deux sujets distincts : une intégration dans le modulith peut déléguer entièrement le traitement des fonds à un PSP. Construire et exploiter nous-mêmes les fonctions réglementées est écarté : l'équipe, le budget et les autorisations nécessaires ne sont pas établis. Écrire un service logiciel ne confère aucun statut réglementaire.

## 4. Facteurs de décision

- **Sécurité / conformité** : réduire les données sensibles traitées par Looply et documenter les responsabilités de chaque acteur. Un PSP ne rend pas automatiquement l'application conforme.
- **Scalabilité** : absorber les notifications et les reprises pendant les pics, dans les limites du prestataire et de la base.
- **Fiabilité** : empêcher les doubles opérations, retrouver les paiements dont la réponse a été perdue et rapprocher les états locaux de ceux du PSP.
- **Évolution métier** : gérer commissions, annulations, remboursements et litiges sans coupler tout le domaine au SDK d'un fournisseur.
- **Maintenabilité** : garder un seul déploiement backend à un an et un module dont les règles sont testables indépendamment du PSP.
- **Coût et délai** : privilégier les parcours hébergés, en intégrant les frais de transaction, de reversement, de change et de litige au coût complet.

## 5. Options envisagées

### Option 1 — Conserver le monolithe Next.js pour l'intégration

- **Description** : ne pas changer l'architecture actuelle et intégrer un PSP marketplace depuis les routes serveur Next.js, avec les commandes dans Firestore. Cela décrit une option d'intégration, sans supposer qu'un paiement existe déjà.
- **Avantages** : un seul projet à exploiter et peu de changement initial ; les transactions Firestore permettent de protéger les changements d'état locaux si elles sont correctement utilisées. [Transactions Firestore](https://firebase.google.com/docs/firestore/manage-data/transactions).
- **Limites** : risque de couplage aux routes et au SDK du fournisseur ; intégration à reprendre lors de la migration du backend. Idempotence, autorisations, rapprochement et gestion des incidents restent indispensables.
- **Conclusion** : solution de transition acceptable tant que la stack actuelle demeure ; elle ne constitue pas la cible à un an retenue dans l'[ADR-0001](0001-stack-technique.md).

### Option 2 — PSP marketplace avec orchestration dans le modulith

- **Description** : déléguer le traitement du paiement au PSP et conserver dans un module Looply les commandes, les commissions et la synchronisation des états.
- **Avantages** : mise en place plus courte, réduction de l'exposition aux données sensibles, cohérence locale des commandes et exploitation adaptée à six développeurs.
- **Limites** : frais et dépendance fournisseur ; pannes externes, notifications retardées et litiges restent à gérer côté plateforme.
- **Conclusion** : meilleur compromis à un an si le contrat et le circuit des fonds couvrent la vente entre particuliers.

### Option 3 — PSP marketplace avec orchestration dans un microservice

- **Description** : conserver le même PSP mais déployer séparément le service Looply chargé des paiements.
- **Avantages** : déploiements, permissions et capacité de traitement indépendants ; isolation d'une partie des incidents.
- **Limites** : cohérence distribuée entre commandes et paiements, échanges réseau supplémentaires et supervision plus complexe ; les frais et obligations du PSP subsistent.
- **Conclusion** : option de réexamen à trois ans, sans avantage démontré aujourd'hui face au module interne.

### Prestataires comparés pour l'option 2

- **Stripe Connect** : candidat retenu pour les comptes vendeurs et les commissions, avec onboarding hébergé et page Stripe Checkout. Ces parcours limitent le code spécifique à maintenir. L'éligibilité des particuliers, les pays, les responsabilités sur les litiges et les conditions de reversement doivent être confirmés dans le contrat. [Documentation Connect](https://docs.stripe.com/connect/marketplace), [onboarding hébergé](https://docs.stripe.com/connect/hosted-onboarding), [Checkout](https://docs.stripe.com/payments/checkout).
- **Mangopay** : alternative pertinente si le produit nécessite des portefeuilles, des transferts entre ceux-ci et des reversements associés. Ce modèle ajoute des concepts qui ne sont pas nécessaires au parcours initial retenu. [Documentation des portefeuilles Mangopay](https://docs.mangopay.com/guides/e-wallet-system).
- **PayPal pour plateformes** : alternative pour intégrer vendeurs, paiements et commissions dans son offre destinée aux marketplaces. L'accès en production nécessite l'approbation de la plateforme par PayPal ; un simple bouton de paiement ne couvre pas à lui seul ce besoin. [Documentation PayPal pour plateformes](https://developer.paypal.com/platforms/overview).

Aucun classement tarifaire n'est affirmé : Julie comparera les offres sur le panier moyen, le nombre de vendeurs actifs, les volumes, les remboursements et les litiges du scénario Looply.

## 6. Décision prise et impacts

**Option retenue pour validation : option 2, avec Stripe Connect, onboarding vendeur hébergé et Checkout hébergé.** Le module `Paiement` utilise un port métier et un adaptateur Stripe, conformément à l'[ADR-0005](0005-architecture-hexagonale.md). Il reste dans le modulith à un an.

### Fonctionnement retenu

1. **Préparer la vente côté serveur** : vérifier l'acheteur, le vendeur, l'annonce disponible, le prix et la commission. Réserver l'article et créer une commande identifiée ; ne jamais reprendre aveuglément un montant reçu du navigateur.
2. **Créer le paiement chez le PSP** : associer la tentative à la commande et conserver sa référence. Utiliser une clé d'idempotence stable par opération et une contrainte locale empêchant deux opérations équivalentes. Les clés PSP ne remplacent pas ce suivi durable. [Documentation Stripe sur l'idempotence](https://docs.stripe.com/api/idempotent_requests).
3. **Confirmer par le backend** : vérifier la signature des webhooks sur le corps brut, enregistrer durablement l'événement avant acquittement, puis le traiter de façon idempotente. Accepter les doublons et les événements reçus dans le désordre ; consulter l'état du PSP en cas d'ambiguïté. La page de retour du navigateur ne prouve pas le paiement. [Documentation Stripe sur les webhooks](https://docs.stripe.com/webhooks).
4. **Rapprocher les états** : une tâche planifiée vérifie les commandes restées en attente, les paiements, les transferts et les remboursements. Une réservation arrivée à expiration ne suffit pas à conclure à l'échec du paiement ; si un succès tardif survient après réattribution de l'article, déclencher un remboursement suivi et informer l'acheteur.
5. **Verser au vendeur** : pour le parcours initial, une commande porte sur un vendeur. Le schéma proposé sépare le paiement et le transfert au compte connecté, afin de déclencher le transfert selon l'état de vente prévu par le produit. Ce schéma, les délais et la responsabilité des soldes négatifs doivent être confirmés avec le PSP avant mise en production ; Looply ne promet pas un service de séquestre. Les remboursements et éventuelles reprises de transfert sont suivis séparément. [Documentation Stripe sur les paiements et transferts séparés](https://docs.stripe.com/connect/separate-charges-and-transfers).

### Sécurité et exploitation

- **Authentification forte** : utiliser le parcours Checkout prévu pour gérer la SCA lorsqu'elle s'applique, y compris les demandes d'authentification de la banque ; prévoir les parcours d'abandon et de refus. [Documentation Stripe sur la SCA](https://docs.stripe.com/strong-customer-authentication).
- **Identité des vendeurs** : confier la collecte des justificatifs au parcours hébergé et conditionner les opérations aux capacités autorisées par le PSP. Looply suit les exigences restantes sans recopier les documents d'identité.
- **PCI DSS** : éviter que les données de carte traversent les serveurs et les journaux Looply réduit le périmètre ; les obligations de sécurité et d'attestation applicables restent à vérifier. [Guide de sécurité Stripe](https://docs.stripe.com/security/guide).
- **Supervision** : suivre les erreurs techniques, l'âge des événements en attente, les écarts de rapprochement et les remboursements bloqués. Séparer ces indicateurs des refus bancaires.
- **Validation technique prévue** : scénarios en environnement de test du PSP couvrant paiement accepté, refusé, authentification abandonnée, timeout, doublon de webhook, remboursement et reprise après indisponibilité. Simuler les pics côté application sans charger les API de production du PSP.

### Impacts et réexamen

- **Positifs** : périmètre sensible réduit, parcours vendeur et acheteur disponibles plus vite, règles métier isolées et trajectoire d'extraction possible.
- **Négatifs / risques** : dépendance à Stripe, coûts variables, évolution des API et charge de traitement des litiges ; la disponibilité globale dépend aussi du PSP.
- **Équipe / budget** : prévoir du temps pour les tests, le rapprochement et le support, pas seulement pour le formulaire de paiement. Aucune économie chiffrée n'est démontrée à ce stade.
- **Réexamen du PSP** : déclenché par un pays ou un type de vendeur non couvert, un parcours de reversement incompatible, une évolution contractuelle ou un coût complet dépassant le budget retenu par le produit.
- **Réexamen du déploiement** : extraire le module si un besoin d'isolation ou d'autonomie de livraison est démontré, et si une équipe peut en assurer l'exploitation. Une hausse de trafic seule ne justifie pas automatiquement un microservice.

## Liens

- [ADR-0001 — Stack technique](0001-stack-technique.md)
- [ADR-0003 — Infrastructure et scalabilité](0003-infrastructure-kubernetes.md)
- [ADR-0005 — Architecture hexagonale](0005-architecture-hexagonale.md)
- [ADR-0006 — Données personnelles et sécurité](0006-donnees-personnelles-securite.md)
- [Architecture cible et équipe](../Architecture-cible.md)

Sources officielles consultées le 27 novembre 2026. Les décisions décrivent la cible proposée, pas une intégration déjà réalisée.
