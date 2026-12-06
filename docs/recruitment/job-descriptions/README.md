# Fiches de poste : Promise

Promise rend un contrat entre particuliers aussi simple qu'un virement : un questionnaire guidé pour 6 cas d'usage (reconnaissance de dette, prêt d'argent, vente d'un objet ou d'un véhicule, colocation, prestation entre particuliers, prêt de matériel), des clauses expliquées, une signature électronique adaptée au montant, la conservation du contrat et un dossier de preuve.

Trois offres, dont le niveau de signature suit le montant en jeu :

| Offre | Montant | Signature | Prix |
| :---- | :---- | :---- | :---- |
| Essentiel | Moins de 1 500 € | Simple, code par SMS ou e-mail | Gratuit |
| Renforcé | De 1 500 à 5 000 € | Avancée | 14,90 € TTC |
| Certifié | Plus de 5 000 € | Qualifiée (eIDAS), via un prestataire qualifié | 49 € TTC |

Le contexte complet est dans [framing.md](../../ideation/framing.md) et [feasibility.md](../../ideation/feasibility.md).

## Postes ouverts

| Poste | Fiche | Mission principale |
| :---- | :---- | :---- |
| Développeur·se front-end et UI/UX designer | [frontend-ux.md](frontend-ux.md) | Parcours web simple et pédagogique (legal design), questionnaire, signature, mention manuscrite tracée au doigt |
| Développeur·se mobile | [mobile.md](mobile.md) | Applications iOS et Android : signature sur place, notifications, liens d'invitation |
| Développeur·se back-end | [backend.md](backend.md) | API, génération des contrats, intégration des prestataires de signature, dossier de preuve |
| Ingénieur·e IA | [ai-engineer.md](ai-engineer.md) | Chatbot pédagogique fiable, qui n'hallucine pas et ne donne pas de conseil juridique |
| Ingénieur·e DevOps | [devops.md](devops.md) | Chaîne de livraison et publication des versions avec les développeurs |
| Ingénieur·e Cloud | [cloud-engineer.md](cloud-engineer.md) | Reverse proxy, autorisations d'accès, gestion et optimisation des ressources, disponibilité |
| Ingénieur·e data | [data-engineer.md](data-engineer.md) | Centralisation des journaux, guide de journalisation pour les développeurs, supervision, détection d'intrusion |
| Ingénieur·e cybersécurité et conformité RGPD | [cybersecurity.md](cybersecurity.md) | Sécurité applicative, protection des données, conformité RGPD |

## Ce qui vaut pour tous les postes

* **La preuve avant tout :** chaque contrat doit pouvoir établir qui a signé, ce qui a été signé, quand, et rester disponible des années plus tard (prescription de 5 ans, dans la limite de 20 ans).
* **Information juridique, jamais conseil :** Promise remplit des modèles validés par un avocat à partir des choix de l'utilisateur ; il n'analyse pas sa situation (loi du 31 décembre 1971, art. 54). Chaque poste contribue à tenir cette limite.
* **Données hébergées dans l'UE**, chez un hébergeur français (offre qualifiée SecNumCloud envisagée).
* **Public grand public**, en priorité les 18-25 ans au lancement : la simplicité et l'accessibilité ne sont pas négociables.
