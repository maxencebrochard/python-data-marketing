# Python pour le data marketing

Module de 3 jours · Mastère 2 Data Marketing & IA · aucun prérequis

Vous êtes une **agence data marketing** avec trois clients : un site britannique d'articles cadeaux et de déco (client principal), une banque portugaise et un site de mode féminine. Chaque notebook s'ouvre dans Google Colab, sans rien installer.

> **Avant de commencer chaque notebook :** Fichier → Enregistrer une copie dans Drive.

📘 **Le guide de l'étudiant** (mission, livrables, projet, démarrage, antisèches Python et pandas) : [supports/Guide_etudiant.pdf](supports/Guide_etudiant.pdf)

| Quand | Notebook | Ouvrir |
|---|---|---|
| Jour 1 matin | Premiers pas en Python | [Ouvrir dans Colab](https://colab.research.google.com/github/maxencebrochard/python-data-marketing/blob/main/notebooks/J1_matin_premiers_pas.ipynb) |
| Jour 1 après-midi | Faire travailler Python pour soi | [Ouvrir dans Colab](https://colab.research.google.com/github/maxencebrochard/python-data-marketing/blob/main/notebooks/J1_aprem_automatiser.ipynb) |
| Jour 2 matin | Explorer et nettoyer avec Pandas | [Ouvrir dans Colab](https://colab.research.google.com/github/maxencebrochard/python-data-marketing/blob/main/notebooks/J2_matin_explorer_nettoyer.ipynb) |
| Jour 2 après-midi | Analyser et visualiser | [Ouvrir dans Colab](https://colab.research.google.com/github/maxencebrochard/python-data-marketing/blob/main/notebooks/J2_aprem_analyser_visualiser.ipynb) |
| Jour 3 matin | Analyser une campagne + IA générative | [Ouvrir dans Colab](https://colab.research.google.com/github/maxencebrochard/python-data-marketing/blob/main/notebooks/J3_matin_campagne_IA.ipynb) |
| Tout le module (en binôme) | Projet : audit du client principal | [Ouvrir dans Colab](https://colab.research.google.com/github/maxencebrochard/python-data-marketing/blob/main/notebooks/Projet_audit_client.ipynb) |
| Bonus (après le module) | Segmenter une base clients et cibler la prochaine campagne | [Ouvrir dans Colab](https://colab.research.google.com/github/maxencebrochard/python-data-marketing/blob/main/notebooks/Bonus_segmenter_cibler.ipynb) |
| Jour 3 après-midi | Quiz de sortie | [Ouvrir dans Colab](https://colab.research.google.com/github/maxencebrochard/python-data-marketing/blob/main/notebooks/Quiz_de_sortie.ipynb) |

Les corrigés commentés sont publiés dans le dossier `corriges/` à la fin de chaque demi-journée ; chaque notebook y renvoie à la fin de chaque partie.

## Données

| Fichier | Source | Contenu |
|---|---|---|
| `data/online_retail_ii_extrait.csv.gz` | [Online Retail II, UCI](https://archive.ics.uci.edu/dataset/502/online+retail+ii) | 10 % des factures (tirage aléatoire, graine 42), déc. 2009 – déc. 2011. Le chevauchement des deux feuilles d'origine (1er-9 déc. 2010) n'est compté qu'une fois. |
| `data/ventes_propres.csv.gz` | Dérivé du fichier ci-dessus | Version nettoyée (notebook 3), avec les colonnes CA et Mois |
| `data/bank_marketing.csv.gz` | [Bank Marketing, UCI](https://archive.ics.uci.edu/dataset/222/bank+marketing) | `bank-full.csv` d'origine (séparateur `;`) |
| `data/clients_enseigne.csv.gz` | Customer Personality Analysis (Kaggle) | 2 240 clients d'une enseigne multicanal, fichier d'origine (séparateur tabulation) |
| `data/avis_clients_mode.csv.gz` | Women's E-Commerce Clothing Reviews (Kaggle) | 5 000 avis tirés au hasard parmi ceux qui ont un texte |

Les fichiers sont compressés (.csv.gz) : Pandas les lit directement avec `pd.read_csv`.
