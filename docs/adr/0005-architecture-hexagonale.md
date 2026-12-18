# ADR-0005 : Organisation interne du code (architecture hexagonale)

- **Produit** : Looply
- **Type** : Applicatif
- **Statut** : À valider
- **Date du statut** : 2026-12-03
- **Auteurs** : Timothé (Tech Lead), Émilie (Architecte / Infra)

## 1. Contexte

Looply part d'un monolithe Next.js avec Firebase. Le code applicatif n'est pas présent dans ce dépôt : son niveau réel de couplage n'a pas été audité. Le risque à traiter est la dispersion des règles de réservation, de disponibilité et de paiement dans les pages, les accès aux données et les appels aux prestataires.

À un an, cinq développeurs et un Lead Developer doivent pouvoir travailler sur un backend NestJS modulaire. À trois ans, certains domaines pourront être déployés séparément. La séparation du métier et des outils doit réduire le coût de ces évolutions, sans promettre qu'une extraction se fera sans aucun travail.

Le modulith décrit le découpage et le déploiement du backend. L'architecture hexagonale décrit l'organisation interne de ses modules : ces deux choix se complètent.

## 2. Parties prenantes

- **Timothé — Tech Lead** : définit les frontières métier, conventions d'import et contrats entre modules ; veille à leur application lors des revues.
- **Émilie — Architecture / Infra** : maintient des adaptateurs remplaçables pour les données, files de messages et services cloud.
- **Vic — Sécurité / Conformité** : place les contrôles d'accès au bon niveau et limite la circulation des données sensibles.
- **Julie — Produit / Business** : valide le vocabulaire métier, les règles de réservation et l'ordre des refactorisations.
- **Équipe de développement** : applique les conventions et entretient les tests des règles et des intégrations.

## 3. Énoncé du problème

Comment organiser le code pour tester les règles métier indépendamment des outils, faire évoluer Firebase vers PostgreSQL et permettre des extractions ciblées sans réécriture complète du métier ?

## 4. Facteurs de décision

- **Scalabilité** : rendre les domaines identifiables pour pouvoir déplacer un traitement coûteux sans restructurer tout le backend.
- **Fiabilité** : tester les invariants de vente et les scénarios d'échec sans dépendre de services externes.
- **Sécurité** : imposer les droits métier dans les cas d'usage et réserver les secrets aux adaptateurs.
- **Évolution métier** : modifier une règle de commission ou de disponibilité sans changer le framework ni le modèle d'API public.
- **Maintenabilité** : rendre les responsabilités et dépendances compréhensibles pour six développeurs.
- **Coût** : limiter les abstractions aux frontières utiles ; éviter de créer une interface pour chaque fonction.

## 5. Options envisagées

### Option 1 — Conserver une organisation par couches techniques

Regrouper les fichiers dans des répertoires globaux de pages, contrôleurs, services et accès aux données, sans règle supplémentaire sur les dépendances.

- **Avantages** : organisation connue, démarrage rapide et peu d'abstractions.
- **Limites** : un changement métier peut traverser de nombreuses couches ; risque de services partagés trop larges et de dépendances directes au SDK Firebase ou à l'ORM.
- **Usage** : acceptable pour un périmètre simple ; moins adapté à plusieurs domaines qui évoluent en parallèle.

### Option 2 — Modules métier avec ports et adaptateurs

Chaque module expose des cas d'usage et conserve ses règles métier indépendantes du framework et des fournisseurs. Les ports décrivent les capacités nécessaires ; les adaptateurs implémentent les échanges avec HTTP, PostgreSQL, Firebase ou le prestataire de paiement.

- **Avantages** : règles testables en isolation, dépendances explicites et remplacement localisé d'un fournisseur. Cette séparation entre l'application et ses moyens d'interaction est le principe des ports et adaptateurs. [Article de référence d'Alistair Cockburn](https://alistair.cockburn.us/hexagonal-architecture).
- **Limites** : interfaces, traductions de données et conventions à maintenir ; apprentissage commun nécessaire ; risque de complexité inutile pour les opérations triviales.
- **Usage** : adapté aux domaines où les invariants et les intégrations sont structurants, notamment annonces, commandes et paiement.

### Option 3 — Modules par fonctionnalité sans isolation technique

Rassembler les pages, traitements et accès aux données d'une même fonctionnalité dans un répertoire, tout en autorisant le métier à utiliser directement les bibliothèques techniques.

- **Avantages** : navigation aisée par fonctionnalité et meilleure répartition du travail que des couches globales.
- **Limites** : remplacer un fournisseur ou extraire un module demande encore de modifier ses règles ; les imports entre fonctionnalités peuvent recréer un couplage général.
- **Usage** : amélioration progressive possible, mais insuffisante pour les frontières critiques de Looply.

### Comparaison au regard des priorités

- **Délai initial** : les options 1 et 3 sont plus rapides à démarrer ; l'option 2 demande de définir les contrats avant l'intégration.
- **Fiabilité et sécurité** : l'option 2 donne un emplacement explicite aux invariants et à leur vérification ; les deux autres options exigent davantage de discipline pour éviter leur dispersion.
- **Évolution et équipe** : les options 2 et 3 suivent les domaines métier ; seule l'option 2 impose ici l'indépendance vis-à-vis des fournisseurs.
- **Scalabilité** : aucune organisation de code ne crée de capacité supplémentaire. L'option 2 facilite l'isolation d'un domaine, mais l'infrastructure et les données restent à dimensionner.
- **Coût à long terme** : l'option 2 vise à réduire le coût des changements techniques ; ce gain dépend du respect des frontières et de la simplicité des abstractions.

## 6. Décision prise et impacts

### Choix soumis à validation

**Retenir l'option 2 : un modulith organisé par domaines, avec une architecture hexagonale proportionnée à chaque module.** Le domaine et les cas d'usage sont écrits en TypeScript ; NestJS assemble les adaptateurs et fournit l'interface HTTP. Les modules et l'injection de dépendances de NestJS facilitent cet assemblage, mais ne garantissent pas à eux seuls l'indépendance du métier. [Modules NestJS](https://docs.nestjs.com/modules) et [injection de dépendances](https://docs.nestjs.com/providers).

### Frontières proposées

- **Identité / profils** : relier les identifiants Firebase aux profils et aux permissions de Looply ; l'authentification technique reste déléguée.
- **Annonces / disponibilités** : publier, modifier, retirer et réserver un article ; empêcher deux ventes concurrentes du même article.
- **Commandes** : gérer le cycle de la vente, les montants calculés et les transitions autorisées.
- **Paiement** : orchestrer les demandes et événements du prestataire, sans stocker de données de carte ni réimplémenter son activité financière.
- **Recherche / proximité** : fournir une vue consultable des annonces, sans devenir propriétaire de leur état de disponibilité.
- **Messagerie / notifications** : gérer les échanges autorisés et les envois différés.

Ces frontières sont un premier découpage à confronter aux cas d'usage. La réservation et la commande peuvent conserver une transaction commune dans le modulith si leur cohérence l'exige ; il ne faut pas distribuer prématurément cet invariant.

### Règles d'organisation

- **Dépendances dirigées vers le métier** : le domaine n'importe ni Next.js, ni NestJS, ni SDK de paiement, ni ORM. Les cas d'usage manipulent des objets métier et des ports définis par leurs besoins.
- **Adaptateurs entrants** : contrôleurs HTTP, tâches planifiées et consommateurs d'événements traduisent l'entrée, vérifient son format et appellent un cas d'usage.
- **Adaptateurs sortants** : dépôts PostgreSQL ou Firestore, client de paiement et envoi de messages implémentent les ports nécessaires. Leurs erreurs sont traduites en erreurs connues de l'application.
- **Autorisation** : le contrôle d'identité à l'entrée ne remplace pas la vérification des droits sur la ressource dans le cas d'usage. Un vendeur ne peut modifier que ses propres annonces, quel que soit le point d'entrée.
- **Contrats entre modules** : utiliser des opérations publiques ou des événements documentés ; ne pas importer le dépôt interne d'un voisin ni modifier ses tables directement. Le partage d'une instance PostgreSQL n'implique pas un accès libre à toutes les données.
- **Transactions** : définir explicitement leur périmètre. Une opération métier qui publie un événement durable enregistre cet événement avec son changement d'état dans une même transaction, puis le fait distribuer et reprendre par un worker ; les consommateurs tolèrent les doublons.
- **Simplicité** : garder les calculs simples dans le domaine, réserver les ports aux frontières utiles et éviter un noyau partagé contenant tous les modèles du projet.

### Exemple : réserver une annonce

1. Le contrôleur reçoit l'identité de l'acheteur et l'identifiant de l'annonce, puis appelle le cas d'usage de réservation.
2. Le cas d'usage vérifie l'autorisation, la disponibilité et les règles de réservation.
3. L'adaptateur de persistance applique la mise à jour concurrente de manière atomique et signale un conflit si un autre acheteur a déjà réservé l'article.
4. La commande et l'événement à traiter sont enregistrés selon le périmètre transactionnel défini ; l'appel au prestataire est orchestré avec reprise et idempotence, sans maintenir une transaction SQL ouverte pendant l'attente réseau.
5. Les tests du métier utilisent des adaptateurs de test ; des tests d'intégration distincts vérifient réellement les conflits concurrents et la persistance.

### Adoption et vérification

Commencer par un parcours critique, documenter son contrat puis appliquer le même modèle aux changements suivants. Éviter une refonte de tous les écrans avant de livrer une valeur métier.

Timothé fait vérifier les imports entre modules dans la CI et les revues. Les tests ciblent les invariants, autorisations, échecs de paiement et conflits de réservation ; des tests de contrat vérifient que les adaptateurs respectent le même comportement. À l'extraction d'un service, ajouter les délais d'attente, reprises, versions de contrat et procédures d'incident nécessaires au réseau.

### Impacts et conditions de réexamen

- **Positifs** : tests métier rapides, changements de fournisseur localisés, responsabilités lisibles et préparation de la migration vers PostgreSQL.
- **Négatifs / risques** : davantage de fichiers et de traductions, abstractions trop générales, dépendances circulaires si les frontières ne sont pas maintenues.
- **Équipe / budget** : prévoir une séance commune sur les conventions et un premier module de référence ; intégrer la refactorisation aux fonctionnalités et à la migration de l'ADR-0001.
- **Réexamen** : revoir une frontière si plusieurs fonctionnalités successives imposent de modifier les mêmes modules ensemble, si des dépendances circulaires apparaissent ou si les abstractions ralentissent des opérations sans invariant. Simplifier avant de multiplier les services.
- **Horizon trois ans** : extraire un module seulement avec un besoin mesuré de capacité ou d'autonomie, un propriétaire identifié et des données dont la responsabilité est claire. Une organisation hexagonale réduit le travail, mais ne supprime pas les problèmes de cohérence distribuée.

### Impacts

- [ADR-0001 — Stack technique](0001-stack-technique.md)
- [ADR-0002 — Paiement](0002-service-paiement.md)
- [ADR-0003 — Infrastructure](0003-infrastructure-kubernetes.md)
- [ADR-0006 — Données personnelles et sécurité](0006-donnees-personnelles-securite.md)
- [Architecture cible](../Architecture-cible.md)
