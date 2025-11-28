# Guide de Déploiement Git/GitHub

## 📦 Structure du Projet Finale

```
20newsgroups_text_classification/
│
├── README.md                                    # Documentation principale
├── LICENSE                                      # Licence MIT
├── .gitignore                                   # Fichiers à exclure de Git
├── requirements.txt                             # Dépendances Python
├── 20newsgroups_classification_complete.ipynb   # Notebook principal
│
├── models/                                      # 15 modèles entraînés (.joblib)
│   ├── TF_IDF_SVM.joblib                       # ⭐ Meilleur modèle
│   └── ... (autres modèles)
│
├── results/                                     # Résultats et visualisations
│   ├── pipelines_comparison.csv                # Comparaison des 12 pipelines
│   ├── best_hyperparameters.json               # Hyperparamètres optimaux
│   ├── best_model_classification_report.txt    # Rapport détaillé
│   └── *.png                                    # 8 graphiques
│
└── docs/                                        # Documentation additionnelle (vide pour l'instant)
```

## 🚀 Commandes pour Pousser sur GitHub

### Option 1 : Créer un Nouveau Repository

```bash
# 1. Se positionner dans le dossier du projet
cd c:\Projects\classification_dimage\20newsgroups_text_classification

# 2. Initialiser Git
git init

# 3. Ajouter tous les fichiers
git add .

# 4. Premier commit
git commit -m "Initial commit: 20 Newsgroups text classification project with 76% F1-score"

# 5. Créer une branche main (si nécessaire)
git branch -M main

# 6. Ajouter le remote (remplacer USERNAME par votre nom d'utilisateur GitHub)
git remote add origin https://github.com/TsinjoNantosoa/20newsgroups-text-classification.git

# 7. Pousser vers GitHub
git push -u origin main
```

### Option 2 : Ajouter au Repository Existant

```bash
# 1. Se positionner dans le repository existant
cd c:\Projects\classification_dimage

# 2. Copier le dossier dans le repository (si pas déjà fait)
# Le dossier est déjà dans classification_dimage/

# 3. Ajouter les nouveaux fichiers
git add 20newsgroups_text_classification/

# 4. Commit
git commit -m "Add 20 Newsgroups text classification project (76% F1-score, 12 pipelines)"

# 5. Push
git push origin main
```

## 📝 Créer le Repository sur GitHub

### Via l'interface web :

1. Aller sur https://github.com/new
2. **Repository name** : `20newsgroups-text-classification`
3. **Description** : "Text classification on 20 Newsgroups dataset - 12 ML pipelines compared - Best: TF-IDF + SVM (76% F1-score)"
4. **Public** ou **Private** (selon votre choix)
5. **Ne pas** initialiser avec README (on a déjà le nôtre)
6. Cliquer sur **Create repository**
7. Suivre les instructions "push an existing repository"

## 🏷️ Tags Suggérés

Ajoutez ces topics sur GitHub pour améliorer la visibilité :

```
machine-learning
text-classification
nlp
scikit-learn
natural-language-processing
20newsgroups
tfidf
svm
python
jupyter-notebook
data-science
```

## 📊 Fichiers Importants

### ✅ Inclus dans Git :
- ✅ README.md (documentation)
- ✅ LICENSE (MIT)
- ✅ .gitignore (exclusions)
- ✅ requirements.txt (dépendances)
- ✅ Notebook .ipynb (code principal)
- ✅ models/*.joblib (modèles entraînés - **86 MB total**)
- ✅ results/* (résultats et graphiques)

### ⚠️ Considérations sur la Taille

**Taille totale estimée** : ~90-100 MB

Si GitHub refuse le push (limite 100 MB pour fichiers individuels) :

#### Solution 1 : Git LFS (Large File Storage)
```bash
# Installer Git LFS
git lfs install

# Tracker les fichiers .joblib
git lfs track "*.joblib"

# Ajouter .gitattributes
git add .gitattributes

# Commit et push normalement
git add .
git commit -m "Add models with Git LFS"
git push origin main
```

#### Solution 2 : Exclure les modèles lourds
Décommentez dans `.gitignore` :
```
# models/*.joblib
```

Puis créez un fichier `models/README.md` avec instructions pour télécharger ou ré-entraîner.

## 🎯 Checklist Avant Push

- [ ] README.md complet et à jour
- [ ] LICENSE présent (MIT)
- [ ] .gitignore configuré
- [ ] requirements.txt à jour
- [ ] Notebook exécuté avec tous les outputs
- [ ] Résultats (CSV, JSON, PNG) présents
- [ ] Modèles .joblib inclus (ou instructions pour les obtenir)
- [ ] Pas de fichiers sensibles (mots de passe, clés API)
- [ ] Pas de données personnelles

## 📈 Après le Push

### 1. Ajouter une Description
Sur GitHub, ajoutez une description courte :
> "Machine Learning text classification on 20 Newsgroups: 12 pipelines compared. Best model: TF-IDF + SVM (76% F1-score, 5.7% overfitting). Complete analysis with visualizations."

### 2. Ajouter les Topics
Cliquez sur l'icône ⚙️ à côté de "About" et ajoutez les topics suggérés ci-dessus.

### 3. Créer une Release (optionnel)
```bash
git tag -a v1.0.0 -m "Version 1.0.0 - Initial release with 12 ML pipelines"
git push origin v1.0.0
```

### 4. Activer GitHub Pages (optionnel)
Si vous voulez publier les visualisations :
- Settings → Pages → Source: main branch / docs folder

## 🔗 Liens Utiles

- **Documentation Git** : https://git-scm.com/doc
- **GitHub Guides** : https://guides.github.com/
- **Git LFS** : https://git-lfs.github.com/
- **Markdown Guide** : https://www.markdownguide.org/

## 💡 Commandes Git Utiles

```bash
# Voir le statut
git status

# Voir l'historique
git log --oneline

# Voir les fichiers trackés
git ls-files

# Voir la taille du repository
git count-objects -vH

# Annuler le dernier commit (avant push)
git reset --soft HEAD~1

# Mettre à jour le remote
git remote set-url origin https://github.com/TsinjoNantosoa/nouveau-repo.git
```

---

**Bon push ! 🚀**
