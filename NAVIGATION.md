# 📂 Guide de Navigation du Projet

## 🎯 Commencer Ici

1. **📖 README.md** - Documentation principale du projet
2. **📓 20newsgroups_classification_complete.ipynb** - Notebook Jupyter à exécuter
3. **📋 requirements.txt** - Installer les dépendances avec `pip install -r requirements.txt`

## 📁 Structure Détaillée

### 📊 Résultats (`results/`)

**Tableaux de données :**
- `pipelines_comparison.csv` - Comparaison des 12 pipelines (F1, Accuracy, Temps, etc.)
- `best_hyperparameters.json` - Hyperparamètres optimaux pour chaque pipeline
- `best_model_classification_report.txt` - Rapport détaillé du meilleur modèle

**Visualisations (8 graphiques PNG) :**
1. `f1_scores_comparison.png` - Comparaison des F1-Scores des 12 pipelines
2. `performance_by_component.png` - Performance par extracteur et classifieur
3. `heatmap_f1_scores.png` - Heatmap Extracteur × Classifieur
4. `performance_vs_time.png` - Trade-off Performance vs Temps d'entraînement
5. `top5_multimetrics.png` - Comparaison multi-métriques du top 5
6. `overfitting_analysis.png` - Analyse CV Score vs Test Score
7. `best_model_confusion_matrix.png` - Matrice de confusion du meilleur modèle
8. `best_model_confusion_matrix_normalized.png` - Version normalisée

### 🤖 Modèles (`models/`)

**15 modèles entraînés (fichiers .joblib) :**

**Bag-of-Words (5 modèles) :**
- `Bag_of_Words_Softmax.joblib` (535 KB)
- `Bag_of_Words_SVM.joblib` (535 KB)
- `Bag_of_Words_Boosting.joblib` (1.6 MB)
- `Bag_of_Words_Random_Forest.joblib` (10.7 MB)

**TF-IDF (5 modèles) :**
- `TF_IDF_Softmax.joblib` (592 KB)
- `TF_IDF_SVM.joblib` (592 KB) ⭐ **Meilleur modèle**
- `TF_IDF_Boosting.joblib` (2.9 MB)
- `TF_IDF_Random_Forest.joblib` (13.2 MB)

**N-grams (4 modèles) :**
- `N_gram_Softmax.joblib` (541 KB)
- `N_gram_SVM.joblib` (541 KB)
- `N_gram_Boosting.joblib` (2.2 MB)
- `N_gram_Random_Forest.joblib` (12.7 MB)

**Modèles avec CV=10 (versions expérimentales) :**
- `TF-IDF___SVM_cv10.joblib`
- `TF-IDF___Softmax_cv10.joblib`
- `Bag-of-Words___Boosting_cv10.joblib`

**Taille totale** : ~49 MB

### 📚 Documentation (`docs/`)

- `DEPLOYMENT.md` - Guide complet pour déployer sur GitHub

### 🔧 Configuration

- `.gitignore` - Fichiers exclus de Git
- `LICENSE` - Licence MIT
- `requirements.txt` - Dépendances Python

## 🚀 Quick Start

### 1. Installation

```bash
# Cloner le repository
git clone https://github.com/TsinjoNantosoa/20newsgroups-text-classification.git
cd 20newsgroups-text-classification

# Installer les dépendances
pip install -r requirements.txt
```

### 2. Utilisation

**Option A : Notebook Jupyter**
```bash
jupyter notebook 20newsgroups_classification_complete.ipynb
```

**Option B : Utiliser le meilleur modèle**
```python
import joblib

# Charger le modèle
model = joblib.load('models/TF_IDF_SVM.joblib')

# Prédire
text = ["NASA launches new space mission"]
prediction = model.predict(text)
print(f"Catégorie : {prediction}")
```

### 3. Résultats

Voir les graphiques dans `results/` ou consulter `pipelines_comparison.csv`

## 📊 Statistiques du Projet

```
📦 Taille totale      : ~50 MB
📓 Notebook           : 647 KB (1178 lignes)
🤖 Modèles            : 15 fichiers (.joblib)
📊 Résultats          : 16 fichiers (CSV, JSON, TXT, PNG)
📚 Documentation      : 3 fichiers (README, LICENSE, DEPLOYMENT)
⏱️  Temps d'exécution : ~5.4 heures
🎯 Meilleur F1-Score  : 76.1% (TF-IDF + SVM)
```

## 🔗 Navigation Rapide

| Besoin | Fichier |
|--------|---------|
| Comprendre le projet | `README.md` |
| Voir le code | `20newsgroups_classification_complete.ipynb` |
| Comparer les modèles | `results/pipelines_comparison.csv` |
| Voir les graphiques | `results/*.png` |
| Utiliser un modèle | `models/TF_IDF_SVM.joblib` |
| Déployer sur GitHub | `docs/DEPLOYMENT.md` |

## 💡 Prochaines Étapes

1. ✅ Lire le README principal
2. ✅ Installer les dépendances
3. ✅ Exécuter le notebook (ou voir les résultats pré-calculés)
4. ✅ Explorer les visualisations dans `results/`
5. ✅ Tester le meilleur modèle

## 📧 Contact

Pour toute question, ouvrez une [issue](https://github.com/TsinjoNantosoa/20newsgroups-text-classification/issues) sur GitHub.

---

*Dernière mise à jour : Novembre 2025*
