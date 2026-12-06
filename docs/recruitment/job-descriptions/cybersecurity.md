# Ingénieur·e cybersécurité et conformité RGPD

## Contexte

Promise conserve des données de confiance : identité des deux parties, montants prêtés, adresses, biens vendus, et pour l'offre Certifié des données de vérification d'identité. Une fuite toucherait des particuliers dans leur vie privée et ruinerait la valeur de preuve du service. Le RGPD crée en plus une tension propre au produit : le **droit à l'effacement** d'une partie s'oppose à la **conservation de la preuve** dont l'autre partie a besoin.

## Mission

Garantir la sécurité de l'application et sa conformité au RGPD, de la conception à l'exploitation.

## Responsabilités

### Sécurité applicative

* Conduire l'**analyse de risques** et la modélisation des menaces (usurpation d'un signataire, falsification d'un contrat, accès d'une partie aux contrats d'un tiers, fraude au paiement).
* Définir les exigences de sécurité avec les développeurs : authentification et codes à usage unique, gestion des sessions, contrôle d'accès, chiffrement au repos et en transit, gestion des clés.
* Intégrer la **sécurité dans la CI/CD** avec l'ingénieur·e DevOps : analyse statique (SAST), analyse des dépendances (SCA), détection de secrets, analyse dynamique (DAST).
* Réaliser des **revues de code** et des tests d'intrusion internes, organiser l'audit externe avant le lancement.
* Sécuriser le **chatbot IA** avec l'ingénieur·e IA : injection de prompt, fuite de données, journalisation des conversations.
* Définir avec l'ingénieur·e data les **règles de détection d'intrusion** sur les journaux centralisés.
* Préparer la **gestion des incidents** : procédure, notification à la CNIL sous 72 heures, information des personnes concernées.

### Conformité RGPD

* Tenir le **registre des traitements** et vérifier la base légale de chaque traitement.
* Piloter l'**analyse d'impact (AIPD)**, obligatoire si des données biométriques sont traitées et requise dès que deux des neuf critères du CEPD sont réunis.
* Mettre en œuvre la **minimisation** : déléguer la vérification d'identité à un prestataire certifié (PVID) plutôt que de traiter nous-mêmes une photo du signataire.
* Encadrer les **sous-traitants** (hébergeur, prestataires de signature, de SMS, de paiement, fournisseur du modèle d'IA) par contrat (art. 28) et vérifier l'hébergement des données dans l'UE.
* Concevoir avec le back-end le **processus d'effacement** : prévenance de l'autre partie, délai pour télécharger un duplicata du contrat et du dossier de preuve, puis suppression.
* Rédiger avec le juriste la **politique de confidentialité**, l'information de l'autre partie dès l'invitation, et la gestion des cookies.
* Assurer une **veille** sur le RGPD, eIDAS 2, l'AI Act et les recommandations de la CNIL et de l'ANSSI.

## Compétences demandées

* Sécurité des applications web : OWASP Top 10, authentification et gestion des sessions.
* Notions de cryptographie appliquée : chiffrement, hachage.
* Connaissance des principes du RGPD : base légale, droits des personnes, minimisation.
* Capacité à expliquer un risque à des développeurs et à des non-techniciens.

## Compétences à acquérir durant le projet

* OWASP ASVS et définition d'exigences de sécurité.
* PKI et certificats.
* Outils de test de sécurité : proxy d'interception, scanner de vulnérabilités web, analyse statique du code, analyse des dépendances et des images de conteneurs.
* Mise en pratique du RGPD : registre des traitements, AIPD, encadrement des sous-traitants (art. 28).

## Atouts

* Connaissance du règlement eIDAS, des prestataires de services de confiance et du référentiel PVID de l'ANSSI.
* Connaissance de l'ISO 27001 et du référentiel SecNumCloud.
* Expérience de la sécurité des LLM (OWASP Top 10 pour les applications LLM).
* Certification en sécurité ou en protection des données (sécurité offensive, sécurité des systèmes d'information, protection des données personnelles).

## Profil

* Vous cherchez des solutions plutôt que des interdits : la sécurité ne doit pas rendre le parcours plus lourd qu'un virement.
* Vous documentez vos décisions : en cas de contrôle ou de litige, il faut pouvoir les justifier.
* Vous travaillez avec toute l'équipe, en particulier avec le back-end, l'ingénieur·e DevOps, l'ingénieur·e cloud, l'ingénieur·e data et le juriste.
