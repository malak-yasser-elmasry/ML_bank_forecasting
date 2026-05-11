# Cash Management Branch Limit Forecasting

## Présentation du projet

Ce projet a pour objectif de prédire le **solde de clôture (`Closing_Balance`)** des agences bancaires afin d’aider à définir un **plafond de caisse dynamique** pour chaque agence.

Dans le jeu de données initial, la variable `Branch_Limit` est fixe pour chaque agence. L’idée du projet est donc de proposer une approche plus flexible, basée sur les données historiques des agences, afin d’estimer quotidiennement le niveau de liquidité nécessaire.

Le projet s’appuie sur des données relatives à environ **250 agences bancaires** sur une période de **370 jours**, incluant des informations sur le type d’agence, la localisation, les flux entrants/sortants et plusieurs caractéristiques opérationnelles.

## Objectifs

- Comprendre et nettoyer les données bancaires disponibles.
- Traiter les valeurs manquantes et les variables catégorielles.
- Explorer les facteurs influençant le `Closing_Balance`.
- Tester une réduction de dimension avec **PCA**.
- Comparer plusieurs modèles de régression.
- Identifier le modèle le plus performant pour prédire le solde de clôture.

## Dataset

Le dataset utilisé contient notamment :

- des informations sur les agences bancaires ;
- le type d’agence (`Traditional`, `Mix`, `Digital`) ;
- la localisation géographique ;
- les flux monétaires entrants et sortants ;
- le nombre d’ATM ;
- le solde de clôture (`Closing_Balance`) ;
- le plafond de caisse historique (`Branch_Limit`).

Les agences de type **Digital** ont été retirées de l’analyse, car elles ne manipulent pas de cash physique et leur `Branch_Limit` est égal à 0.

## Méthodologie

### 1. Chargement et exploration des données

Le projet commence par une analyse générale du dataset :

- dimensions du jeu de données ;
- types des variables ;
- recherche de doublons ;
- détection des valeurs manquantes ;
- identification des variables numériques et non numériques.

### 2. Nettoyage et préparation

Les principales étapes de préparation sont :

- suppression des agences digitales ;
- encodage des variables catégorielles avec `get_dummies` ;
- transformation de `Branch_Size` en variable numérique ;
- imputation des valeurs manquantes de la variable `ATMs` avec le mode par agence.

### 3. Analyse exploratoire

Plusieurs analyses sont réalisées pour comprendre les données :

- matrice de corrélation avec `Closing_Balance` ;
- évolution mensuelle moyenne du solde de clôture ;
- comparaison des flux entrants et sortants selon le jour de la semaine.

### 4. Standardisation et PCA

Les données sont standardisées avec `StandardScaler`, puis une analyse en composantes principales (**PCA**) est testée afin de réduire la dimensionnalité après l’encodage des variables catégorielles.

Un `GridSearchCV` est utilisé pour tester plusieurs combinaisons de paramètres :

- nombre de composantes PCA : 40, 45, 50 ;
- nombre de voisins pour KNN : 3, 5, 7.

Le meilleur résultat obtenu avec KNN utilise :

```text
PCA components: 50
KNN neighbors: 7
Cross-validation R²: 0.6702
```

### 5. Modélisation

Les modèles de régression suivants sont comparés :

- Linear Regression ;
- Decision Tree Regressor ;
- Random Forest Regressor ;
- K-Nearest Neighbors Regressor ;
- AdaBoost Regressor ;
- Gradient Boosting Regressor.

Les modèles sont évalués avec :

- **R²** : qualité globale de la prédiction ;
- **RMSE** : erreur quadratique moyenne ;
- **MAE** : erreur absolue moyenne.

## Résultats principaux

Les modèles ont été testés sur deux versions des données :

1. données standardisées avec PCA ;
2. données standardisées sans PCA.

Les meilleurs résultats ont été obtenus **sans PCA**.

| Modèle | R² sans PCA | RMSE sans PCA | MAE sans PCA |
|---|---:|---:|---:|
| Random Forest | 0.9997 | 2,133,855.16 | 431,319.91 |
| Decision Tree | 0.9993 | 3,406,061.71 | 1,053,978.96 |
| Gradient Boosting | 0.9991 | 3,826,159.82 | 1,859,106.52 |
| Linear Regression | 0.9971 | 6,980,523.42 | 1,331,877.48 |
| AdaBoost | 0.9835 | 16,635,271.01 | 13,184,461.11 |
| KNeighbors | 0.6789 | 73,492,250.29 | 55,810,642.99 |

Le modèle **Random Forest Regressor** est celui qui obtient les meilleures performances globales sur les données sans PCA.

## Conclusion

Ce projet montre qu’un modèle de machine learning peut être utilisé pour prédire le `Closing_Balance` des agences bancaires et servir de base à une estimation plus dynamique des plafonds de caisse.

Les résultats indiquent que :

- les variables originales sont très informatives ;
- la PCA n’améliore pas les performances dans ce cas précis ;
- les modèles d’ensemble, notamment **Random Forest** et **Gradient Boosting**, sont particulièrement performants ;
- une bonne préparation des données est essentielle pour obtenir des prédictions fiables.

Ce travail a permis de consolider les compétences en nettoyage de données, analyse exploratoire, réduction de dimension, modélisation supervisée et comparaison de modèles de régression.

## Technologies utilisées

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Installation et exécution

1. Cloner le repository :

```bash
git clone https://github.com/username/repository-name.git
cd repository-name
```

2. Installer les dépendances :

```bash
pip install pandas numpy matplotlib seaborn scikit-learn openpyxl
```

3. Lancer le notebook :

```bash
jupyter notebook cash_limit.ipynb
```

4. Vérifier que le fichier de données est disponible dans le même dossier que le notebook :

```text
Cash_Management_Branch_Limit_Forecasting.xlsx
```

## Structure du projet

```text
.
├── cash_limit.ipynb
├── Cash_Management_Branch_Limit_Forecasting.xlsx
└── README.md
```

## Auteurs

- Malak Elmasry
- Rima Oucherif
- Malak Ziad Badran

## Remarque

Ce projet a été réalisé dans un cadre académique. Les résultats obtenus dépendent du dataset utilisé et pourraient être améliorés avec davantage de données, une validation temporelle ou une optimisation plus poussée des hyperparamètres.
