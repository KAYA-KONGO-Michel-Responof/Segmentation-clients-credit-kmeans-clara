# Segmentation de clients de cartes de crédit (K-Means vs CLARA)

Projet d'apprentissage non supervisé : regrouper des clients de cartes de crédit en segments homogènes selon leur comportement (achats, retraits d'espèces, paiements, limite de crédit).

## Données

Kaggle, « Credit Card Dataset for Clustering » (fichier `CC GENERAL.csv`, 8 950 clients, 18 variables).
Le fichier n'est pas inclus dans ce dépôt : télécharge-le depuis Kaggle et place-le à côté du notebook.

## Démarche

1. Exploration : types, valeurs manquantes, distributions (variables très asymétriques)
2. Nettoyage : imputation par la médiane, transformation logarithmique des variables asymétriques, standardisation
3. Choix du nombre de segments : méthode du coude, silhouette, Davies-Bouldin
4. Comparaison de deux algorithmes : K-Means et CLARA (médoïdes)
5. Visualisation (ACP en 2D) et interprétation métier de chaque segment

## Résultats

- **Nombre de segments retenu : K = 7.** La silhouette est maximale à K=2 mais ce découpage est trop grossier ; Davies-Bouldin est minimal à K=7 (1,395).
- **Modèle retenu : K-Means**, meilleur que CLARA sur les trois métriques avec K=7 :

| Modèle | Silhouette | Davies-Bouldin | Calinski-Harabasz |
|---|---|---|---|
| K-Means | 0,228 | 1,395 | 1903 |
| CLARA | 0,186 | 1,666 | 1682 |

- **Sept segments interprétés** :

| Segment | Part | Profil | Action suggérée |
|---|---|---|---|
| 0 | 23 % | Utilisateurs de cash, sans achats | Inciter à l'achat par carte, surveiller le risque |
| 1 | 10 % | Clients dormants | Campagne de réactivation |
| 2 | 13 % | Gros utilisateurs en crédit renouvelable | Surveiller le risque, proposer un rééchelonnement |
| 3 | 16 % | Gros acheteurs | Fidéliser, offres premium |
| 4 | 18 % | Acheteurs en paiements échelonnés | Offres de paiement en plusieurs fois |
| 5 | 5 % | Clients récents | Parcours d'accueil |
| 6 | 15 % | Acheteurs ponctuels modérés | Encourager un usage régulier |

## Limites

- La silhouette reste modeste (environ 0,23) : les segments se recouvrent en partie.
- Les données sont un instantané sur 6 mois, sans suivi dans le temps ni information de rentabilité ou de défaut de paiement : les actions proposées sont des hypothèses à valider.

## Lancer le projet

```bash
pip install -r requirements.txt
jupyter notebook Segmentation_clients_KMeans_CLARA.ipynb
```

Le notebook peut aussi être ouvert directement dans Google Colab.

## Outils

Python, pandas, NumPy, scikit-learn, scikit-learn-extra (CLARA), Matplotlib, Seaborn
