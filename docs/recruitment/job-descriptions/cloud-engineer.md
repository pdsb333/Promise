# Ingénieur·e Cloud

## Contexte

Un litige entre particuliers peut survenir des années après la signature : la prescription court 5 ans à compter du jour où l'on a connu les faits, dans la limite de 20 ans. Le jour où un utilisateur en a besoin, son contrat et son dossier de preuve doivent être disponibles, intacts et vérifiables. Promise est hébergé en France ; une offre qualifiée SecNumCloud est envisagée.

## Mission

Gérer l'infrastructure cloud de Promise : point d'entrée de l'application, autorisations d'accès, ressources et leur optimisation, en collaboration avec les développeurs pour garantir la disponibilité et la bonne configuration des services.

## Responsabilités

* Mettre en place et configurer le **reverse proxy**, point d'entrée unique de l'application : routage vers les services (web, API, chatbot), terminaison TLS et gestion des certificats, en-têtes de sécurité, limitation de débit, répartition de charge.
* Gérer les **autorisations d'accès** à l'infrastructure : identités, rôles, droits minimaux, comptes de service, accès des développeurs à chaque environnement, cloisonnement entre production et préproduction.
* Gérer les **ressources** : calcul, bases de données et stockage managés, dimensionnement, quotas, mise à l'échelle selon la charge.
* **Optimiser** les performances et les coûts d'hébergement (budget de départ : environ 1 700 € HT par an pour l'hébergement et l'abonnement de signature).
* Travailler avec les développeurs sur la **disponibilité** : objectifs de disponibilité par service, redondance, vérifications de santé, comportement en cas de panne d'un prestataire tiers.
* Travailler avec les développeurs sur la **configuration** des services : paramètres par environnement, secrets (coffre-fort, rotation, avec l'ingénieur·e cybersécurité), limites de ressources.
* Décrire l'infrastructure **en code** (*Infrastructure as Code*), versionnée et relue comme le code applicatif.
* Assurer les **sauvegardes** et l'**archivage long** des contrats et des dossiers de preuve : sauvegardes chiffrées et testées, stockage immuable (WORM), plan de reprise d'activité.
* Exposer les **métriques et les journaux** de l'infrastructure vers la plateforme de centralisation gérée par l'ingénieur·e data.

## Compétences demandées

* Bases du cloud : services de calcul, de stockage et de bases de données managés.
* Fonctionnement d'HTTP et d'HTTPS : requêtes, en-têtes, certificats.
* Notions de gestion des identités et des accès (comptes, rôles, droits).
* Bases d'un langage de script pour automatiser des tâches.

## Compétences à acquérir durant le projet

* Configuration d'un reverse proxy : routage, terminaison TLS, répartition de charge, limitation de débit.
* Gestion fine des autorisations : droits minimaux, rôles, cloisonnement des environnements.
* Dimensionnement et mise à l'échelle des ressources.
* Optimisation des performances et des coûts.
* *Infrastructure as Code*.
* Sauvegarde, reprise d'activité et stockage immuable.

## Atouts

* Expérience d'un hébergeur cloud français, et connaissance du référentiel SecNumCloud.
* Expérience de l'archivage électronique à valeur probante (NF Z42-013, PDF/A).
* Sensibilité FinOps.

## Profil

* Vous cherchez la ressource juste : ni sous-dimensionnée le jour où l'application est utilisée, ni payée pour rien le reste du temps.
* Un accès qui n'est plus utile est un accès que vous retirez.
* Vous travaillez au quotidien avec les développeurs, l'ingénieur·e DevOps, l'ingénieur·e cybersécurité et l'ingénieur·e data.
