# CVRIE : détection de pneumonie par apprentissage supervisé

Projet scolaire de Machine Learning (Epitech Nancy), réalisé en binôme. **Ce dépôt contient uniquement la partie supervisée, que j'ai réalisée.** La partie non supervisée (regroupement de témoignages de patients), travail de mon binôme, n'est pas incluse.

## Présentation

Un notebook prépare des images médicales, compare des modèles classiques et évalue le modèle retenu sur un jeu de test indépendant.

## Problématique

Distinguer des images normales d'images présentant une pneumonie, en limitant les pneumonies non détectées.

## Objectif

Construire une chaîne complète : exploration, prétraitement, entraînement, comparaison, évaluation.

## Fonctionnalités

- Chargement et contrôle des images (1 063 normales, 1 050 avec pneumonie pour l'entraînement) ;
- redimensionnement en 64 × 64, niveaux de gris et normalisation entre 0 et 1 ;
- séparation stratifiée : 80 % entraînement, 20 % validation ;
- régression logistique, Random Forest et essai d'un SVM linéaire ;
- exactitude, précision, rappel, F1-score, log loss et matrices de confusion.

## Technologies

Python, OpenCV, NumPy, scikit-learn, Matplotlib, Jupyter.

## Architecture

```text
Images → prétraitement → vecteurs de 4 096 pixels → entraînement / validation
       → comparaison des modèles → évaluation finale sur 513 images de test
```

## Mon rôle

La totalité de la partie supervisée : préparation des données, modèles, évaluation et analyse.

## Résultats

| Métrique (validation) | Régression logistique | Random Forest |
|---|---:|---:|
| Exactitude à l'entraînement | 98,17 % | 98,22 % |
| Exactitude en validation | 87,71 % | **89,60 %** |
| Précision (pneumonie) | **86,57 %** | 86,09 % |
| Rappel (pneumonie) | 89,05 % | **94,29 %** |
| F1-score (pneumonie) | 87,79 % | **90,00 %** |
| Log loss | 0,3124 | **0,2495** |

Random Forest sur le jeu de test : **92,59 % d'exactitude**, **95,70 % de rappel** sur la classe pneumonie (245 sur 256).

## Capture d'écran

![Matrice de confusion finale](matrice-confusion.png)

## Difficultés rencontrées et solutions

| Difficulté | Solution |
|---|---|
| Images de tailles différentes | Redimensionnement à une taille commune |
| Trois canaux de couleur redondants | Conversion en niveaux de gris après vérification qu'ils sont identiques |
| Surapprentissage probable (écart d'environ 10 points pour la régression logistique) | Comparaison avec une Random Forest et suivi des métriques de validation |
| SVM linéaire sans convergence | Modèle écarté de la comparaison |

## Installation

```bash
python -m venv .venv
source .venv/bin/activate      # Windows : .venv\Scripts\activate
pip install -r requirements.txt
```

## Utilisation

Le jeu de données **n'est pas fourni**, et les aperçus de radiographies ont été retirés de cette copie du notebook. Placez les images ainsi :

```text
imgDataset/
├── Training/{normal,pneumonia}/
└── Testing/{normal,pneumonia}/
```

Puis lancez `jupyter notebook Supervised.ipynb` et exécutez les cellules dans l'ordre. Ces instructions sont déduites du notebook et n'ont pas été rejouées sur une machine neuve.

## Limites

Un seul jeu de données, une seule séparation entraînement / validation, structure spatiale des images non exploitée, aucune validation externe. **Ce travail n'est pas un outil de diagnostic médical.**

## Perspectives d'amélioration

- Validation croisée et réglage des hyperparamètres ;
- réseau de neurones convolutif ;
- évaluation sur un jeu de données externe ;
- ajustement du seuil de décision selon le rappel visé.
