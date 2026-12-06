# Développeur·se mobile

## Contexte

Promise permet à deux particuliers de rédiger, signer et conserver un contrat en quelques minutes. Notre premier public a entre 18 et 25 ans et règle tout depuis son téléphone : l'accord se conclut à l'oral ou par messages, au moment où l'on se voit. L'application mobile doit permettre de formaliser cet accord sur place, aussi vite qu'un virement.

## Mission

Développer les applications iOS et Android de Promise, du questionnaire guidé jusqu'à la signature et à la consultation du dossier de preuve, en lien avec l'équipe front-end et UX et le back-end.

## Responsabilités

* Développer le **questionnaire guidé** des 6 types de contrat, avec sauvegarde du brouillon et reprise sur un autre appareil (web ou mobile).
* Développer la **mention manuscrite électronique** de la reconnaissance de dette : le débiteur trace au doigt ou au stylet « Bon pour la somme de … » en chiffres et en lettres (art. 1174 et 1376 du Code civil). Capter le tracé, l'horodatage et les informations qui prouvent que la saisie vient de l'appareil et du compte du débiteur.
* Réaliser le **parcours de signature** : code à usage unique par SMS ou e-mail (lecture automatique du code quand le système le permet), signature avancée, et pour l'offre Certifié, intégration du parcours du prestataire de vérification d'identité et de signature qualifiée.
* Gérer l'**invitation de l'autre partie** : liens profonds qui ouvrent le bon contrat dans l'application ou, à défaut, sur le web.
* Envoyer des **notifications push** : invitation, signature de l'autre partie, fin de la durée de conservation choisie.
* Intégrer le **paiement** des offres Renforcé et Certifié, dans le respect des règles des stores.
* Afficher les **explications pédagogiques** et les **avertissements** aux quatre moments clés (accueil, génération, paiement, signature), ainsi que l'interface du chatbot.
* Sécuriser l'application : stockage des jetons dans l'espace sécurisé du système, déverrouillage biométrique local, aucun contrat stocké en clair sur l'appareil, protection contre les captures sur les écrans sensibles si nécessaire.
* Garantir l'**accessibilité** (lecteurs d'écran, tailles de police dynamiques).
* Publier sur les stores d'applications, et suivre les plantages et les performances.

## Compétences demandées

* Pratique du développement mobile, en multiplateforme ou en natif.
* Consommation d'API REST, gestion des erreurs et des reprises.

## Compétences à acquérir durant le projet

* Gestion de formulaires longs à étapes et de l'état hors ligne.
* Sécurité mobile : stockage sécurisé, épinglage de certificats, OWASP MASVS.
* Processus de publication sur les stores et respect de leurs règles.
* Tests automatisés sur mobile.
* Notions de **legal design** : afficher les mentions juridiques et les avertissements sans en changer le sens ni les rendre illisibles sur un petit écran.

## Atouts

* Expérience de la capture de tracé ou de signature à l'écran.
* Intégration d'un SDK de signature électronique, de vérification d'identité ou de paiement.
* Connaissance du portefeuille européen d'identité numérique (eIDAS 2) ou des solutions d'identité numérique de l'État.
* Application déjà publiée sur un store d'applications.

## Profil

* Vous pensez d'abord au cas réel : deux personnes, un téléphone, une mauvaise connexion, deux minutes.
* Vous partagez composants et règles métier avec le front-end web plutôt que de les dupliquer.
* Vous acceptez qu'une formulation juridique validée ne se modifie pas pour des raisons de mise en page.
