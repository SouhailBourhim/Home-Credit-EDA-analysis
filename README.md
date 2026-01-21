# Home Credit Default Risk - EDA Analysis

Exploratory Data Analysis (EDA) pour la compétition Kaggle "Home Credit Default Risk".

## Description

Ce projet effectue une analyse exploratoire complète du dataset Home Credit, incluant:

- Inspection initiale et statistiques descriptives
- Analyse des valeurs manquantes
- Détection d'anomalies (ex: DAYS_EMPLOYED = 365243)
- Analyse de la variable cible (TARGET)
- Analyse des variables numériques et catégorielles
- Calcul des corrélations avec le risque de défaut
- Étude de l'impact de l'âge, des scores externes et variables financières
- Détection des outliers
- Création de nouvelles features (ratios financiers)

## Structure

```
.
├── Untitled.ipynb           # Notebook principal avec l'analyse complète
├── home-credit-default-risk/  # Données (non incluses - à télécharger)
└── README.md
```

## Installation

```bash
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

## Données

Téléchargez les données depuis Kaggle:
https://www.kaggle.com/competitions/home-credit-default-risk

Les fichiers attendus dans `home-credit-default-risk/`:
- `application_train.csv`
- `application_test.csv`
- `bureau.csv`
- `bureau_balance.csv`
- `previous_application.csv`
- `POS_CASH_balance.csv`
- `credit_card_balance.csv`
- `installments_payments.csv`

## Utilisation

```bash
jupyter notebook Untitled.ipynb
```

## Résultats clés

- Dataset de 307,511 clients avec 122 features
- Déséquilibre de classe: 91.9% remboursement vs 8.1% défaut
- Les scores externes (EXT_SOURCE) sont les meilleurs prédicteurs
- Impact significatif de l'âge, des variables financières et du ratio crédit/revenu

## Auteur

Analyse effectuée le 21 janvier 2026
