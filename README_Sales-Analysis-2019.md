# 📊 Sales Analysis 2019

Analyse exploratoire des données de ventes d'un retailer américain sur l'année 2019, réalisée en Python (Pandas, Matplotlib, Seaborn).

## 🎯 Objectif

Répondre à **4 questions business** à partir de ~186 000 transactions :
1. Quel est le meilleur mois de vente ?
2. Quelle ville génère le plus de revenus ?
3. À quelle heure faut-il afficher les publicités ?
4. Quels sont les produits les plus vendus ?

## 📁 Dataset

- **Source** : 12 fichiers CSV mensuels fusionnés en un seul (`All_Sales_Data.csv`)
- **Volume initial** : 186 850 transactions
- **Colonnes** : `Order ID`, `Product`, `Quantity Ordered`, `Price Each`, `Order Date`, `Purchase Address`

## 🔧 Pipeline de traitement

### 1. Nettoyage des données
- Suppression de **545 valeurs manquantes** (NaN)
- Suppression de **1 162 lignes dupliquées**
- Suppression de **355 lignes** contenant les en-têtes répétés ("Order Date" comme valeur)
- Conversion des types : `Order Date` → datetime, `Quantity Ordered` → int, `Price Each` → float

### 2. Feature Engineering
4 nouvelles colonnes créées :
| Colonne | Description |
|---------|-------------|
| `Mois` | Mois de la commande (extrait de `Order Date`) |
| `City/State` | Ville et état (extraits de `Purchase Address`) |
| `Heure` | Heure de la commande |
| `Total` | Montant total (`Quantity Ordered` × `Price Each`) |

## 📈 Résultats clés

### Meilleur mois de vente
| Rang | Mois | Revenus |
|------|------|---------|
| 1 | Décembre | 4 613 443 $ |
| 2 | Octobre | 3 736 727 $ |
| 3 | Avril | 3 390 670 $ |

> Décembre domine grâce aux fêtes de fin d'année. Octobre bénéficie du Black Friday et des préparatifs.

### Ville la plus performante
| Rang | Ville | Revenus |
|------|-------|---------|
| 1 | San Francisco (CA) | 8 262 204 $ |
| 2 | Los Angeles (CA) | 5 452 571 $ |
| 3 | New York City (NY) | 4 664 317 $ |

> La Californie (SF + LA) représente à elle seule plus de 13,7 M$ — ~60 % du CA total vient des grandes métropoles côtières.

### Horaires optimaux pour la publicité
Deux pics identifiés :
- **19h** : 12 905 commandes (pic maximum)
- **12h** : 12 587 commandes (pic du midi)

> Créneaux recommandés : 11h–13h et 18h–20h.

### Produits les plus vendus (en volume)
| Rang | Produit | Quantité |
|------|---------|----------|
| 1 | AAA Batteries (4-pack) | 31 017 |
| 2 | AA Batteries (4-pack) | 27 635 |
| 3 | USB-C Charging Cable | 23 975 |

> Les accessoires à bas prix dominent en volume. Les produits haut de gamme (MacBook, moniteurs) génèrent des revenus unitaires plus élevés.

## 🛠️ Stack technique

- **Python 3** : Pandas, Matplotlib, Seaborn
- **Jupyter Notebook**
- Nettoyage, feature engineering, visualisation

## 📂 Structure du projet

```
Sales-Analysis-2019/
├── README.md
├── notebooks/
│   └── sales_analysis_2019.ipynb
├── data/
│   └── (fichiers CSV — non inclus, voir section Dataset)
└── images/
    ├── revenue_by_month.png
    ├── revenue_by_city.png
    ├── orders_by_hour.png
    └── quantity_by_product.png
```

## 🚀 Lancer le projet

```bash
git clone https://github.com/<ton-username>/Sales-Analysis-2019.git
cd Sales-Analysis-2019
pip install pandas matplotlib seaborn
jupyter notebook notebooks/sales_analysis_2019.ipynb
```

## 👤 Auteur

**Salma Chebihi** — Étudiante Ingénieur Big Data & Machine Learning (EFREI Paris)

---
*Projet réalisé dans le cadre du module Analyse de données — ESIS 1, 2025-2026*
