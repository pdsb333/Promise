# Ingénieur·e data : journaux, supervision et détection d'intrusion

## Contexte

Promise repose sur une chaîne de services et de prestataires (signature, horodatage, vérification d'identité, SMS, paiement, modèle d'IA). Une panne, même brève, peut bloquer une signature au moment où deux personnes sont face à face. Une intrusion peut exposer des données personnelles et ruiner la valeur de preuve du service. Pour réagir vite, il faut voir ce qui se passe : tous les journaux de l'application et de l'infrastructure doivent être réunis, lisibles et exploitables.

## Mission

Centraliser les journaux de Promise pour suivre le bon fonctionnement de l'application et détecter au plus tôt les comportements suspects, en particulier les tentatives d'intrusion.

## Responsabilités

* Définir avec les développeurs un **format de journal commun** (structuré, horodaté, avec un identifiant de corrélation des requêtes) pour le front-end, le mobile, le back-end, le chatbot et l'infrastructure.
* **Guider les développeurs dans l'émission des journaux** : quoi journaliser, à quel niveau de gravité, quelles données exclure ; rédiger un guide de journalisation, accompagner sa mise en place dans chaque service et vérifier son application lors des revues de code.
* Construire la **chaîne de collecte** : envoi, transport, normalisation et stockage indexé des journaux, avec l'ingénieur·e cloud.
* Construire les **tableaux de bord de fonctionnement** : taux d'erreur, temps de réponse, parcours de signature abandonnés, disponibilité des prestataires tiers, coût des conversations du chatbot.
* Mettre en place les **alertes** sur les seuils et les anomalies, en limitant les fausses alertes.
* Écrire les **règles de détection** avec l'ingénieur·e cybersécurité : tentatives de connexion répétées, saisies de codes à usage unique en rafale, accès d'un compte aux contrats d'un tiers, requêtes anormales sur l'API, tentatives d'injection de prompt sur le chatbot.
* Corréler les événements pour **reconstituer un incident** et fournir les éléments nécessaires à la notification à la CNIL sous 72 heures.
* Garantir l'**intégrité des journaux** (ajout seul, protection contre la modification) et leur conservation selon une durée définie.
* Appliquer le **RGPD aux journaux** : aucune donnée sensible en clair (codes, jetons, contenu des contrats), pseudonymisation des identifiants, accès restreint.

## Compétences demandées

* Manipulation et analyse de données : requêtes, filtres, agrégations.
* Bases d'un langage de script pour le traitement de données.
* Lecture et compréhension de journaux applicatifs et de requêtes HTTP.
* Bases de la sécurité informatique : principales attaques web, notion d'intrusion.

## Compétences à acquérir durant le projet

* Accompagnement des développeurs : rédiger des conventions de journalisation et les faire appliquer.
* Centralisation des journaux : collecte, transport, normalisation, stockage indexé.
* Observabilité : métriques, journaux, traces, tableaux de bord, alertes.
* Détection d'intrusion : règles de détection, corrélation d'événements, principe d'un SIEM.
* Détection d'anomalies sur des séries temporelles.
* Protection des données dans les journaux : minimisation, pseudonymisation, durée de conservation.

## Atouts

* Expérience d'une plateforme de gestion des événements de sécurité (SIEM) ou d'un centre opérationnel de sécurité (SOC).
* Connaissance d'un référentiel de tactiques d'attaque.
* Notions de statistiques ou d'apprentissage automatique appliquées à la détection d'anomalies.

## Profil

* Vous aimez trouver le signal dans le bruit : une bonne alerte est une alerte sur laquelle on agit.
* Vous préférez un journal utile à un journal exhaustif : ce qui n'est pas lu ne protège personne, et ce qui est stocké en trop expose des données.
* Vous êtes pédagogue : un bon journal commence dans le code des développeurs, à vous de leur montrer comment l'écrire.
* Vous travaillez en binôme avec l'ingénieur·e cybersécurité et l'ingénieur·e cloud, et avec toutes les équipes de développement.
