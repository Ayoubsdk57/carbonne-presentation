# Carbonne : comptabilité carbone pour PME du BTP

> **Prototype – version 1.** Le code source est privé : ce dépôt présente le projet. Démonstration sur demande.
>
> **Les chiffres affichés sont fictifs.** L'entreprise (« Entreprise Exemple BTP Sàrl »), les chantiers,
> les fournisseurs (par exemple « Béton Exemple SA » ou « Aciers Exemple Sàrl ») et les factures ont été
> inventés pour la démonstration. Ils ne proviennent d'aucune entreprise réelle.

Carbonne calcule l'empreinte carbone d'une entreprise du BTP **à partir de ses factures fournisseurs**, sans saisie manuelle : chaque ligne de facture (béton, acier, carburant, électricité…) est associée à un facteur d'émission officiel, puis les émissions sont agrégées par scope, par chantier et par mois.

![Bilan de l'année](captures/tableau-de-bord.png)
*Bilan de l'année – données fictives.*

## Ce que fait l'application

- **Import par lot** : jusqu'à 50 factures à la fois, en PDF ou en photo, avec un récapitulatif. Un fichier déjà importé est signalé et n'est pas compté deux fois.
- **Lecture des factures par l'IA, en arrière-plan** : les lignes sont recopiées telles qu'écrites sur la facture (fournisseur, désignation, quantité, unité, prix HT). Un nombre absent du texte du PDF met la facture en « À vérifier », et la lecture est relancée automatiquement après une panne du service.
- **Correspondance avec un facteur d'émission** :
  - facteurs officiels suisses : 652 facteurs KBOB (construction, énergie, transports, déchets) et facteurs OFEV par litre pour les carburants ;
  - recherche adaptée aux libellés de chantier : un mot rare (« treillis ») compte plus qu'un mot courant (« béton »). Sur 59 libellés de contrôle écrits pour l'essai, le bon facteur arrive en tête 54 fois et toujours parmi les 8 premiers ;
  - à défaut de quantité exploitable, **estimation d'après le montant** grâce à 37 ratios monétaires suisses dérivés d'EXIOBASE 3.8.2 ;
  - chaque correction de l'utilisateur est mémorisée et réappliquée aux factures suivantes.
- **Calcul des émissions** par scope 1, 2 et 3 (GHG Protocol), par chantier et pour le siège.
- **Qualité des données** : chaque ligne est mesurée (quantité × facteur officiel), estimée d'après le montant ou confirmée par une personne, et le bilan indique la part de chaque catégorie.
- **Bilan de l'année** : émissions par scope comparées aux mêmes mois de l'année précédente, intensité carbone par million de CHF de chiffre d'affaires, émissions par employé, mois par mois, principaux postes émetteurs et chantiers. La page indique aussi les factures à vérifier.
- **Page par chantier** : émissions, kg CO₂e par franc de marché et par m², principaux postes, factures et attestations au même endroit.
- **Recherche** : une facture se retrouve par fournisseur, numéro, article ou montant, avec des filtres par année, par chantier et par état.

![Détail d'une facture à vérifier](captures/detail-facture.png)
*Facture à vérifier : les lignes à gauche, l'original à droite, et une question sur le carburant de la pelle louée – fournisseur et montants fictifs.*

## Validation et fiabilité

- **Contrôles vérifiables** : somme des lignes égale au total HT, quantité × prix égal au montant, unité reconnue, facteur trouvé. Une facture qui échoue passe en « À vérifier ».
- **Validation en langage courant** : l'utilisateur choisit parmi 2 ou 3 propositions, chacune avec son estimation de CO₂e, ou exclut la ligne (service, taxe, rabais). Il ne tranche jamais sur un facteur d'émission.
- **Original à côté des lignes** : la facture d'origine reste affichée pendant la vérification. Après une décision, la page passe à la ligne suivante à vérifier ; un bouton ouvre ensuite la prochaine facture.
- **Questions métier** : l'application demande ce que la facture ne dit pas, par exemple « Le carburant de cet engin était-il compris dans le prix de location ? ». Les litres déclarés sont ajoutés au scope 1. Si la quantité est inconnue, aucun chiffre n'est inventé.
- **Doublons** : une même facture importée deux fois (deux scans, un PDF puis une photo) est détectée par fournisseur et numéro, et n'est pas comptée tant que l'utilisateur n'a pas tranché.
- **Correction et suppression** des factures, avec recalcul immédiat ; la lecture d'origine reste conservée.
- **Relancer l'analyse** : la facture est relue, et les choix déjà faits sont conservés sur les lignes identiques.

![Liste des factures](captures/factures.png)
*Liste des factures – données fictives.*

## Rapports

- **Attestation carbone par chantier (PDF)** à joindre aux offres ou à remettre au maître d'ouvrage : émissions, kg CO₂e par CHF du marché et par m², scopes, principaux postes, qualité des données, factures prises en compte, méthode et sources. Une empreinte des données permet de vérifier que deux attestations reposent sur les mêmes factures.
- **Attestations archivées** : une attestation établie reçoit un numéro (ATT-2026-001) et son PDF est conservé tel quel, avec son empreinte SHA-256. Si des factures changent ensuite, la page le signale et l'ancien document reste consultable.
- **Rapport annuel** en PDF et en Excel, avec le détail de chaque ligne de facture pour une fiduciaire ou un auditeur.

| Attestation de chantier | Rapport annuel |
|---|---|
| ![Attestation carbone d'un chantier](captures/attestation-chantier.png) | ![Rapport annuel PDF](captures/rapport-annuel.png) |

*Attestation et rapport – données fictives.*

![Page d'un chantier](captures/chantier.png)
*Page d'un chantier, avec ses factures et ses attestations – données fictives. La première attestation est provisoire : une facture restait à vérifier.*

## Réduire

- **Objectif** : l'entreprise fixe une réduction et une échéance, par exemple −30 % d'intensité carbone d'ici 2030. Chaque année est comparée à la trajectoire, reprise dans le bilan et le rapport annuel.
- **Leviers** : les achats de l'année sont recalculés, à quantités égales, avec des variantes moins émettrices de la même liste KBOB (autre béton, autre acier, électricité renouvelable). La page donne le gain et ce qu'il faut faire confirmer, par exemple la résistance du béton par l'ingénieur civil.

![Page Réduire](captures/reduire.png)
*Objectif et leviers – données fictives.*

## Assistant

L'utilisateur pose une question en français. Un agent (LangGraph) choisit parmi trois outils :

- **Documents de méthode** : recherche dans les documents de l'OFEV et de la KBOB, avec un modèle d'embeddings installé sur la machine. La réponse cite le document, la page et l'extrait utilisé.
- **Calcul d'une émission** : « Combien émettent 1500 litres de diesel ? » Le modèle repère le produit et la quantité, Python fait le calcul avec les facteurs officiels.
- **Données de l'entreprise** : « Quel chantier émet le plus cette année ? » Lecture seule, limitée à l'entreprise de l'utilisateur. Le modèle n'écrit pas de SQL : il choisit parmi des vues fixes.

Avant l'affichage, le code contrôle la réponse : une citation introuvable dans le document est retirée, un nombre sans source est signalé. Sans extrait exact ni résultat d'outil, l'assistant refuse de répondre.

![Assistant](captures/assistant.png)
*Assistant – données fictives. Ici, un modèle simulé choisit les outils et rédige ; la recherche, les calculs et les chiffres viennent de l'application.*

## Paramètres de l'entreprise

Chiffre d'affaires et effectif par année (avec l'intensité qu'ils donnent), nom de l'entreprise, membres et invitations.

![Paramètres](captures/parametres.png)
*Paramètres – entreprise et membres fictifs.*

## Comptes et sécurité

- **Invitations** : un administrateur invite une personne avec un lien à usage unique, valable 7 jours. La base ne garde que l'empreinte du lien.
- **Rôles** : Administrateur (tout), Éditeur (factures et chantiers), Lecteur (consultation). Une entreprise garde toujours au moins un administrateur.
- **Connexion** : par identifiant ou adresse e-mail. Après 5 échecs pour un même compte depuis la même adresse IP, elle est refusée pendant 15 minutes.
- **Pages** : une politique de sécurité du contenu (CSP) bloque tout script que l'application n'a pas inclus elle-même. Les réglages de production imposent le HTTPS et des cookies sécurisés.

## Sur téléphone

Les pages s'adaptent aux petits écrans : le menu se replie derrière un bouton, les tableaux deviennent des listes, et une facture se vérifie sans défiler sur le côté.

![Bilan, vérification d'une facture et page d'un chantier sur téléphone](captures/telephone.png)
*Bilan, vérification d'une facture et page d'un chantier sur téléphone – données fictives.*

## Choix de conception

- **L'IA lit, le code calcule.** Le modèle d'IA recopie ce qui est écrit sur la facture ; les conversions d'unités et les calculs d'émissions sont faits en Python, de façon déterministe et testable.
- **Modèle de langage interchangeable** : Gemini (service en ligne) ou Ollama (modèle installé sur la machine). Par défaut, un service en ligne ne reçoit que les données fictives de démonstration, jamais les factures d'une vraie entreprise.
- **Traçabilité** : extraction brute conservée, version de chaque base de facteurs enregistrée, facteurs jamais modifiés (une nouvelle version s'ajoute), auteur et date de chaque validation ou correction.
- **Multi-entreprise** : chaque donnée métier est rattachée à une organisation, et chaque requête filtre sur elle.
- **Une interface d'outil comptable** : tableaux denses et alignés, totaux soulignés comme dans un relevé, montants écrits comme en Suisse (5'580.00). Un état ne s'affiche que si quelqu'un doit agir : une facture validée n'a pas d'étiquette. Les pages sont pensées pour quatre usages : comptabilité, direction, conduite de travaux, fiduciaire.

## Tests

313 tests automatisés (pytest). GitHub Actions les lance à chaque envoi de code, sur une base PostgreSQL neuve. Les modèles de langage y sont remplacés par des serveurs locaux simulés : aucun service externe n'est appelé.

## Sources et licences

| Source | Utilisée pour |
|---|---|
| KBOB, ecobau, IPB : « Données des écobilans dans la construction », version 9.0 | Matériaux, énergie, transports, déchets |
| OFEV : facteurs d'émission de CO₂ de l'inventaire suisse, janvier 2026 | Carburants au litre (combustion seule) |
| EXIOBASE 3.8.2 (Stadler et al.), licence CC BY-SA 4.0 | Estimations d'après le montant |

Une page de l'application, accessible sans compte, présente ces sources et leurs limites. La table dérivée d'EXIOBASE y est téléchargeable sous la même licence.

## Technologies

Python · Django · PostgreSQL · LangChain · LangGraph · Gemini ou Ollama · sentence-transformers · Chart.js · fpdf2 · openpyxl · pytest · GitHub Actions

## Version 1

- Import des bases de facteurs KBOB, OFEV et EXIOBASE, circuit complet d'une facture (lecture, contrôles, facteur, calcul)
- Validation humaine, estimations par montant, qualité des données, questions métier
- Bilan comparé à l'année précédente, avec graphiques
- Recherche des factures, page par chantier
- Attestation carbone par chantier, numérotée et archivée ; exports Excel et PDF du bilan annuel
- Comptes : invitations par lien, rôles, limite d'essais à la connexion
- Page Paramètres, détection des doublons, correction des factures, avoirs et factures en euros
- Lecture des factures par l'IA avec file d'attente, testée avec un modèle de langage simulé
- Page Réduire : objectif, trajectoire et variantes moins émettrices
- Assistant à trois outils, avec sources vérifiées, testé avec un modèle de langage simulé
- 313 tests automatisés (pytest), lancés à chaque envoi de code

## Évolutions prévues

- Lecture des factures par l'IA en conditions réelles, avec mesure de la qualité sur un jeu de 80 factures de test
- Assistant avec un vrai modèle de langage, mesuré sur 64 questions préparées
- Import des factures par e-mail

---

Ayoub Saddiki · saddiki.ayoub.pro@gmail.com
