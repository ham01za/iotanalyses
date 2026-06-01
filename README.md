# 🌫️ Analyse IoT — Qualité de l'air & Machine Learning

Projet d'analyse de données IoT appliqué au dataset **Air Quality UCI**, couvrant l'exploration, le nettoyage, la modélisation et la détection d'anomalies via des algorithmes de Machine Learning.

---

## 📌 Description

Ce projet constitue un TP complet de Data Science orienté IoT. À partir de mesures horaires de capteurs environnementaux (CO, benzène, NOx, température, humidité…) collectées en milieu urbain, il explore plusieurs étapes clés du cycle de vie d'un projet ML :

- Chargement et nettoyage de données réelles issues de capteurs (valeurs manquantes, encodages, valeurs sentinelles `-200`)
- Analyse exploratoire (EDA) : corrélations, visualisations, distributions
- Feature engineering temporel et glissant
- Régression linéaire pour la prédiction de l'humidité relative (RH)
- **Détection d'anomalies non supervisée** avec Isolation Forest
- **Classification supervisée** (prédiction de présence) avec Random Forest

## 📊 Dataset

**Air Quality UCI** — [UCI Machine Learning Repository](https://archive.ics.uci.edu/ml/datasets/Air+quality)

| Colonne | Description |
|---|---|
| `Date / Time` | Horodatage horaire (mars 2004 – avril 2005) |
| `CO(GT)` | Concentration CO en mg/m³ (proxy `co2`) |
| `T` | Température (°C) |
| `RH` | Humidité relative (%) |
| `C6H6(GT)` | Benzène en µg/m³ |
| `NOx(GT)`, `NO2(GT)` | Oxydes d'azote (µg/m³) |
| `PT08.Sx` | Réponses des capteurs à oxyde métallique |

> Les valeurs `-200` indiquent des données manquantes et sont traitées lors du nettoyage.

---

## 🔬 Contenu du notebook

### 1. Chargement & nettoyage
- Suppression des colonnes vides (`Unnamed`)
- Conversion des types (virgule → point, float)
- Suppression des lignes vides en fin de fichier

### 2. Analyse exploratoire (EDA)
- Statistiques descriptives
- Heatmap des corrélations
- Visualisations bivariées (lmplot)

### 3. Régression linéaire
- Prédiction de l'humidité relative (`RH`)
- Métriques : MAE, MSE, RMSE

### 4. Feature engineering (`df_features`)
- Renommage vers la convention IoT du TP
- Features temporelles : `hour`, `day_of_week`, `is_weekend`, `is_business_hours`
- Features glissantes (fenêtre 6h) : `temp_roll_mean_6`, `temp_roll_std_6`, `hum_roll_mean_6`
- Features de variation : `temp_diff`, `hum_diff`
- Variable cible synthétique `occupied` (heures ouvrées + CO > médiane)

### 5. Tâche A — Détection d'anomalies (non supervisé)
- **Algorithme** : Isolation Forest (`contamination=0.05`, `n_estimators=100`)
- Standardisation des features avec `StandardScaler`
- Visualisation interactive des anomalies (Plotly)
- Analyse de la distribution horaire des anomalies

### 6. Tâche B — Prédiction de présence (classification supervisée)
- **Algorithme** : Random Forest (`n_estimators=100`, `max_depth=10`, `class_weight='balanced'`)
- Split chronologique 80/20 (respecte l'ordre temporel)
- Rapport de classification, matrice de confusion
- Importance des features (visualisation Plotly)

---




## 🧰 Technologies utilisées

![Python](https://img.shields.io/badge/Python-3.9+-blue?logo=python)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange?logo=jupyter)
![scikit-learn](https://img.shields.io/badge/scikit--learn-ML-red?logo=scikit-learn)
![Plotly](https://img.shields.io/badge/Plotly-Interactive-purple?logo=plotly)
![Pandas](https://img.shields.io/badge/Pandas-DataFrames-green?logo=pandas)

---

## 📝 Licence

Projet académique — données issues du [UCI Machine Learning Repository](https://archive.ics.uci.edu/ml/datasets/Air+quality).
