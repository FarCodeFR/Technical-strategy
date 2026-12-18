# Looply — Architecture cible à 6 mois, 1 an et 3 ans

- **Dernière mise à jour** : 2026-12-18.
- **Statut** : À valider — trajectoire et hypothèses de planification.
- **Références** : [synthèse des décisions](adr.md), [stack](adr/0001-stack-technique.md), [infrastructure](adr/0003-infrastructure-kubernetes.md), [benchmark](adr/0008-benchmark-stacks.md).

Le scénario à six mois est décrit comme déjà réalisé dans le dossier initial. Les horizons à un et trois ans sont des cibles ; leur calendrier dépend des besoins observés, de l'équipe et du budget. Le dépôt ne contient pas de mesures de production permettant de confirmer leur dimensionnement.

## 1. À 6 mois — monolithe Next.js + Firebase

### Architecture déclarée

- Front et logique serveur dans un projet Next.js, via routes API et Server Actions.
- Firebase Auth pour l'authentification, Firestore pour les données et Storage pour les photos.
- Cloud Functions pour les traitements événementiels, notamment notifications, emails et modération.
- Pages publiques stables et annonces servies avec génération statique ou revalidation lorsque possible ; pages privées rendues dynamiquement. La politique détaillée proposée figure dans l'[ADR-0007](adr/0007-strategie-de-rendu.md).
- Le prestataire de paiement effectivement déployé n'est pas renseigné dans l'existant ; l'[ADR-0002](adr/0002-service-paiement.md) propose Stripe Connect.

### Équipe

- 2 développeurs : produit, intégrations, tests et exploitation de l'existant.
- 1 designer : parcours de vente, recherche et accessibilité.
- **Total : 3 personnes**, dont 2 développeurs.

### Base budgétaire des notes initiales

- **Salaire indiqué** : 3 000 € brut par personne. Pour le calcul, la période est supposée mensuelle et les trois personnes sont incluses.
- **Masse salariale brute indicative** : 3 × 3 000 € = **9 000 € / mois**, soit **108 000 € / an** à effectif constant.
- **Loyer** : aucun coût prévu dans les notes initiales.
- **Matériel** : aucun achat prévu ; cela suppose du matériel déjà disponible.
- **Services à financer** : hébergement Next.js, usages Firebase, stockage et transfert des photos, emails, supervision et frais du prestataire de paiement.

Ces chiffres décrivent une base de calcul issue du dossier, pas des dépenses constatées. Les charges employeur et les services ne sont pas inclus dans les 9 000 €.

## 2. À 1 an — monolithe modulaire sur services managés

### Architecture proposée

- **Front** : conserver Next.js et un cache réservé aux contenus publics.
- **Backend** : API NestJS en TypeScript, organisée en modules métier et déployée sur Cloud Run.
- **Données** : PostgreSQL managé pour les annonces, réservations, commandes et références de paiement ; PostGIS dans cette même base pour la recherche de proximité.
- **Identité et photos** : conserver Firebase Auth et Storage tant que leur remplacement n'est pas justifié.
- **Paiement** : Stripe Connect proposé pour les opérations financières ; orchestration du prestataire, autorisations des opérations et suivi des paiements dans le module Paiement de Looply.
- **Traitements différés** : tâches durables et reprises contrôlées pour les notifications et événements externes. Un worker séparé peut rester issu du même code applicatif.
- **Exploitation** : métriques, journaux expurgés des données sensibles, alertes, sauvegardes, restauration et procédure de retour arrière.

Les modules initiaux sont Identité / Profils, Annonces / Disponibilités, Recherche, Commandes, Paiement et Messagerie / Notifications. Commandes pilote le cycle de vente ; Annonces / Disponibilités protège la réservation de l'article ; Paiement orchestre le prestataire. Les dépendances passent par des contrats explicites ; aucun module ne modifie directement les tables privées d'un autre.

### Équipe

- 5 développeurs répartis selon les besoins des domaines, avec relecture croisée et relais sur les parcours critiques.
- 1 Lead Developer chargé de la cohérence, des contrats et de la qualité des livraisons.
- 1 designer.
- **Total : 7 personnes**, dont **6 profils de développement, Lead inclus**.
- Une responsabilité d'exploitation et un relais sont attribués au sein de l'équipe. Un service managé réduit l'administration, mais ne supprime pas le travail de supervision et de reprise.

### Base budgétaire et limites

- **Montant conservé des notes initiales** : 1 800 € par personne. Sa nature n'était pas précisée ; le calcul ci-dessous suppose un montant brut mensuel uniforme, à confirmer avant tout engagement.
- **Masse salariale brute indicative** : 7 × 1 800 € = **12 600 € / mois**, soit **151 200 € / an** à effectif constant.
- **Loyer proposé** : 1 500 € / mois pour l'open space, soit **18 000 € / an**.
- **Sous-total salaires bruts + loyer** : **14 100 € / mois**, soit **169 200 € / an**, hors charges employeur et autres dépenses.
- **Matériel** : équiper jusqu'à 7 personnes, après inventaire du matériel existant ; achat ponctuel à distinguer du fonctionnement mensuel.
- **Services à chiffrer sur les usages** : Cloud Run, PostgreSQL, sauvegardes, réseau, stockage, Auth, hébergement du front, supervision, emails et paiement.
- **Transition** : prévoir temporairement les coûts de Firebase et de la nouvelle base, ainsi que du temps de migration et de formation SQL / conteneurs.

Le montant uniforme de 1 800 € et sa baisse par rapport au scénario à six mois sont des hypothèses héritées du dossier, pas une grille de rémunération recommandée. Julie doit confirmer la nature des montants et une grille par rôle ; les charges employeur doivent ensuite être calculées avec les paramètres réels.

### Conditions de déclenchement des migrations et renforts

- **Migration métier vers PostgreSQL** : la déclencher par domaine après validation du besoin relationnel ou géographique, du schéma, de la reprise des données et du coût. Un seul système reste autorisé à écrire pour le domaine basculé.
- **Renfort de capacité** : lorsque les tests ×10 ne respectent pas les objectifs proposés dans l'ADR-0003, identifier le goulot puis ajuster cache, requêtes, connexions, instances ou capacité SQL. Le nombre d'utilisateurs seul ne dimensionne pas l'infrastructure.
- **Worker de notifications** : isoler le traitement si les envois ralentissent les requêtes ou si des reprises durables sont nécessaires ; ce n'est pas obligatoirement un microservice.
- **Service de paiement autonome** : envisager l'extraction si le module nécessite une isolation d'incident ou un cycle de déploiement propre, avec un responsable, des contrats et un mécanisme de rapprochement éprouvés.
- **Recherche autonome** : envisager un service dédié si les besoins textuels ou géographiques dépassent la cible après optimisation et tests ; commencer par PostGIS dans la base commune.
- **Renfort d'exploitation** : dégager du temps ou recruter si l'équipe ne peut plus assurer surveillance, restauration et gestion des incidents tout en livrant le produit.

Ces conditions sont des critères de planification. Aucune extraction n'est déclarée réalisée dans ce dépôt.

## 3. À 3 ans — services autonomes lorsque nécessaires

### Architecture cible

- Conserver Next.js pour l'expérience utilisateur et les pages publiques.
- Exposer les API par un point d'entrée commun ; ajouter une gateway dédiée si le nombre de services et leurs règles d'accès le justifient.
- Extraire en priorité les modules dont les besoins de charge, de disponibilité ou de livraison diffèrent réellement : par exemple Notifications, Recherche ou Paiement.
- Donner à chaque service extrait la responsabilité de ses données ; échanger par API ou événements documentés, sans accès direct aux tables d'un autre service.
- Prévoir rejouabilité, idempotence, suivi des événements et rapprochement métier pour les opérations qui traversent plusieurs services.
- Continuer à utiliser des conteneurs managés tant qu'ils répondent aux besoins. **Kubernetes reste une option**, après démonstration d'une limite du managé, comparaison du coût complet et disponibilité d'une équipe d'exploitation compétente.
- Conserver les modules qui n'ont pas besoin d'autonomie dans le monolithe modulaire.

Les ports et adaptateurs, les frontières de données, les contrats et les tests préparés à un an limitent la reprise du métier. L'extraction demande tout de même du travail sur le réseau, les transactions distribuées, les déploiements et l'observabilité.

### Équipe envisagée

- 12 développeurs répartis par domaine.
- 1 Lead Developer et 1 Lead Tech pour l'accompagnement et la cohérence technique.
- 2 designers.
- 1 Product Owner, avec un rôle de coordination du support.
- 1 Scrum Master.
- 1 testeur.
- **Total : 19 personnes**, dont **14 profils de développement et de direction technique**.
- La responsabilité plateforme doit être attribuée et financée dans cette organisation ou faire l'objet d'un recrutement supplémentaire explicitement budgété avant Kubernetes.

### Base budgétaire et limites

- **Montant hérité** : 1 800 € par personne, supposé brut mensuel pour rester cohérent avec le calcul à un an ; même réserve sur la nature du montant et la grille par rôle.
- **Masse salariale brute indicative** : 19 × 1 800 € = **34 200 € / mois**, soit **410 400 € / an** à effectif constant.
- **Loyer hérité** : 700 € / mois, soit **8 400 € / an**. Ce montant, inférieur à celui prévu pour 7 personnes, nécessite une justification (locaux différents, télétravail ou autre hypothèse immobilière).
- **Sous-total salaires bruts + loyer** : **34 900 € / mois**, soit **418 800 € / an**, hors charges employeur et autres dépenses.
- **Matériel** : postes pour les 19 personnes selon l'existant, renouvellement et périphériques sur demande.
- **Services** : budget fondé sur les usages réels et les exigences de disponibilité ; ajouter l'observabilité distribuée et le coût d'exploitation des services extraits.

L'effectif annoncé ne garantit ni un budget suffisant ni la nécessité d'une architecture microservices. Les hypothèses de rémunération et de locaux doivent être confirmées indépendamment de la décision technique.

## 4. Méthode commune de chiffrage et de validation

Le dossier ne fournit ni devis, ni trafic absolu, ni paramètres de paie. Les sous-totaux ci-dessus sont calculables à partir des hypothèses initiales ; ils ne sont pas présentés comme des budgets complets.

- **Coût employeur** : salaires bruts par rôle + cotisations et autres coûts employeur calculés avec les contrats réels.
- **Fonctionnement mensuel** : coût employeur + loyer + hébergement + stockage / réseau + outils + prestations + frais de paiement.
- **Paiement** : estimer les frais selon le nombre de transactions, leur montant, les pays, moyens de paiement, remboursements et conditions contractuelles du prestataire.
- **Investissement et transition** : matériel, formation, accompagnement, migration et coexistence temporaire des systèmes, chiffrés séparément.
- **Scénarios de charge** : comparer le mois nominal et un mois avec pics ×10 de durée définie. Un débit multiplié par dix ne signifie pas automatiquement une facture mensuelle multipliée par dix.
- **Réserve** : prévoir une marge pour incidents et dépassements, dont le montant est arbitré après chiffrage des postes précédents.

Julie confirme les hypothèses économiques ; Émilie chiffre la capacité et l'exploitation ; Timothé estime le travail de migration ; Vic vérifie les exigences de sécurité et de conservation. Le passage au statut validé nécessite cette relecture et la confirmation des moyens.
