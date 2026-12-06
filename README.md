# Carbonne : comptabilité carbone pour PME du BTP

> **Projet en cours.** Le code source est privé : ce dépôt présente le projet. Démonstration sur demande.
> Toutes les captures utilisent une entreprise et des factures **fictives** de démonstration.

Carbonne calcule l'empreinte carbone d'une entreprise du BTP **à partir de ses factures fournisseurs**, sans saisie manuelle : chaque ligne de facture (béton, acier, carburant, électricité…) est associée à un facteur d'émission officiel, puis les émissions sont agrégées par scope, par chantier et par mois.

![Tableau de bord](captures/tableau-de-bord.png)

## Ce que fait l'application

- **Lecture des factures** : les lignes sont extraites telles qu'écrites sur la facture (fournisseur, désignation, quantité, unité, prix HT).
- **Correspondance avec un facteur d'émission** parmi les 652 facteurs de la base suisse KBOB (construction et énergie), avec mémorisation des corrections de l'utilisateur.
- **Calcul des émissions** par scope 1, 2 et 3 (GHG Protocol), par chantier et pour le siège.
- **Tableau de bord** : intensité carbone par million de CHF de chiffre d'affaires et son évolution, émissions mois par mois, principaux postes émetteurs, bilan par chantier.
- **Contrôle qualité** : chaque facture passe des contrôles vérifiables (somme des lignes égale au total HT, unité reconnue, facteur trouvé). Une facture qui échoue passe en « À vérifier ».

![Détail d'une facture](captures/detail-facture.png)

## Choix de conception

- **L'IA lit, le code calcule.** Le modèle d'IA recopie ce qui est écrit sur la facture ; les conversions d'unités et les calculs d'émissions sont faits en Python, de façon déterministe et testable.
- **Traçabilité** : extraction brute conservée, version de la base de facteurs enregistrée, détection des doublons par empreinte du fichier.
- **Multi-entreprise** : chaque donnée métier est rattachée à une organisation.

![Liste des factures](captures/factures.png)

## Technologies

Python · Django · PostgreSQL · Chart.js · pytest

## État d'avancement

- [x] Import de la base KBOB et circuit complet d'une facture (lecture, contrôles, facteur, calcul)
- [x] Validation humaine des lignes et règles de correspondance
- [x] Tableau de bord avec graphiques
- [ ] Lecture des factures par l'IA en conditions réelles
- [ ] Exports Excel / PDF et attestation carbone par chantier

---

Ayoub Saddiki · ayoub.saddiki.pro@gmail.com
