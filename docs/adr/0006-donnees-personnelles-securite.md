# ADR-0006 : Données personnelles, sécurité et conformité (RGPD)

- **Produit** : Looply
- **Type** : Applicatif
- **Statut** : À valider
- **Date du statut** : 2026-12-12
- **Auteurs** : Vic (Sécurité / Conformité), Timothé (Tech Lead)

## 1. Contexte

Looply traite des profils, des annonces illustrées, une localisation de recherche, des échanges privés et des références de commandes et de paiements. Leur combinaison peut révéler l'identité, les habitudes et le lieu de vie d'un utilisateur.

- **Situation déclarée à 6 mois** : Next.js et Firebase, avec deux développeurs et un designer. Le dépôt ne contient pas de code permettant d'auditer les protections déjà déployées.
- **À 1 an** : backend modulaire NestJS, données métier dans PostgreSQL et déploiement managé ; Firebase Auth et Storage peuvent être conservés. Les contrôles doivent rester cohérents pendant la transition.
- **À 3 ans** : certains modules peuvent devenir des services distincts ; les droits, la traçabilité et les demandes de suppression devront s'appliquer à toutes leurs copies.
- **Contraintes** : pics de trafic ×10, ressources limitées, paiement délégué et recherche de proximité sans publication d'une adresse précise.

Looply doit qualifier son rôle pour chaque traitement et celui de ses prestataires. Le recours à un fournisseur ne supprime pas ses responsabilités ; les traitements réalisés pour son compte nécessitent un encadrement contractuel adapté. Le PSP peut également agir comme responsable distinct pour certaines de ses obligations propres. [Source : CNIL, identification des rôles](https://www.cnil.fr/fr/rgpd-comment-bien-identifier-son-role).

## 2. Parties prenantes

- **Vic — Sécurité / Conformité** : tient le registre des traitements, examine les risques, les bases légales, les contrats et la procédure d'incident.
- **Timothé — Tech Lead** : fait appliquer les autorisations dans les cas d'usage et organise les tests d'accès et de suppression.
- **Émilie — Architecture / Infra** : gère les identités techniques, les secrets, les sauvegardes, les journaux et la séparation des environnements.
- **Julie — Produit / Business** : justifie les données demandées, définit les parcours d'information et d'exercice des droits, et arbitre les besoins de conservation.
- **Développeurs et support** : utilisent seulement les accès nécessaires à leur mission ; toute consultation sensible doit être justifiée.
- **Utilisateurs** : doivent comprendre quelles données sont publiques, contrôler leur profil et pouvoir exercer leurs droits.

## 3. Énoncé du problème

Comment protéger les données pendant l'évolution de la stack et rendre les obligations de Looply opérationnelles, avec une politique suffisamment simple pour être maintenue par six développeurs ?

## 4. Facteurs de décision

- **Scalabilité** : conserver les mêmes contrôles lors des pics, tout en limitant les abus et la collecte excessive dans les journaux.
- **Fiabilité** : restaurer le service sans réintroduire des données effacées ni perdre l'historique utile des commandes.
- **Sécurité** : limiter les accès, séparer données publiques et privées et prévenir les accès au compte d'un autre utilisateur.
- **Évolution métier** : ajouter de nouveaux parcours sans réutiliser les données pour une finalité incompatible ou non documentée.
- **Maintenabilité** : centraliser les règles communes, les décliner par ressource et automatiser les vérifications reproductibles.
- **Coût** : utiliser les protections managées existantes, en réservant du temps aux contrôles applicatifs et aux procédures humaines.

## 5. Options envisagées

### Option 1 — S'appuyer principalement sur Firebase Auth et les règles Firebase

- **Description** : conserver les protections de la stack actuelle et limiter le travail spécifique aux règles d'accès des services Firebase.
- **Avantages** : faible effort initial, authentification déjà intégrable et contrôle des accès directs des clients.
- **Limites** : ne couvre pas à elle seule les finalités, la conservation, les droits et les accès de l'API future. Les bibliothèques serveur et le SDK Admin contournent les règles Firestore ; leurs accès reposent sur IAM et exigent des autorisations applicatives. [Documentation Firebase](https://firebase.google.com/docs/firestore/security/rules-structure).
- **Conclusion** : socle utile pendant la transition, insuffisant comme politique globale.

### Option 2 — Défense en profondeur et gouvernance des données

- **Description** : associer authentification managée, autorisations métier, minimisation, protection des environnements et procédures de traitement des données.
- **Avantages** : couvre toute la chaîne et reste applicable à PostgreSQL puis aux services extraits ; responsabilités plus lisibles et contrôles vérifiables.
- **Limites** : demande du temps de développement, des revues régulières et une coordination entre produit, sécurité et exploitation.
- **Conclusion** : option retenue, proportionnée aux données et à la trajectoire du projet.

### Option 3 — Délégation maximale à des prestataires

- **Description** : externaliser authentification, paiement et autant de fonctions sensibles que possible.
- **Avantages** : moins de données sensibles détenues directement et moins de composants de sécurité à construire.
- **Limites** : multiplication des contrats, dépendances et copies de données ; Looply reste responsable de ses autorisations, de ses choix de collecte et de la coordination des droits.
- **Conclusion** : complément utile de l'option 2 pour le paiement et l'authentification, pas une solution suffisante seule.

## 6. Décision prise et impacts

**Option retenue pour validation : option 2**, en conservant des services managés pour l'authentification et en déléguant le paiement selon l'[ADR-0002](0002-service-paiement.md). Les mesures ci-dessous sont des exigences de la cible, pas le résultat d'un audit de l'existant.

### Collecte, information et accès

- **Données minimales** : séparer le profil public des données de contact privées. Ne pas collecter date de naissance, adresse complète ou pièce d'identité sans besoin explicite ; les justificatifs du PSP restent chez celui-ci.
- **Localisation** : utiliser le point approximatif et les règles d'affichage de l'[ADR-0004](0004-geolocalisation.md). L'adresse précise n'est pas incluse dans l'index de recherche, les réponses publiques ou les journaux. Retirer les métadonnées de localisation des images publiées.
- **Registre et information** : documenter, par finalité, données, destinataires, base légale, durée et responsable. Le parcours de compte et de vente est analysé au regard de l'exécution du contrat ; la prévention de la fraude nécessite sa propre justification. Les usages facultatifs reposant sur le consentement disposent d'un refus et d'un retrait effectifs.
- **Autorisations serveur** : vérifier le jeton ou la session, puis le rôle et la relation à la ressource à chaque lecture ou modification sensible. Un utilisateur authentifié n'a pas accès aux commandes ou messages d'un autre utilisateur. Aucun identifiant de propriétaire fourni par le client ne fait autorité.
- **Firebase et PostgreSQL** : tester les règles Firestore/Storage pour les accès directs encore autorisés ; refuser les écritures clientes sur commandes et paiements. Les accès privilégiés du backend utilisent des comptes techniques limités et des contrôles métier. PostgreSQL n'est pas accessible depuis le navigateur.
- **Administration** : comptes nominatifs, authentification multifacteur, droits minimaux et accès support ponctuels tracés. Retirer les accès lors d'un départ ou d'un changement de rôle.

### Conservation et exercice des droits

Les durées ci-dessous constituent une **politique de travail proposée pour Looply**, à justifier par finalité avant mise en production ; elles ne sont pas présentées comme des durées légales générales. La CNIL distingue la conservation active, l'archivage intermédiaire justifié et la suppression. [Guide CNIL sur les durées de conservation](https://www.cnil.fr/sites/cnil/files/atoms/files/guide_durees_de_conservation.pdf).

- **Profil et contact** : maintien tant que le compte est utilisé ; revue après 24 mois d'inactivité, avertissement de l'utilisateur puis clôture si aucun besoin de conservation ne subsiste. Une demande de suppression déclenche la fermeture et la purge des données non nécessaires.
- **Annonces, photos et localisation de publication** : retrait public immédiat lors d'une suppression ou clôture ; purge proposée sous 30 jours des copies actives devenues inutiles. Une preuve liée à une transaction reste dans un espace restreint, avec sa propre durée justifiée.
- **Messagerie** : proposition de purge 12 mois après clôture de la conversation ou de la transaction associée. En cas de litige, isoler uniquement les échanges nécessaires jusqu'à sa résolution et à l'expiration de la durée probatoire applicable.
- **Commandes et références de paiement** : conserver en base active jusqu'au règlement de la vente et des incidents ; archiver seulement les éléments nécessaires aux obligations comptables, fiscales ou à la défense d'un droit. Vic et Julie doivent faire établir le calendrier applicable au statut et aux documents de Looply avant activation du paiement ; aucune durée unique n'est déduite du RGPD.
- **Journaux** : objectif initial de 30 jours pour les traces techniques et de 6 mois pour les accès administratifs et événements de sécurité, avec accès restreint et révision selon les besoins d'investigation. Exclure messages, cartes, jetons et coordonnées exactes.
- **Sauvegardes** : fenêtre de conservation proposée de 30 jours, chiffrée et à accès restreint. Leur rotation et la procédure de restauration doivent respecter les suppressions demandées ; elles ne servent pas à reconstituer des profils effacés.

Prévoir un parcours d'accès, de rectification, de portabilité lorsque applicable et d'effacement, avec vérification d'identité proportionnée. L'effacement doit parcourir Firebase, PostgreSQL, le stockage, les index et caches ainsi que les prestataires concernés. Un registre minimal des suppressions permet de les réappliquer avant de rouvrir une sauvegarde restaurée ; il est lui-même limité et protégé. Les exceptions à l'effacement doivent être motivées et expliquées à la personne.

### Protection et exploitation

- **Environnements et secrets** : séparer développement, test et production ; utiliser des données fictives hors production. Stocker les secrets dans le gestionnaire du cloud, limiter les identités techniques et organiser leur rotation ; aucun secret dans le dépôt ou le navigateur.
- **Chiffrement et exposition** : HTTPS pour les échanges, chiffrement au repos des services et sauvegardes selon leur configuration, accès réseau à la base limité au backend. Le chiffrement ne remplace pas le contrôle d'accès.
- **Prévention des abus** : limiter les tentatives de connexion, les requêtes de recherche, la création d'annonces et les uploads. Vérifier format, taille et type des fichiers, ainsi que les dépendances et les entrées applicatives.
- **Contrôles prévus** : tests d'accès entre deux comptes distincts, tests des rôles support, vérification des règles Firebase, simulation d'effacement complet et exercice de restauration. Refaire ces contrôles après une évolution du modèle d'accès.
- **Sauvegarde et reprise** : Émilie définit la fréquence et les objectifs de perte de données et de délai de reprise avec les besoins de l'[ADR-0003](0003-infrastructure-kubernetes.md). Un exercice de restauration trimestriel est proposé ; il mesure la reprise et vérifie la réapplication des suppressions.
- **Prestataires** : inventorier sous-traitants, lieux de traitement et accès depuis l'étranger ; choisir des régions européennes lorsque disponibles et vérifier les transferts éventuels, y compris support et services globaux. Une région européenne seule ne démontre pas la conformité de tous les traitements. [CNIL : transferts hors UE](https://www.cnil.fr/fr/responsables-de-traitement-comment-identifier-et-traiter-des-transferts-de-donnees-hors-ue).
- **Nouveaux usages** : réexaminer les risques avant une géolocalisation plus précise, du profilage ou une extraction de service ; évaluer la nécessité d'une analyse d'impact lorsque le traitement peut engendrer un risque élevé.

### Gestion des incidents

Émilie coordonne l'endiguement technique, Timothé le correctif et Vic la qualification de l'incident ; Julie prépare l'information des utilisateurs avec les éléments vérifiés. Conserver une chronologie, limiter les accès compromis et préserver les preuves nécessaires.

Toute violation de données personnelles est documentée. Si elle présente un risque pour les droits et libertés, notifier la CNIL dans les meilleurs délais et, si possible, sous 72 heures après en avoir pris connaissance ; expliquer un éventuel retard. En cas de risque élevé, informer également les personnes concernées selon les conditions applicables. [Source : CNIL, notification des violations](https://www.cnil.fr/fr/services-en-ligne/notifier-une-violation-de-donnees-personnelles).

### Impacts et réexamen

- **Positifs** : moins de données exposées, contrôles cohérents entre les stacks, droits plus faciles à exercer et responsabilités explicites.
- **Négatifs / risques** : charge de maintenance des règles, procédures et contrats ; transition Firebase/PostgreSQL susceptible de créer des copies oubliées ; compromis entre conservation probatoire et minimisation.
- **Équipe / budget** : réserver du temps à la revue des droits, aux exercices de reprise et à la gestion des demandes. Un service managé réduit l'exploitation technique, sans supprimer ces tâches.
- **Réexamen** : à chaque nouvelle finalité ou catégorie de données, changement de prestataire ou pays, incident significatif, échec de restauration ou retard récurrent de suppression ; une revue des accès et de la politique est proposée chaque trimestre.

### Impacts

- [ADR-0001 — Stack technique](0001-stack-technique.md)
- [ADR-0002 — Paiement](0002-service-paiement.md)
- [ADR-0003 — Infrastructure](0003-infrastructure-kubernetes.md)
- [ADR-0004 — Géolocalisation](0004-geolocalisation.md)
- [ADR-0005 — Architecture hexagonale](0005-architecture-hexagonale.md)
- [Architecture cible](../Architecture-cible.md)

Sources officielles consultées le 12 décembre 2026. La validation de cet ADR ne constitue pas une attestation de conformité.
