# Ingénieur·e IA : chatbot pédagogique

## Contexte

Les particuliers ne savent pas ce qui les protège dans un contrat. Ils demandent conseil à leurs amis, à Internet ou déjà à une IA. Promise veut intégrer un chatbot qui réponde à leurs questions générales (« à quoi sert cette clause ? », « quelles pièces joindre à une vente de véhicule ? ») de façon **fiable**.

Deux contraintes structurent le poste :

* **Pas d'hallucination.** Une réponse fausse sur une règle de droit fait perdre la confiance, et elle peut faire perdre un litige à l'utilisateur.
* **Pas de conseil juridique.** La consultation juridique est réservée aux professions réglementées (loi du 31 décembre 1971, art. 54). L'IA apporte des éléments de réflexion généraux (pièces utiles, points à vérifier, questions à se poser), sans jamais analyser la situation de l'utilisateur ni décider à sa place.

## Mission

Concevoir, intégrer et évaluer un assistant conversationnel ancré dans une base de connaissances validée par un avocat, qui cite ses sources, refuse ce qui sort de son périmètre et oriente vers un professionnel quand il le faut.

## Responsabilités

* Construire le **pipeline de génération augmentée par récupération (RAG)** : découpage et indexation des contenus validés (explications des clauses, fiches pédagogiques, textes de loi cités), recherche, reclassement.
* **Ancrer chaque réponse** dans les sources récupérées et les **citer** ; répondre « je ne sais pas » quand aucune source ne couvre la question.
* Mettre en place les **garde-fous** : détection des demandes de conseil personnalisé (« dans mon cas, est-ce que… »), des cas hors périmètre (succession, couple, fiscalité, litige en cours) et redirection vers un professionnel du droit ; filtrage des tentatives d'injection de prompt.
* Respecter l'**AI Act** (règlement (UE) 2024/1689, art. 50) : l'utilisateur sait qu'il échange avec une IA, chaque contenu généré est signalé, avec le double rappel de vérifier l'information et de consulter un professionnel.
* Bâtir un **jeu d'évaluation** (questions réelles, questions pièges, demandes de conseil déguisées) et mesurer en continu la fidélité aux sources, le taux de refus justifié et le taux d'hallucination ; faire relire les cas limites par le juriste.
* Choisir le **modèle et l'hébergement** en tenant compte du RGPD : données traitées dans l'UE, pas de réutilisation des conversations pour l'entraînement, minimisation des données envoyées au modèle.
* Surveiller le système en production : journalisation, signalements des utilisateurs, coûts par conversation.

## Compétences demandées

* Première expérience d'intégration d'un LLM via l'API d'un fournisseur de modèles, y compris dans un projet scolaire ou personnel.
* Bases de l'ingénierie de prompts.
* Pratique d'un langage de programmation courant en IA, et bonnes pratiques de développement (tests, versionnage).

## Compétences à acquérir durant le projet

* RAG : embeddings, bases de données vectorielles, stratégies de découpage, recherche hybride.
* Sorties structurées et appels d'outils, versionnage des prompts.
* **Évaluation de LLM** : jeux de test, métriques de fidélité et de pertinence, LLM-juge, tests de non-régression.
* Risques propres aux LLM : hallucinations, injection de prompt, fuite de données (OWASP Top 10 pour les applications LLM).
* Notions de **legal design** : formuler une réponse, un refus ou un avertissement de façon claire, sans glisser vers le conseil juridique.

## Atouts

* Expérience d'un assistant dans un domaine réglementé (juridique, santé, finance).
* Connaissance de l'AI Act et des recommandations de la CNIL sur l'IA.
* Notions de droit des contrats français.

## Profil

* Vous préférez un assistant qui refuse de répondre à un assistant qui invente.
* Vous mesurez avant d'affirmer : chaque amélioration se prouve sur le jeu d'évaluation.
* Vous travaillez avec le juriste, l'équipe front-end et UX (formulation des refus et des avertissements) et l'ingénieur·e cybersécurité et l'ingénieur·e data (journaux du chatbot).
