# 📰 Classification de Texte avec 20 Newsgroups Dataset

[![Python](https://img.shields.io/badge/Python-3.8%2B-blue.svg)](https://www.python.org/)
[![scikit-learn](https://img.shields.io/badge/scikit--learn-1.3%2B-orange.svg)](https://scikit-learn.org/)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

## 🎯 Objectif du Projet

Ce projet implémente une analyse comparative complète de **12 pipelines de classification de texte** sur le célèbre dataset **20 Newsgroups**. L'objectif est d'identifier la meilleure combinaison d'extraction de features et d'algorithme de classification pour catégoriser automatiquement des documents textuels.

## 📊 Résultats Principaux

### 🏆 Meilleur Modèle : TF-IDF + SVM

| Métrique | Score | Commentaire |
|----------|-------|-------------|
| **F1-Score (macro)** | **76.1%** | ⭐⭐⭐ Excellent |
| **Accuracy** | **77.8%** | ⭐⭐⭐ Excellent |
| **CV Score** | **81.8%** | ⭐⭐⭐ Très robuste |
| **Overfitting Gap** | **5.7%** | ✅ Minimal |
| **Temps d'entraînement** | **4.23s** | ⚡ Ultra-rapide |

### 📈 Performance par Classe

| Catégorie | Precision | Recall | F1-Score | Support |
|-----------|-----------|--------|----------|---------|
| comp.graphics | 86.4% | 88.4% | **87.4%** | 389 |
| rec.sport.hockey | 88.0% | 86.7% | **87.4%** | 399 |
| sci.space | 80.8% | 80.2% | **80.5%** | 394 |
| rec.sport.baseball | 76.0% | 83.1% | **79.4%** | 397 |
| alt.atheism | 63.5% | 58.9% | **61.1%** | 319 |
| talk.religion.misc | 62.5% | 59.0% | **60.7%** | 251 |

**Total** : 2149 documents de test | **Accuracy globale : 77.8%**

## 🛠️ Méthodologie

### 1. Extracteurs de Features (3 méthodes)

- **Bag-of-Words (CountVectorizer)** : Compte de fréquences des mots
- **TF-IDF (TfidfVectorizer)** : Pondération par importance (fréquence locale/globale)
- **N-grams** : Séquences de mots (unigrammes + bigrammes)

### 2. Algorithmes de Classification (4 modèles)

- **Softmax (Régression Logistique)** : Modèle linéaire probabiliste
- **SVM (Support Vector Machine)** : Hyperplan optimal de séparation
- **Random Forest** : Ensemble d'arbres de décision
- **Gradient Boosting** : Correction séquentielle des erreurs

### 3. Optimisation

- **GridSearchCV** : Recherche exhaustive d'hyperparamètres
- **Validation croisée** : 5-fold CV pour robustesse
- **Régularisation** : Contrôle de l'overfitting (C, max_depth, min_samples_split)
- **Métrique d'évaluation** : F1-Score macro (traitement équitable de toutes les classes)

## 📁 Structure du Projet

```
classification_dimage/
│
├── 20newsgroups_classification_complete.ipynb  # Notebook principal
├── README_20newsgroups.md                      # Ce fichier
├── requirements.txt                             # Dépendances Python
│
├── models/                                      # Modèles entraînés (.joblib)
│   ├── Bag_of_Words_Softmax.joblib
│   ├── Bag_of_Words_SVM.joblib
│   ├── TF_IDF_SVM.joblib                       # ⭐ Meilleur modèle
│   └── ... (12 modèles au total)
│
└── results/                                     # Résultats et visualisations
    ├── pipelines_comparison.csv                 # Tableau comparatif complet
    ├── best_hyperparameters.json                # Hyperparamètres optimaux
    ├── best_model_classification_report.txt     # Rapport détaillé
    ├── f1_scores_comparison.png                 # Graphique comparaison F1
    ├── performance_by_component.png             # Performance par composant
    ├── heatmap_f1_scores.png                    # Heatmap extracteur × classifieur
    ├── performance_vs_time.png                  # Trade-off performance/temps
    ├── top5_multimetrics.png                    # Top 5 multi-métriques
    ├── overfitting_analysis.png                 # Analyse CV vs Test
    ├── best_model_confusion_matrix.png          # Matrice de confusion
    └── best_model_confusion_matrix_normalized.png
```

## 🚀 Installation et Utilisation

### Prérequis

- Python 3.8 ou supérieur
- pip (gestionnaire de paquets Python)

### Installation des dépendances

```bash
# Cloner le repository
git clone https://github.com/TsinjoNantosoa/learning-ai-assisted-development.git
cd learning-ai-assisted-development

# Installer les dépendances
pip install -r requirements.txt
```

### Exécution du notebook

```bash
# Lancer Jupyter Notebook
jupyter notebook 20newsgroups_classification_complete.ipynb

# Ou avec JupyterLab
jupyter lab 20newsgroups_classification_complete.ipynb
```

### Utilisation du meilleur modèle entraîné

```python
import joblib
from sklearn.feature_extraction.text import TfidfVectorizer

# Charger le meilleur modèle
best_model = joblib.load('models/TF_IDF_SVM.joblib')

# Prédire une nouvelle catégorie
nouveau_texte = ["NASA plans to launch a new space mission next year"]
prediction = best_model.predict(nouveau_texte)
print(f"Catégorie prédite : {prediction}")
```

## 📊 Comparaison des 12 Pipelines

| Pipeline | F1-Score | Accuracy | Temps (s) | Overfitting |
|----------|----------|----------|-----------|-------------|
| **TF-IDF + SVM** | **76.1%** | **77.8%** | **4.23** | ✅ 5.7% |
| TF-IDF + Softmax | 74.9% | 76.8% | 4.80 | ✅ 4.9% |
| BoW + Boosting | 71.9% | 73.3% | 372.16 | ✅ 3.5% |
| TF-IDF + Boosting | 71.6% | 73.2% | 18022.22 | ✅ 2.6% |
| BoW + SVM | 71.2% | 73.2% | 6.95 | ✅ 5.5% |
| N-gram + Boosting | 69.8% | 71.6% | 246.05 | ✅ 3.9% |
| N-gram + SVM | 69.5% | 71.8% | 56.21 | ✅ 5.5% |
| BoW + Random Forest | 68.0% | 70.9% | 22.67 | ✅ 3.0% |
| TF-IDF + Random Forest | 67.9% | 71.1% | 25.37 | ✅ 3.3% |
| N-gram + Random Forest | 67.0% | 69.7% | 116.18 | ✅ 3.4% |
| N-gram + Softmax | 63.1% | 65.6% | 294.69 | ✅ 2.5% |
| BoW + Softmax | 62.9% | 65.6% | 60.87 | ✅ 1.9% |

**✅ 12/12 modèles** sans overfitting significatif (<10%) - Stratégies anti-overfitting efficaces !

## 🔍 Analyse Approfondie

### Pourquoi TF-IDF + SVM fonctionne-t-il si bien ?

1. **TF-IDF** : Pondération intelligente des mots
   - Mots fréquents globalement → poids faible (ex: "the", "and")
   - Mots spécifiques à une catégorie → poids élevé (ex: "hockey", "graphics")

2. **SVM Linéaire** : Excellent en haute dimension
   - Trouve l'hyperplan optimal de séparation
   - Régularisation efficace (C=1)
   - Rapide sur données sparses (texte vectorisé)

3. **Synergie parfaite** :
   - TF-IDF normalise les données
   - SVM exploite la structure linéaire
   - Overfitting contrôlé (min_df=5, C=1)

### Classes Difficiles : Pourquoi seulement 61% ?

Les catégories `alt.atheism` et `talk.religion.misc` sont **conceptuellement proches** :
- Sujets abstraits (philosophie, croyances)
- Vocabulaire qui se chevauche
- Nuances difficiles à capturer avec bag-of-words

**C'est normal et attendu !** 61% reste un score acceptable pour ces classes ambiguës.

## 📈 Visualisations Clés

### 1. Comparaison des F1-Scores
![F1 Scores Comparison](results/f1_scores_comparison.png)

### 2. Performance par Composant
![Performance by Component](results/performance_by_component.png)

### 3. Heatmap des Performances
![Heatmap F1 Scores](results/heatmap_f1_scores.png)

### 4. Trade-off Performance vs Temps
![Performance vs Time](results/performance_vs_time.png)

### 5. Matrice de Confusion
![Confusion Matrix](results/best_model_confusion_matrix.png)

## 🎓 Points Clés Appris

### ✅ Stratégies Anti-Overfitting Efficaces

1. **Régularisation renforcée** : C ∈ [0.01, 0.1, 1]
2. **Validation croisée** : CV=5 (au lieu de 3)
3. **Limitation des features** : max_features ≤ 7000
4. **Filtrage de mots rares** : min_df ≥ 2
5. **Contraintes Random Forest** : max_depth ≤ 30, min_samples_split ≥ 5

**Résultat** : Gap moyen CV-Test = 3.8% (excellent !)

### 📊 Comparaison Extracteurs

| Extracteur | F1 moyen | Verdict |
|------------|----------|---------|
| **TF-IDF** | **72.6%** | 🏆 Meilleur |
| Bag-of-Words | 68.5% | Bon compromis |
| N-grams | 67.3% | Moins efficace |

### 🤖 Comparaison Classifieurs

| Classifieur | F1 moyen | Verdict |
|-------------|----------|---------|
| **SVM** | **72.2%** | 🏆 Meilleur rapport qualité/vitesse |
| Boosting | 71.1% | Bon mais lent |
| Random Forest | 67.6% | Compromis acceptable |
| Softmax | 67.0% | Plus faible |

## 🚀 Pistes d'Amélioration

### Option 1 : Amélioration Incrémentale (76% → 80%)

```python
# Augmenter la validation croisée
cv=10  # au lieu de 5

# Tester plus de valeurs de régularisation
'classifier__C': [0.1, 0.5, 1, 2, 5]

# Augmenter les features TF-IDF
'vectorizer__max_features': [7000, 10000, 15000]
```

### Option 2 : Tester les 20 Catégories Complètes

```python
# Utiliser toutes les catégories au lieu de 6
categories = None

# Performance attendue : ~68-72% F1 (plus difficile)
```

### Option 3 : Deep Learning (si ressources disponibles)

```python
# Transformers (BERT, RoBERTa)
from transformers import AutoTokenizer, AutoModelForSequenceClassification

# Performance attendue : 85-90% F1
```

### Option 4 : Ensemble Learning

```python
from sklearn.ensemble import VotingClassifier

# Combiner les 3 meilleurs modèles
ensemble = VotingClassifier([
    ('tfidf_svm', tfidf_svm_model),
    ('tfidf_softmax', tfidf_softmax_model),
    ('bow_boosting', bow_boosting_model)
], voting='soft')

# Performance attendue : +2-3% F1
```

## 📚 Dataset

**20 Newsgroups** est un dataset classique de classification de texte contenant environ 20 000 documents répartis en 20 catégories thématiques.

- **Source** : [20 Newsgroups Dataset](http://qwone.com/~jason/20Newsgroups/)
- **Taille** : ~18 000 documents d'entraînement, ~8 000 de test
- **Catégories** : 20 groupes de discussion (alt.atheism, comp.graphics, sci.space, etc.)
- **Prétraitement** : Suppression des headers, footers, et quotes

### Catégories Utilisées (6/20)

1. `alt.atheism` - Discussions sur l'athéisme
2. `comp.graphics` - Graphisme informatique
3. `rec.sport.baseball` - Baseball
4. `rec.sport.hockey` - Hockey
5. `sci.space` - Sciences spatiales
6. `talk.religion.misc` - Religion (discussions générales)

## 🤝 Contribution

Les contributions sont les bienvenues ! N'hésitez pas à :

1. **Fork** le projet
2. Créer une **branche** pour votre feature (`git checkout -b feature/AmazingFeature`)
3. **Commit** vos changements (`git commit -m 'Add some AmazingFeature'`)
4. **Push** vers la branche (`git push origin feature/AmazingFeature`)
5. Ouvrir une **Pull Request**

## 📝 License

Ce projet est sous licence MIT. Voir le fichier [LICENSE](LICENSE) pour plus de détails.

## 👤 Auteur

**Tsinjoniaina Nantosoa**

- GitHub: [@TsinjoNantosoa](https://github.com/TsinjoNantosoa)
- Repository: [learning-ai-assisted-development](https://github.com/TsinjoNantosoa/learning-ai-assisted-development)

## 🙏 Remerciements

- Dataset : [20 Newsgroups](http://qwone.com/~jason/20Newsgroups/)
- Librairie : [scikit-learn](https://scikit-learn.org/)
- Inspiration : Cours de Machine Learning et NLP

## 📊 Statistiques du Projet

- **Lignes de code** : ~890 lignes (notebook)
- **Modèles entraînés** : 12
- **Hyperparamètres testés** : ~540 combinaisons
- **Temps d'exécution total** : ~5.4 heures (320 minutes)
- **Graphiques générés** : 7
- **Métriques calculées** : 4 (Accuracy, Precision, Recall, F1)

---

⭐ **Si ce projet vous a été utile, n'hésitez pas à lui donner une étoile !** ⭐

## 📞 Contact

Pour toute question ou suggestion, ouvrez une [issue](https://github.com/TsinjoNantosoa/learning-ai-assisted-development/issues) sur GitHub.

---

*Dernière mise à jour : Novembre 2025*
