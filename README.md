# Segmentation de clients de cartes de crédit (K-Means vs CLARA)

Projet d'apprentissage non supervisé : regrouper des clients de cartes de crédit en segments homogènes selon leur comportement (achats, retraits d'espèces, paiements, limite de crédit).

## Données

Kaggle, « Credit Card Dataset for Clustering » (fichier `CC GENERAL.csv`, environ 9 000 clients, 18 variables).
Le fichier n'est pas inclus dans ce dépôt : télécharge-le depuis Kaggle et place-le à la racine du projet.

## Démarche

1. Exploration : types, valeurs manquantes, distributions
2. Nettoyage : imputation par la médiane, transformation logarithmique des variables asymétriques, standardisation
3. Choix du nombre de segments : méthode du coude, silhouette, Davies-Bouldin
4. Comparaison de deux algorithmes : K-Means et CLARA (médoïdes)
5. Visualisation (ACP en 2D) et interprétation métier de chaque segment

## Résultats

## Lancer le projet

```bash
pip install -r requirements.txt
jupyter notebook Segmentation_clients_KMeans_CLARA.ipynb
```

Le notebook peut aussi être ouvert directement dans Google Colab.

## Outils

Python, pandas, NumPy, scikit-learn, scikit-learn-extra (CLARA), Matplotlib, Seaborn
