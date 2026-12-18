# ADR-0004 : Géolocalisation et recherche de proximité

- **Produit** : Looply
- **Type** : Fonctionnel
- **Statut** : À valider
- **Date du statut** : 2026-12-10
- **Auteurs** : Timothé (Tech Lead), Julie (Produit / Business)

## 1. Contexte

Looply met en relation des particuliers pour vendre des vêtements et des objets de décoration. Un acheteur doit trouver des annonces proches de lui, avec des filtres de catégorie, de prix et de disponibilité. La localisation d'une annonce ne doit pas révéler le domicile du vendeur.

Le dossier décrit un monolithe Next.js + Firebase à 6 mois, mais ne précise pas l'implémentation actuelle de la recherche géographique. La solution par geohash constitue donc une option de continuité, pas une fonctionnalité considérée comme déjà développée.

- **À 1 an** : intégrer la recherche de proximité au modulith NestJS et au PostgreSQL managé proposés dans l'[ADR-0001](0001-stack-technique.md), avec une équipe de 5 développeurs et 1 Lead Dev.
- **À 3 ans** : permettre l'extraction de la recherche si son volume ou ses besoins deviennent distincts de ceux des commandes. Cette extraction reste conditionnelle.
- **Contraintes** : pics de trafic ×10, budget limité, absence de mesure de charge dans le dépôt et protection des données de localisation.

## 2. Parties prenantes

- **Julie — Produit / Business** : définit la précision utile à la recherche et la présentation des distances approximatives.
- **Timothé — Tech Lead** : garantit la cohérence des filtres, de la pagination et du contrat de recherche.
- **Émilie — Architecte / Infra** : prépare les index, le dimensionnement de PostgreSQL et le suivi des requêtes lentes.
- **Vic — Sécurité / Conformité** : contrôle les données collectées, leur exposition et les risques de déduction d'une adresse.
- **Vendeurs et acheteurs** : ont besoin de résultats pertinents, d'un choix de localisation compréhensible et d'une remise en main propre maîtrisée.

## 3. Énoncé du problème

Comment rechercher des annonces par distance et par critères métier, tout en maîtrisant le coût des pics de trafic et sans exposer l'adresse exacte des vendeurs ?

## 4. Facteurs de décision

- **Scalabilité** : filtrer les annonces avec un index géospatial, limiter le rayon et paginer les résultats plutôt que parcourir tout le catalogue.
- **Fiabilité** : appliquer les filtres géographiques et de disponibilité à des données cohérentes ; ne pas présenter une distance approximative comme une mesure exacte.
- **Sécurité** : réduire la précision des données publiques, empêcher l'accès aux positions privées et limiter les requêtes automatisées.
- **Évolution métier** : combiner proximité, catégorie, prix et état de l'annonce sans multiplier les copies de données.
- **Maintenabilité** : garder une seule base métier et un adaptateur de recherche remplaçable pour l'équipe de 6 développeurs.
- **Coût** : tenir compte des lectures, de la base managée, du géocodage éventuel et du temps consacré à la synchronisation.

## 5. Options envisagées

### Option 1 — Conserver Firestore et utiliser des geohash

- **Principe** : enregistrer un geohash de la position approximative et réunir les résultats de plusieurs intervalles, puis retirer les résultats hors rayon côté API. La documentation Firebase décrit cette approximation et ses faux positifs. [Source : requêtes géographiques Firestore](https://firebase.google.com/docs/firestore/solutions/geoqueries).
- **Avantages** : réutilise la stack initiale ; évite une migration immédiate ; répond à une recherche simple par proximité.
- **Limites** : plusieurs requêtes et lectures peuvent être nécessaires ; les filtres, le tri global et la pagination demandent davantage de logique applicative ; les faux positifs augmentent le travail avant pagination.
- **Pertinence** : solution de transition si la migration de la base n'est pas encore justifiée et si un essai représentatif satisfait les objectifs de coût et de latence.

### Option 2 — Ajouter PostGIS au PostgreSQL métier

- **Principe** : activer l'extension PostGIS sur la base PostgreSQL managée, stocker la position publique dans une colonne `geography(Point, 4326)` indexée avec GiST et filtrer le rayon avec `ST_DWithin`. Avec le type `geography`, le rayon est exprimé en mètres et cette fonction peut exploiter un index spatial. [Sources : ST_DWithin](https://postgis.net/docs/ST_DWithin.html), [indexation spatiale](https://postgis.net/workshops/en/postgis-intro/indexing.html).
- **Avantages** : combine proximité et filtres métier dans la même requête ; réutilise la base retenue pour les annonces ; évite une synchronisation avec un moteur supplémentaire ; conserve les transactions du modèle relationnel.
- **Limites** : demande des compétences SQL et des vérifications de plans d'exécution ; la recherche partage les ressources de la base avec les commandes ; l'offre de PostgreSQL choisie doit prendre en charge PostGIS.
- **Pertinence** : correspond à la trajectoire à 1 an et limite le nombre de composants à exploiter.

### Option 3 — Créer un index de recherche externe

- **Principe** : conserver les annonces dans la base métier et maintenir une projection dans un moteur de recherche disposant de filtres géographiques. Le géocodage d'une ville ou d'une adresse reste un besoin distinct du moteur de recherche.
- **Avantages** : permet d'isoler la charge de recherche et de faire évoluer la pertinence textuelle indépendamment de la base métier.
- **Limites** : ajoute un service, un coût et un flux de synchronisation ; les résultats peuvent accuser un retard sur la base ; les suppressions doivent se propager à l'index ; le choix d'un fournisseur demande un comparatif dédié.
- **Pertinence** : à réexaminer si la recherche textuelle, les facettes ou la charge dépassent les capacités mesurées de PostgreSQL/PostGIS.

### Synthèse du comparatif

- **Mise en place immédiate** : Firestore réduit l'effort initial ; PostGIS accompagne la migration prévue ; un index externe ajoute le plus de composants.
- **Cohérence et filtres métier** : PostGIS évite la duplication des annonces ; les deux autres options demandent davantage de traitement ou de synchronisation.
- **Scalabilité** : les trois options doivent être testées à ×10 ; un index séparé isole mieux la recherche, mais cela ne justifie pas son coût à ce stade.
- **Protection de la localisation** : aucune technologie ne suffit à elle seule ; le choix de la précision et du contrat d'API est déterminant dans tous les cas.

## 6. Décision prise et impacts

**Option retenue pour validation : option 2, PostGIS dans le PostgreSQL métier à l'horizon 1 an.** Elle répond aux recherches combinées et s'appuie sur la base déjà recommandée par le [benchmark](0008-benchmark-stacks.md). Une API de géocodage ne constitue pas un remplacement de cette recherche ; son ajout dépendra du parcours de saisie retenu.

### Règles de localisation proposées

1. Le vendeur choisit une commune, un quartier ou une zone de remise. La recherche publique utilise uniquement un point représentatif de cette zone, jamais une adresse privée exacte.
2. L'interface affiche la zone et une distance arrondie ou une tranche, annoncée comme approximative. Le filtrage et le tri reposent eux aussi sur le point public, pour que des recherches répétées ne permettent pas de reconstruire une position privée.
3. La localisation du navigateur reste facultative ; la saisie manuelle d'une ville permet d'utiliser la recherche sans cette permission. La position de l'acheteur sert à la requête et n'est pas conservée par défaut dans son profil ou les journaux.
4. Une adresse précise de remise n'est collectée que si le parcours l'exige, dans un espace privé accessible aux participants autorisés. Elle est exclue des réponses publiques, caches partagés, index de recherche et métadonnées des photos publiées.
5. L'API valide les coordonnées, borne les rayons, limite la fréquence des requêtes et applique une pagination stable. Les limites exactes seront fixées par le produit et les essais de charge ; aucune capacité mesurée n'est disponible dans ce dépôt.

### Mise en œuvre et trajectoire

- Définir un port métier de recherche, avec adaptateurs Firestore et PostGIS pendant la transition, conformément à l'[ADR-0005](0005-architecture-hexagonale.md).
- Migrer les positions publiques avec les annonces ; contrôler les comptes, les zones et les résultats sur un jeu représentatif avant de basculer la lecture. Définir une seule source d'écriture par annonce pendant la migration.
- Vérifier les plans SQL, la pagination, les limites de rayon et la latence sous un trafic simulé ×10. Mesurer aussi le coût et l'impact sur les commandes avant de valider la capacité.
- À 3 ans, conserver l'interface de recherche si le moteur devient un service distinct ; prévoir alors une projection reconstruisible et des événements de suppression fiables.

### Impacts et réexamen

- **Impacts positifs** : données et filtres réunis dans PostgreSQL ; moins de synchronisation ; localisation publique minimisée ; remplacement du moteur possible derrière le même port.
- **Risques et coûts** : apprentissage de PostGIS, migration des annonces, contention possible sur la base et perte volontaire de précision. La recherche ne promet ni itinéraire ni distance de déplacement réelle.
- **Condition de réexamen** : après les essais ×10 puis à chaque évolution majeure du catalogue, revoir le choix si les objectifs de latence ou de coût convenus ne sont plus tenus malgré l'optimisation, si la recherche pénalise les commandes ou si la pertinence textuelle exige un moteur spécialisé.
- **Responsables** : Julie valide la précision du parcours ; Timothé et Émilie présentent les mesures ; Vic examine l'exposition des données avant la mise en production.

### Impacts

- [ADR-0001 — Stack technique](0001-stack-technique.md)
- [ADR-0003 — Infrastructure et scalabilité](0003-infrastructure-kubernetes.md)
- [ADR-0005 — Architecture hexagonale](0005-architecture-hexagonale.md)
- [ADR-0006 — Données personnelles et sécurité](0006-donnees-personnelles-securite.md)
- [Architecture cible](../Architecture-cible.md)
