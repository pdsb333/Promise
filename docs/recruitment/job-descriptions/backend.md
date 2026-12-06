# Développeur·se back-end

## Contexte

La valeur de Promise tient à la preuve qu'il produit : un contrat dont on peut établir l'auteur, l'intégrité, la date et qui reste disponible pendant des années. Le back-end porte cette promesse : génération des contrats, orchestration des signatures, journal d'événements et dossier de preuve.

## Mission

Concevoir et développer l'API et les services de Promise, en intégrant les prestataires de confiance (signature, horodatage, vérification d'identité, SMS, paiement) et en garantissant l'intégrité des preuves.

## Responsabilités

* Concevoir le **modèle de données** : utilisateurs, contrats, parties, versions, signatures, paiements, durées de conservation.
* Développer la **génération des contrats** à partir de modèles à champs variables (sans IA en V1), avec gestion des versions des modèles validés par l'avocat.
* Implémenter la **signature simple** en interne (code à usage unique par SMS ou e-mail) pour l'offre Essentiel.
* Intégrer les **prestataires de signature avancée et qualifiée** (QTSP), l'**horodatage qualifié** et la **vérification d'identité** (PVID) pour l'offre Certifié, derrière une couche d'abstraction qui permet de changer de prestataire.
* Construire le **dossier de preuve** : empreinte cryptographique du document, journal d'événements horodaté et non modifiable, certificats de signature, preuve de l'origine de la mention manuscrite.
* Gérer les **règles métier** : niveau de signature selon le montant, seuils paramétrables (1 500 € et 5 000 € fixés par décret, donc révisables), verrouillage d'un contrat après 6 mois, information sur la déclaration n° 2062 dès 5 000 €.
* Mettre en œuvre les **droits RGPD** : export des données, demande d'effacement avec prévenance de l'autre partie et délai pour télécharger un duplicata, durée de conservation choisie et renouvelable.
* Intégrer le **paiement** et les **notifications** (e-mail, SMS).
* Écrire des tests automatisés et documenter l'API.

## Compétences demandées

* Pratique d'un langage et d'un framework back-end.
* Bases de données relationnelles : modélisation, transactions, migrations.
* Conception d'API REST : authentification, validation des entrées.
* Tests automatisés et intégration continue.

## Compétences à acquérir durant le projet

* Sécurisation avancée d'une API : autorisation fine (une partie n'accède qu'à ses contrats), limitation de débit.
* Intégration d'API tierces : webhooks, reprises sur erreur, idempotence.
* Notions de cryptographie appliquée : hachage, signatures, gestion des secrets.

## Atouts

* Connaissance du règlement eIDAS et des niveaux de signature électronique.
* Expérience d'un prestataire de signature électronique ou de paiement.
* Expérience de la génération de PDF (PDF/A pour l'archivage).
* Expérience de systèmes à journal d'événements (*event sourcing*, journaux en ajout seul).

## Profil

* Rigoureux·se : une erreur dans le dossier de preuve peut coûter un litige à un utilisateur.
* Vous pensez à la maintenance : les contrats signés aujourd'hui devront encore être vérifiables dans dix ans.
* Vous travaillez avec l'ingénieur·e cybersécurité, l'ingénieur·e DevOps et l'ingénieur·e cloud.
