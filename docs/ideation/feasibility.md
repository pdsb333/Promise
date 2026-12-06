#  Étude de faisabilité tripartite \- Promise

## 1\. Faisabilité technique

### Ce que le problème impose

Pour produire une preuve recevable, la solution doit garantir quatre choses : **qui** a signé (identification), **quoi** (intégrité du document), **quand** (horodatage), et la **conservation** dans le temps.  
**Périmètre de la V1 :** 6 types de contrat, à savoir la reconnaissance de dette, le prêt d'argent, la vente d'un objet ou d'un véhicule, l'accord de colocation, la prestation de services entre particuliers et le prêt de matériel.

### Dépendances externes et options ouvertes

| Besoin | Options possibles | Blocages potentiels |
| :---- | :---- | :---- |
| **Signature électronique** | Décision : niveau de signature selon le montant en jeu : signature simple avec code par SMS ou e-mail sous 1 500 € (offre Essentiel), signature avancée de 1 500 à 5 000 € (offre Renforcé), signature électronique qualifiée (QES) au-delà de 5 000 € (offre Certifié). La signature qualifiée impose un prestataire de services de confiance qualifié (QTSP) inscrit sur la liste de confiance d'un État membre de l'UE, un certificat qualifié et un dispositif qualifié de création de signature (QSCD). Le choix du prestataire reste ouvert (phase 2). | Coût relevé : 9,90 € HT par signature qualifiée chez Certyneo, 10 à 15 € HT chez Universign, en plus d'un abonnement (dès 9 € HT/mois). Pour 2 signataires : 19,80 à 30 € HT par contrat en signature qualifiée, 5 € HT en signature avancée (2,50 € HT par signature chez Universign). Dépendance commerciale ; impossible à « faire soi-même ». Piste : chaque État membre doit fournir d'ici le 24 décembre 2026 un portefeuille européen d'identité numérique (règlement eIDAS 2), qui doit permettre aux particuliers de signer en qualifié gratuitement, au moins pour un usage non professionnel. En France, France Identité doit tenir ce rôle. |
| **Vérification d'identité** | Décision : les deux parties créent un compte. Offres Essentiel et Renforcé : code à usage unique par SMS ou e-mail. Offre Certifié : la signature qualifiée impose une vérification d'identité en face-à-face ou par un prestataire de vérification d'identité à distance (PVID) certifié par l'ANSSI : une photo prise par Promise ne la remplace pas. Recommandation : confier la vérification au prestataire qualifié plutôt que de traiter nous-mêmes une photo du signataire. FranceConnect reste une option, sous réserve d'éligibilité. | Plus la vérification est forte, plus le parcours est lourd et coûteux, ce qui entre en conflit avec l'objectif « pas gênant ». Si une photo sert à une comparaison faciale, le gabarit extrait est une donnée biométrique (art. 4-14 du RGPD), dont le traitement est interdit par principe sauf exception (art. 9). Tarifs publics d'une vérification non certifiée : 0,50 à 1,40 € (Ondato) ; les prestataires PVID ne publient pas leurs prix. FranceConnect exige de justifier une obligation réglementaire de vérification d'identité, une habilitation via DataPass, une qualification de l'intégration et une procédure d'accès alternative : l'éligibilité de Promise est incertaine. |
| **Horodatage et intégrité** | Horodatage qualifié eIDAS, inclus dans les packs des prestataires de signature (par exemple Universign) ; empreinte cryptographique stockée en interne | L'horodatage qualifié dépend d'un tiers certifié |
| **Génération de documents** | V1 : aucune intelligence artificielle. Modèles à champs variables alimentés par le questionnaire, pour les 6 types de contrat (reconnaissance de dette, prêt d'argent, vente d'un objet ou d'un véhicule, accord de colocation, prestation entre particuliers, prêt de matériel). V2 envisagée : une IA apporte des éléments de réflexion (pièces utiles à joindre, points à vérifier), sans décider à la place de l'utilisateur. | En V2, l'IA introduit un risque d'erreur juridique et de « conseil » déguisé, encadré par les garde-fous décrits en 2.3 ; les modèles demandent une maintenance juridique continue |
| **Hébergement et stockage** | Hébergeurs français à prix publics : OVHcloud (VPS dès 7,21 € HT/mois, instance b3-8 de l'offre qualifiée SecNumCloud à 66,67 € HT/mois) ou Scaleway (hausse de tarifs annoncée) ; service d'archivage électronique qualifié créé par eIDAS 2 | Conserver une preuve sur plusieurs années pèse sur les coûts. Décision : pas de suppression automatique ; l'utilisateur choisit la durée de conservation dans un formulaire, et cette durée est renouvelable. |
| **Notifications** | E-mail, SMS | SMS à 0,06 € HT l'unité chez OVHcloud (0,054 € HT par pack de 10 000\) ; risque que l'invitation soit prise pour du spam ou de l'hameçonnage |

### Principales difficultés techniques

1. **Dépendance au prestataire de signature** : c'est le cœur de la valeur de preuve, et c'est délégué à un tiers.  
2. **Arbitrage entre simplicité et force probante** : chaque niveau de sécurité ajoute de la friction au parcours.  
3. **Conservation longue** : un litige peut survenir des années après la signature (prescription de 5 ans à compter du jour où le titulaire du droit a connu ou aurait dû connaître les faits, art. 2224 du Code civil, dans la limite de 20 ans, art. 2232).  
4. **Maintenance des modèles** : chaque évolution de la loi impose de mettre les modèles à jour.

## 2\. Faisabilité juridique et réglementaire

### 2.1 Valeur de preuve *(point le plus critique)*

| Sujet | Règle applicable | Impact produit |
| :---- | :---- | :---- |
| **Écrit électronique** | Le Code civil (art. 1366\) donne à l'écrit électronique la même force probante que l'écrit papier, si l'auteur peut être identifié et l'intégrité garantie. | La force de la preuve repose sur l'identification et l'intégrité, d'où les dépendances techniques ci-dessus. |
| **Signature électronique** | Le Code civil (art. 1367\) et le règlement eIDAS : une signature simple ne peut pas être écartée comme preuve du seul fait qu'elle est électronique, mais seule la signature qualifiée bénéficie d'une **présomption de fiabilité**. Le décret n° 2017-1416 du 28 septembre 2017 réserve cette présomption à la signature qualifiée. Pour les autres niveaux, c'est à celui qui s'en prévaut de prouver la fiabilité, y compris pour une signature avancée reposant sur un certificat qualifié. | Décision : niveau de signature proportionné au montant. Sous 1 500 €, la preuve est libre (art. 1358 et 1359\) : une signature simple suffit. De 1 500 à 5 000 €, un écrit est exigé : la signature avancée en est un, sa fiabilité devant être prouvée en cas de contestation. Au-delà de 5 000 €, la signature qualifiée apporte la présomption de fiabilité. Le parcours explique cette différence de façon générale et laisse l'utilisateur choisir un niveau supérieur. |
| **Seuil de preuve écrite** | Au-delà de 1 500 €, un acte juridique se prouve en principe par écrit (art. 1359 du Code civil, décret n° 80-533 modifié par le décret n° 2004-836). Le seuil était de 800 € de 2001 à 2004\. Fixé par décret, il peut être révisé sans loi. Exceptions : commencement de preuve par écrit, impossibilité matérielle ou morale de se procurer un écrit (art. 1360), notamment entre proches. | Formulation retenue : « Au-delà de 1 500 €, la loi exige en principe un écrit pour prouver un accord en cas de désaccord. Votre accord reste valable sans écrit, mais il sera beaucoup plus difficile de le faire reconnaître. En dessous de ce montant, un écrit reste la preuve la plus simple et la plus sûre. » Le seuil doit être paramétrable. |
| **Reconnaissance de dette** | L'article 1376 exige la mention, écrite par celui qui s'engage, de la somme en toutes lettres et en chiffres. L'article 1174, alinéa 2, permet d'apposer cette mention sous forme électronique « si les conditions de cette apposition sont de nature à garantir qu'elle ne peut être effectuée que par lui-même ». | Sur mobile, le débiteur trace lui-même, au doigt ou au stylet, la mention complète en chiffres et en lettres (ex. « Bon pour la somme de 5 000 € (cinq mille euros) »), puis signe. La plateforme conserve l'horodatage, l'identité authentifiée, le journal d'événements, le certificat de signature, l'empreinte d'intégrité et la preuve que la saisie vient de l'appareil et du compte du débiteur. |
| **Prêt d'argent** | Tout prêt de plus de 5 000 € (hors intérêts) doit être déclaré sur le formulaire n° 2062, en principe par l'emprunteur, avec sa déclaration de revenus. Quand un intermédiaire intervient dans la conclusion du contrat ou la rédaction de l'acte, la déclaration lui incombe. Plusieurs prêts de moins de 5 000 € dépassant ce total se déclarent sur l'annexe 2062-A. L'enregistrement facultatif du contrat (125 €) lui donne une date certaine. | Le produit informe l'emprunteur dès 5 000 € et peut pré-remplir le formulaire 2062\. Question pour un juriste : Promise peut-il être considéré comme un « intermédiaire » dans la rédaction de l'acte, et donc tenu de faire la déclaration ? |

### 2.2 Données personnelles (RGPD)

| Données traitées | Base légale envisagée | Points d'attention |
| :---- | :---- | :---- |
| Identité et coordonnées des deux parties | Exécution du contrat (service demandé par l'utilisateur) | L'**autre partie** crée aussi un compte : elle doit être informée du traitement dès l'invitation, avant la création de son compte. |
| Contenu des contrats (montants, biens, adresses) | Exécution du contrat | Données financières sensibles d'un point de vue de la confiance, même si elles ne sont pas des « données sensibles » au sens du RGPD |
| Données de vérification d'identité | Exécution du contrat ou obligation légale, selon le niveau retenu | Si Promise réalise lui-même une comparaison faciale, il traite des données biométriques (art. 4-14 et 9 du RGPD), ce qui rend l'AIPD obligatoire selon la liste de la CNIL. Confier la vérification au prestataire qualifié limite ce risque. |
| Données de connexion et de signature | Intérêt légitime (preuve) | Durée alignée sur la prescription : 5 ans à compter de la connaissance des faits (art. 2224 du Code civil), dans la limite de 20 ans (art. 2232\) |

**Tension majeure :** le **droit à l'effacement** s'oppose à la **conservation de la preuve**. Décision : si une partie demande l'effacement de ses données, l'autre partie est prévenue et dispose d'un délai raisonnable pour télécharger un duplicata du contrat et de son dossier de preuve, et pour engager d'éventuelles poursuites. La suppression automatique après 6 mois est abandonnée.

**Obligations prévisibles :** hébergement dans l'UE, registre des traitements, politique de confidentialité, sous-traitants (prestataire de signature, hébergeur) encadrés par contrat, analyse d'impact (AIPD) prévue : elle est obligatoire si Promise traite des données biométriques (liste de la CNIL, délibération n° 2018-327), et requise dès que deux des neuf critères du CEPD sont réunis.

### 2.3 Exercice illégal du droit

La loi du 31 décembre 1971 réserve la **consultation juridique** et la **rédaction d'actes pour autrui** aux professions réglementées (art. 54 ; exercice illégal réprimé par les art. 66-2 et 72). La loi ne définit pas la consultation juridique : ses critères viennent de la Cour de cassation (Cass. 1re civ., 15 nov. 2010, n° 09-66.319 ; 19 juin 2013, n° 12-20.832 ; 25 janv. 2017, n° 15-26.353). En 2017, la Cour a jugé que le site Demanderjustice.com n'exerçait pas illégalement la profession d'avocat, ses activités ne constituant ni de la représentation ni de l'assistance en justice (Cass. crim., 21 mars 2017, n° 16-82.437) ; cette décision ne tranche pas la question de la rédaction d'actes. La limite tient à qui prend les décisions juridiques. Un outil peut fournir un modèle et remplir des champs saisis par l'utilisateur ; il franchit la ligne lorsqu'il analyse une situation concrète et recommande, choisit ou rédige lui-même une solution personnalisée. Des explications pédagogiques générales relèvent en principe de l'information juridique. L'IA ne change pas ce critère, mais elle rend beaucoup plus facile de le franchir.  
**Intelligence artificielle :** la V1 n'en utilise aucune. En V2, l'IA servira à apporter des éléments de réflexion : pièces utiles à joindre, points à vérifier, questions à se poser avant de signer. Elle ne décide pas à la place de l'utilisateur et ne formule pas d'avis sur sa situation. Chaque contenu produit par l'IA sera signalé comme tel et accompagné d'un double rappel : vérifier systématiquement l'information fournie par une IA, et consulter un professionnel du droit pour toute situation particulière. Le règlement européen sur l'IA (règlement (UE) 2024/1689) impose d'informer les personnes qu'elles interagissent avec un système d'IA (art. 50\) ; un outil d'aide à la rédaction pour particuliers ne figure a priori pas parmi les systèmes à haut risque de l'annexe III, qui visent notamment l'assistance aux autorités judiciaires (à confirmer en phase 2).

**Conséquences pour le produit :**

- questionnaire fermé, sans conseil sur la situation particulière de l'utilisateur ;  
- explications pédagogiques **générales**, et non adaptées au cas ;  
- aucune IA en V1 ; en V2, une IA qui apporte des éléments de réflexion sans jamais décider à la place de l'utilisateur, avec un rappel systématique de vérifier l'information et de consulter un professionnel ;  
- avertissements affichés à quatre moments : écran d'accueil (« information générale, pas un conseil juridique personnalisé »), avant la génération (responsabilité de l'utilisateur, avertissement IA le cas échéant), avant le paiement (informations précontractuelles, art. L111-1 et L221-5 du Code de la consommation) et avant la signature (portée de la signature électronique) ; version complète dans les CGU et la politique de confidentialité ;  
- orientation vers un professionnel pour les cas hors périmètre (prêt important, garantie, couple, succession, litige, fiscalité) ;  
- proscrire les formulations « document juridiquement validé », « conseil juridique », « sécurisé » ou « adapté à votre situation ».

### 2.4 Contrats à mentions obligatoires et capacité

| Sujet | Point d'attention |
| :---- | :---- |
| **Vente de véhicule** | Le contrat complète le certificat de cession (Cerfa n° 15776\) et la déclaration auprès de l'ANTS, il ne les remplace pas. Une clause renvoie au certificat, établi le jour de la vente, et le fait prévaloir pour l'identification du véhicule et la date et l'heure de cession, afin d'éviter deux dates de vente différentes. |
| **Colocation** | Le pacte de colocation, facultatif, ne règle que les relations entre colocataires : chambres et parties communes, répartition interne du loyer et des charges, règles de vie, départ ou remplacement d'un colocataire, solidarité si le bail la prévoit. Il ne peut ni créer un droit de louer, ni fixer le loyer dû au propriétaire, ni décider d'un congé, ni modifier le bail (loi de 1989, hors périmètre). |
| **Mineurs et majeurs protégés** | Un mineur non émancipé ne peut pas conclure seul la plupart des contrats. Décision : la vérification de la majorité est obligatoire, par tout moyen conforme à la loi ; pour l'offre Certifié, elle s'appuie sur la vérification d'identité de la signature qualifiée ; pour les offres Essentiel et Renforcé, le moyen de vérification reste à définir avec un juriste (phase 2). |

### 2.5 Services tiers, responsabilité et CGU

- Conditions d'utilisation des API de signature : usage commercial, revente et responsabilité en cas de défaillance.  
- Propriété des modèles de contrat : rédaction originale ou validation par un juriste, sans reprise de modèles protégés.  
- Réversibilité : que deviennent les preuves si le prestataire de signature disparaît ou change ses prix ?  
- Responsabilité : les CGU, que chaque utilisateur doit accepter, rappellent que Promise ne fournit pas de conseil juridique et que l'utilisateur vérifie lui-même l'adéquation du document à sa situation. Une exclusion totale de responsabilité est impossible face à des consommateurs : une clause qui supprime ou réduit leur droit à réparation en cas de manquement du professionnel est présumée abusive de manière irréfragable (art. R. 212-1, 6°, du Code de la consommation ; Cass. 1re civ., 11 déc. 2019, n° 18-21.164) et réputée non écrite. L'assurance responsabilité civile professionnelle n'est obligatoire que pour certaines professions réglementées ; elle coûte 200 à 300 € par an pour une start-up en phase d'amorçage.

---

## 3\. Viabilité économique

> Les prix unitaires sont des tarifs publics relevés en décembre 2026 (sources en fin de document). Les volumes, durées et prix de vente sont des paramètres de calcul, signalés comme tels ; ils seront remplacés par des devis.  
> Modèle retenu : le niveau de signature, donc le prix, suit le montant en jeu. Trois offres :

| Offre | Accords concernés | Signature | Coût pour Promise (HT) | Prix (TTC) | Marge (HT) |
| :---- | :---- | :---- | :---- | :---- | :---- |
| Essentiel | Moins de 1 500 € | Simple, code par SMS ou e-mail | ≈ 0,24 € | Gratuit | — |
| Renforcé | De 1 500 à 5 000 € | Avancée | ≈ 5,24 € | 14,90 € | ≈ 7,20 € |
| Certifié | Plus de 5 000 €, avec aide à la déclaration n° 2062 des prêts | Qualifiée | ≈ 20 à 30 € | 49 € | ≈ 10,60 à 20,80 € |

### 3.1 Coûts variables (par contrat signé)

| Poste | Coût | Source ou calcul |
| :---- | :---- | :---- |
| Signature qualifiée, offre Certifié (2 signataires) | 19,80 à 30 € HT | 9,90 € HT par signature (Certyneo) à 10-15 € HT (Universign), × 2 signataires |
| Vérification d'identité forte, offre Certifié (incluse dans l'offre qualifiée ou en complément) | 0,50 à 1,40 € par personne (non certifiée) ; prix PVID sur devis | Tarif public Ondato ; les prestataires PVID ne publient pas leurs prix |
| SMS (OTP, notifications) | 0,24 € HT | 0,06 € HT par SMS (OVHcloud) × 4 SMS : 2 invitations et 2 codes (paramètre de calcul) |
| Signature avancée, offre Renforcé (2 signataires) | 5 € HT | 2,50 € HT par signature (Universign) × 2 signataires |
| **Total estimé par contrat** | **Essentiel ≈ 0,24 € ; Renforcé ≈ 5,24 € ; Certifié ≈ 20 à 30 € HT** | Signature simple développée en interne ; hébergement et stockage inclus dans les coûts fixes (3.2) ; offre Certifié hors vérification d'identité si elle n'est pas incluse dans le prix de la signature qualifiée (à confirmer sur devis) |

**Conséquence directe :** l'offre gratuite Essentiel coûte environ 0,24 € HT par contrat, soit 240 € pour 1 000 contrats, contre 20 000 à 30 000 € s'ils avaient été signés en qualifié. Le payeur d'un contrat est choisi par son initiateur : lui, l'autre partie ou les deux. **Le découpage par montant rend l'offre gratuite soutenable. Le portefeuille européen d'identité numérique reste un levier : s'il permet à Promise d'utiliser la signature qualifiée gratuite, le coût de l'offre Certifié tombe à environ 0,24 € HT.**

### 3.2 Coûts fixes annuels

| Poste | Coût | Source ou calcul |
| :---- | :---- | :---- |
| Avocat (validation initiale des 6 modèles) | 2 700 à 9 000 € HT | Taux horaire de 150-250 € HT (avocat junior ou cabinet de proximité) à 300-500 € HT (cabinet de taille moyenne) × 18 heures (paramètre : 3 heures par modèle) |
| Mise à jour juridique annuelle | 900 à 3 000 € HT | Même taux horaire × 6 heures par an (paramètre de calcul) |
| Hébergement et abonnement de signature | ≈ 1 710 € HT | 2 instances OVHcloud b3-8 de l'offre SecNumCloud (production et préproduction) à 66,67 € HT/mois, plus un abonnement de signature à 9 € HT/mois ; audit de sécurité sur devis, non inclus |
| Assurance responsabilité civile professionnelle | 200 à 300 € | Tarif constaté pour une start-up en phase d'amorçage ; non obligatoire hors professions réglementées |
| Acquisition d'utilisateurs | Variable | Non chiffré : dépend de la stratégie de lancement (phase 2\) |
| **Total hors salaires et acquisition** | **≈ 4 600 à 11 000 € HT la 1re année, puis ≈ 2 800 à 5 000 € HT/an** |  |

### 3.3 Revenus

| Option | Référence de prix | Limite |
| :---- | :---- | :---- |
| Paiement à l'acte (Renforcé et Certifié) | Renforcé : 14,90 € TTC ; Certifié : 49 € TTC | Marge HT d'environ 7,20 € (Renforcé) et 10,60 à 20,80 € (Certifié). Repères : Certyneo facture la QES 9,90 € HT l'acte ; l'enregistrement fiscal d'un contrat de prêt coûte 125 €. |
| Offre gratuite Essentiel (moins de 1 500 €) | Gratuit | Coût ≈ 0,24 € HT par contrat ; porte la mission auprès des 18-25 ans. Pas d'abonnement : 14 répondants sur 23 vivent au moins 4 situations en deux ans, soit moins d'une par mois. |
| Partenariats : écoles et associations étudiantes, assureurs de protection juridique | À tester | Hypothèses : les écoles financent l'offre Renforcé pour leurs étudiants (colocation) ; les assureurs ont intérêt à ce que leurs assurés disposent de preuves, un dossier solide coûtant moins cher qu'un litige |
| Services premium (dossier renforcé, archivage long, futur accès à un avocat en V2) | À tester | Dépend des besoins réels observés |

### 3.4 Seuil de viabilité indicatif

Avec 70 % de contrats Renforcé et 30 % de contrats Certifié parmi les contrats payants (paramètre de calcul), la marge moyenne est de 8,20 à 11,30 € HT par contrat. Avec 4 600 à 11 000 € HT de coûts fixes la première année, il faut environ 410 à 1 340 contrats payants, soit 35 à 110 par mois. Le coût de l'offre gratuite s'y ajoute : environ 240 € pour 1 000 contrats Essentiel.  
Levier : si le portefeuille européen d'identité numérique permet à Promise d'utiliser la signature qualifiée gratuite, la marge de l'offre Certifié passe à environ 40 € HT. Ce point dépend des modalités d'intégration du portefeuille par un service privé, à vérifier en phase 2\.

L'**abonnement** est mal adapté à l'usage observé : moins d'une situation par mois en moyenne. Le **paiement à l'acte** ou un modèle **B2B2C** sont plus cohérents ; la disposition à payer reste la donnée manquante (H6). Elle sera testée par une liste d'attente sur la page vitrine, prix affichés, en mesurant les inscriptions à chaque offre.

## 4\. Cohérence entre les trois axes

| Lien | Conséquence |
| :---- | :---- |
| **Juridique → Coût** | Une signature qualifiée coûte 20 à 30 € HT par contrat, alors que les prêts décrits dans l'enquête portent souvent sur 20 à 100 €. D'où le découpage en trois offres : le niveau de signature suit le montant, et le coût de la preuve reste proportionné à l'enjeu. |
| **Juridique → Parcours** | Une vérification d'identité forte alourdit le parcours. Elle n'est demandée que pour l'offre Certifié : les accords courants gardent un parcours aussi simple qu'un virement. |
| **RGPD → Modèle économique** | La suppression automatique après 6 mois est abandonnée, car elle détruisait la preuve promise. Après 6 mois, un contrat est verrouillé : sa réédition doit être acceptée par l'autre partie. La conservation longue devient un coût à intégrer au modèle. |
| **Technique → Juridique** | La valeur de preuve repose sur un prestataire tiers : sa défaillance devient un risque juridique pour nos utilisateurs. |
| **Exercice du droit → Différenciation** | La pédagogie ne doit pas devenir du conseil personnalisé, ce qui limite la différenciation par l'IA. |

## 

## 5\. Hypothèse la plus risquée

> **Promise peut aider des particuliers à rédiger leur contrat sans basculer dans la consultation juridique ou la rédaction d'actes pour autrui, réservées aux professions réglementées.**

**Pourquoi c'est la plus risquée :** la technique repose sur des prestataires existants, et l'enquête a levé une partie du doute sur l'usage. En revanche, si Promise était jugé exercer illégalement le droit (art. 54 et 66-2 de la loi du 31 décembre 1971), le produit ne pourrait pas exister sous sa forme actuelle. Or la pédagogie, cœur de sa différenciation, est précisément ce qui le rapproche du conseil.  
L'acceptation sociale du contrat entre proches, d'abord considérée comme l'hypothèse la plus risquée, passe au second plan. Ce que dit l'enquête (25 répondants) : la gêne est rarement citée (1 répondant sur 23), et 5 des 7 personnes à qui l'on a demandé de signer ont accepté. Le frein réel est la confiance (17 sur 23\) et le faible montant (10 sur 23). Le risque d'usage qui demeure : les particuliers doivent juger un écrit utile même avec une personne de confiance et pour un montant modeste. Le message du produit en découle : le contrat ne remplace pas la confiance, il la protège.

**Comment nous comptons la traiter :**

1. **Legal design :** des mentions courtes, fréquentes et clairement visibles aux moments clés du parcours (accueil, génération, paiement, signature) rappellent qu'il s'agit d'information générale, et non d'un conseil personnalisé.  
2. **Questionnaire fermé :** l'utilisateur fait lui-même chaque choix ; Promise remplit le modèle sans analyser sa situation.  
3. **Validation par un avocat :** avant le lancement, un avocat valide les modèles, les explications pédagogiques et les mentions affichées.  
4. **Orientation :** pour les cas hors périmètre ou complexes, le parcours renvoie vers un professionnel du droit.

**Critère d'invalidation :** si l'avocat consulté estime que le parcours relève, même avec ces garde-fous, de la consultation juridique ou de la rédaction d'actes pour autrui, nous devrons pivoter vers un rôle de mise en relation avec des professionnels habilités.

**Deuxième hypothèse risquée :** les utilisateurs paieront alors que la génération et la signature existent déjà gratuitement. Notre réponse : la pédagogie, la conservation des preuves et, en V2, une validation par des professionnels pour les contrats aux montants plus élevés.  
**Troisième hypothèse risquée :** l'acceptation sociale du contrat entre proches, à tester par des entretiens et par des tests de formulation de l'invitation (« protéger notre accord », « éviter les malentendus »).

## 6\. Conclusion

**Le projet est faisable sous conditions.**  
**Technique :** faisable. Toutes les briques existent déjà (prestataires de signature et d'horodatage qualifiés, hébergeurs français, envoi de SMS). La principale dépendance, le prestataire de signature, est connue et peut être remplacée.  
**Juridique :** faisable sous conditions. Le cadre légal couvre l'écrit électronique (art. 1366), les trois niveaux de signature (art. 1367 et règlement eIDAS) et la mention manuscrite électronique (art. 1174).  
**Économique :** viable sur le papier, pas encore prouvé. Le découpage en trois offres maîtrise les coûts et ramène le seuil de rentabilité à environ 410 à 1 340 contrats payants la première année. La disposition à payer reste à démontrer (H6).  
**Hypothèse la plus risquée :** la limite entre conseil juridique et simple relais de rédaction. Elle sera traitée par le legal design : des mentions fréquentes, courtes et clairement visibles par l'utilisateur à chaque étape clé du parcours, un questionnaire fermé où l'utilisateur fait lui-même ses choix, et la validation des modèles et des mentions par un avocat avant le lancement. La V1 n'utilise aucune IA ; en V2, l'IA apportera des éléments de réflexion, avec un rappel systématique de vérifier l'information et de consulter un professionnel.

## Sources 

* Code civil, art. 1174, 1359, 1360, 1366, 1367, 1376, 2224 et 2232 (Légifrance) ; décret n° 2017-1416 du 28 septembre 2017 relatif à la signature électronique  
* Règlement (UE) n° 910/2014 (eIDAS) et règlement (UE) 2024/1183 (eIDAS 2), EUR-Lex ; donneespersonnelles.fr, guide du portefeuille européen d'identité numérique  
* Loi n° 71-1130 du 31 décembre 1971, art. 54, 66-2 et 72 ; Cass. crim., 21 mars 2017, n° 16-82.437 ; réponse ministérielle à la question écrite n° 3177 (Assemblée nationale, 17e législature) ; CNB, Vademecum de l'exercice du droit, octobre 2026  
* Code de la consommation, art. R. 212-1, 6° ; Cass. 1re civ., 11 déc. 2019, n° 18-21.164  
* impots.gouv.fr, notice du formulaire n° 2062 ; service-public.gouv.fr, déclaration d'un prêt entre particuliers ; justice.fr, enregistrement d'un contrat de prêt  
* CNIL : liste des traitements soumis à AIPD (délibération n° 2018-327) et fiche « Reconnaissance faciale » ; ANSSI : référentiel PVID v1.1 et liste des prestataires certifiés  
* FranceConnect : documentation partenaires (docs.partenaires.franceconnect.gouv.fr)  
* Tarifs : Certyneo (via Salesdorado), Universign (via Leptidigital), Yousign, OVHcloud (SMS et Public Cloud), Ondato, Coover (RC Pro start-up), cabinet Simonnet Avocat (taux horaires)  
* Règlement (UE) 2024/1689 sur l'intelligence artificielle, art. 50 et annexe III (EUR-Lex)