# ADR-0003 : Infrastructure et scalabilité

- **Produit** : Looply
- **Type** : Applicatif
- **Statut** : À valider
- **Date du statut** : 2026-12-04
- **Auteurs** : Timothé (Tech Lead), Émilie (Architecte / Infra)

## 1. Contexte

Le dossier décrit un monolithe Next.js avec Firebase à six mois. À un an, la trajectoire retenue prévoit un frontend Next.js et une API modulaire NestJS avec PostgreSQL managé. L'équipe compte alors cinq développeurs et un Lead Developer, sans capacité d'exploitation dédiée documentée.

Looply doit absorber des pics de trafic ×10 et disposer d'indicateurs exploitables sur les recherches, commandes et paiements. Le débit de référence, la durée des pics, les quotas disponibles et le coût admissible ne sont pas encore mesurés. Un multiplicateur ×10 ne suffit donc pas à dimensionner une infrastructure.

À trois ans, plusieurs services pourront être déployés indépendamment. Le choix de Kubernetes doit répondre à une contrainte démontrée ; le besoin de tableaux de bord n'impose pas de cluster.

## 2. Parties prenantes

- **Émilie — Architecture / Infra** : dimensionnement, configuration, sauvegardes, déploiements et procédures d'incident.
- **Timothé — Tech Lead** : comportement du backend sous charge, contrats d'API et automatisation de la livraison.
- **Vic — Sécurité / Conformité** : permissions cloud, secrets, accès aux journaux et localisation des données.
- **Julie — Produit / Business** : objectifs de service, fenêtre de maintenance, budget et priorisation des parcours critiques.
- **Équipe de développement** : diagnostic des incidents et maintien des procédures ; une responsabilité d'exploitation est attribuée même avec un service managé.

## 3. Énoncé du problème

Quel hébergement permet de supporter les pics ×10 et de suivre la santé de Looply, avec une exploitation adaptée à six développeurs et une évolution possible vers plusieurs services ?

## 4. Facteurs de décision

- **Scalabilité** : répliquer l'API sans saturer PostgreSQL ni les prestataires externes ; limiter les traitements concurrents.
- **Fiabilité** : disposer de contrôles de santé, de déploiements progressifs, de sauvegardes restaurables et d'une reprise des tâches en échec.
- **Sécurité** : secrets centralisés, identités de service distinctes, accès minimaux et environnements isolés.
- **Évolution métier** : déployer le modulith aujourd'hui et des services ou workers autonomes si le besoin apparaît.
- **Maintenabilité** : réduire les composants que l'équipe doit administrer ; rendre leur configuration reproductible.
- **Coût global** : suivre les ressources, la base, le stockage, le réseau, les journaux et le temps humain d'exploitation.

## 5. Options envisagées

### Option 1 — Conserver l'hébergement managé actuel

Conserver le déploiement Next.js et les services Firebase décrits dans l'état initial. Le fournisseur exact du frontend n'est pas établi dans le dépôt ; Vercel est une possibilité, pas un service déjà constaté.

- **Avantages** : continuité, faible effort de migration et peu de composants à administrer.
- **Limites** : ne répond pas seul au passage du backend vers NestJS et PostgreSQL ; quotas, facturation et requêtes Firebase restent à surveiller.
- **Usage retenu** : maintien du frontend et des composants Firebase encore utiles pendant la transition.

### Option 2 — Déployer un cluster Kubernetes

Déployer les conteneurs sur un cluster, de préférence managé si cette option est adoptée. Configurer les ressources, la réplication, le réseau, les mises à jour et l'accès aux données.

- **Avantages** : contrôle détaillé de l'exécution et du réseau ; possibilité de politiques communes lorsque de nombreux services ont des contraintes distinctes.
- **Limites** : configuration, exploitation et diagnostic plus complexes ; coût de capacité et de compétences ; migration et sécurité du cluster à organiser.
- **Observabilité** : Kubernetes ne remplace pas l'instrumentation applicative. Métriques, journaux et traces doivent être collectés et interprétés. [Documentation Kubernetes sur l'observabilité](https://kubernetes.io/docs/concepts/cluster-administration/observability/).
- **Pertinence** : option future si les limites de l'hébergement managé sont démontrées et qu'une capacité d'exploitation est disponible.

### Option 3 — Conteneurs managés sur Cloud Run

Déployer l'API NestJS sous forme de conteneur sur Cloud Run, avec PostgreSQL managé dans une région européenne compatible avec PostGIS. Conserver un hébergement Next.js adapté au rendu hybride de l'ADR-0007 et le stockage objet pour les photos.

- **Avantages** : pas de cluster à administrer ; déploiement par révision ; réplication de l'API selon la demande ; même principe réutilisable pour des services séparés.
- **Limites** : latence de démarrage, quotas, dépendance aux services du fournisseur et saturation possible de la base. L'autoscaling doit être configuré et testé. [Autoscaling Cloud Run](https://docs.cloud.google.com/run/docs/about-instance-autoscaling).
- **Coût** : calcul lié à l'usage, auquel s'ajoutent notamment la base provisionnée et l'observabilité ; aucune économie n'est garantie sans estimation du trafic.
- **Pertinence** : compromis retenu pour le backend à un an.

### Comparaison au regard des priorités

- **Équipe / délai** : l'option 1 est la plus immédiate ; l'option 3 accompagne la nouvelle API ; l'option 2 demande le plus d'apprentissage et d'exploitation.
- **Charge et fiabilité** : les trois options dépendent du dimensionnement des données et des services externes. Ajouter des instances ne corrige ni une requête lente ni un prestataire saturé.
- **Sécurité** : les options managées réduisent le périmètre système à administrer ; les droits applicatifs, secrets et configurations restent à la charge de Looply.
- **Évolution** : l'option 3 permet déjà plusieurs services indépendants ; l'option 2 apporte davantage de contrôle si celui-ci devient nécessaire.
- **Coût** : comparer le coût complet à charge équivalente, y compris les heures d'exploitation, et pas seulement le prix d'un conteneur ou d'un nœud.

## 6. Décision prise et impacts

### Choix soumis à validation

**Retenir l'option 3 pour le backend à un an.** Garder les services existants encore utiles pendant la migration. Différer Kubernetes jusqu'à ce qu'une contrainte précise et un bilan d'exploitation justifient son adoption.

### Mise en œuvre prévue

- **Configuration reproductible** : versionner les paramètres d'infrastructure ; séparer développement, préproduction et production ; construire une image identifiable et prévoir un retour à la révision précédente.
- **API sans état local durable** : stocker les données dans PostgreSQL et les fichiers dans le stockage objet ; ne pas dépendre de la mémoire d'une instance pour les sessions ou les traitements à reprendre.
- **Capacité** : ajuster concurrence par instance, minimum d'instances et plafond d'autoscaling à partir des mesures. Vérifier les quotas avant les campagnes de trafic.
- **Protection de PostgreSQL** : borner le pool de connexions de chaque instance et réserver une marge pour les migrations, les workers et l'administration. Le produit « instances actives × connexions par instance » doit rester compatible avec la capacité utile de la base, en tenant compte des déploiements et des dépassements transitoires. [Gestion des connexions Cloud SQL](https://docs.cloud.google.com/sql/docs/postgres/manage-connections) et [limites d'instances Cloud Run](https://docs.cloud.google.com/run/docs/configuring/max-instances).
- **Traitements différés** : placer notifications et tâches longues dans une file durable ; prévoir des reprises limitées, une déduplication et une file d'échecs examinable. Un appel de paiement ne doit pas être rejoué sans clé d'idempotence.
- **Protection contre les surcharges** : pagination, limites de débit et délais d'attente ; diminuer les fonctions non essentielles avant de compromettre les commandes et paiements.
- **Observabilité** : centraliser les journaux techniques sans données sensibles, corréler les requêtes, et surveiller erreurs, latence, connexions SQL, retard des tâches et états de paiement. Les métriques Cloud Run sont consultables dans Cloud Monitoring ; les indicateurs métier restent à instrumenter. [Supervision Cloud Run](https://docs.cloud.google.com/run/docs/monitoring).
- **Continuité** : sauvegardes automatiques, restauration à un instant donné si l'offre retenue le permet, exercice de restauration et déploiement progressif. Comparer les options de haute disponibilité de PostgreSQL au coût d'une interruption avant la mise en production cible.

### Objectifs proposés et vérification

Ces valeurs sont des **hypothèses de travail à valider**, pas des performances constatées ni des engagements contractuels :

- **Disponibilité** : viser 99,9 % mensuels pour les parcours essentiels, mesurés depuis l'extérieur.
- **API de consultation** : viser un temps de réponse au 95e percentile inférieur à 500 ms et moins de 1 % d'erreurs serveur pendant un test ×10 ; mesurer séparément l'attente des prestataires.
- **Reprise des données** : viser un RPO de 15 minutes au plus, c'est-à-dire la perte maximale de données admise, et un RTO de 4 heures au plus, c'est-à-dire le délai de restauration visé. Ces objectifs n'autorisent aucune perte financière silencieuse : rapprocher les paiements avec le prestataire après incident.
- **Test de capacité** : établir le débit normal observé, son mélange de parcours et la durée des pointes ; reproduire dix fois ce débit avec des données représentatives, des caches froids puis chauds, et vérifier la reprise après saturation.
- **Budget** : construire une estimation au trafic normal et au pic, fixer une enveloppe avant lancement et déclencher des alertes de consommation. Le plafond d'instances n'est pas un plafond garanti de facturation.

Émilie et Timothé conduisent les mesures ; Julie arbitre les objectifs de service et le budget. La bascule n'est réalisée qu'après vérification des parcours critiques, de la restauration et de la capacité SQL.

### Impacts et conditions de réexamen

- **Positifs** : exploitation plus légère qu'un cluster, capacité ajustable, déploiement indépendant du frontend et visibilité sur les incidents.
- **Négatifs / risques** : dépendance au fournisseur, coût fixe de la base, démarrages à froid et risque de surcharge en cascade si les limites sont mal configurées.
- **À un an** : sortir un worker ou un module si les mesures montrent qu'il dégrade le temps de réponse de l'API ou nécessite un cycle de déploiement distinct. Identifier son responsable avant l'extraction.
- **À trois ans** : réexaminer Kubernetes uniquement si des besoins de réseau, d'exécution ou de politiques communes ne sont pas satisfaits par Cloud Run, ou si une comparaison chiffrée démontre un avantage. Exiger une compétence d'exploitation disponible, une couverture des incidents et un prototype représentatif avant changement.
- **Revue anticipée** : après un incident majeur, des échecs répétés au test de charge ou un dépassement durable du budget. Traiter d'abord le goulet mesuré ; une migration d'orchestrateur ne résout pas une saturation SQL.

### Impacts

- [ADR-0001 — Stack technique](0001-stack-technique.md)
- [ADR-0002 — Paiement](0002-service-paiement.md)
- [ADR-0006 — Données personnelles et sécurité](0006-donnees-personnelles-securite.md)
- [ADR-0007 — Stratégie de rendu](0007-strategie-de-rendu.md)
- [ADR-0008 — Benchmark comparatif](0008-benchmark-stacks.md)
- [Architecture cible](../Architecture-cible.md)
