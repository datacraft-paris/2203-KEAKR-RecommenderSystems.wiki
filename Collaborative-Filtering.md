# WIP - Cette page est dédiée à l'approche type collaborative filtering choisie par l'équipe E. Moll, F. Oru, etc.

## Présentation générale

Notre équipe (composée de F. Oru, C. Charon, E. Moll & A. Mbogol Touye) a choisi de traiter cette problématique avec une approche de type _Collaborative Filtering_. Il s'agit d'une approche se basant uniquement l'historique de consommation (i.e. le visionnage de keaks).
Les caractéristiques propres aux produits (type de contenu, tags, etc.) ou aux utilisateurs (informations personnelles) ne sont donc pas utilisées par les modèles.

## Points Techniques
Les détails techniques présentés ci-dessous se baseront sur les travaux réalisés durant l'atelier et regroupés (essentiellement) dans le notebook _"Equipe_MF_Keakr.ipynb"_.

### Pre-processing

1) WIP - Description étapes Notebook Fred (filtres utilisateurs/produits)
2) WIP - Score 1 à 5
3) WIP - Max & likes


### Solution technique et modèle(s)
La solution retenue dans cet atelier par notre équipe a été une décomposition matricielle.

Le principe de cette famille d'algorithmes est de venir transformer une matrice utilisateurs*produits en plusieurs sous-matrices. Ces sous-matrices calculées permettent ensuite de prédire les meilleurs produits pour chaque utilisateur. 

Pour créer ces matrices plusieurs techniques sont possibles (ALS, SVD, NMF, etc.). Nous avons choisi une décomposition matricielle "SVD" pour les raisons suivantes: 

* Une implémentation déjà réalisée dans le package "Surprise"
* De bons résultats théoriques (voir [benchmarks](http://surpriselib.com/))
* Un temps de calcul relativement rapide (voir [benchmarks](http://surpriselib.com/))

Rappel : La partie de l'atelier dédiée à la création d'une solution n'était que d'une après-midi. Le temps de calcul était donc un facteur important !

Les faiblesses de cette approche : 
* Cette technique suppose des retours utilisateurs explicites (notes, like/dislikes, etc.). Or, sur l'application Keakr, les retours explicites sur les keaks sont loin d'être systématiques.
* L'approche de décomposition matricielle nécessite généralement une matrice utilisateurs*produits plutôt dense. C'est rarement le cas sur les plateformes en lignes (milliers/millions de produits et utilisateurs).

### Évaluation

L'évaluation du modèle a été faite sur le dataset de test (données de 2022).
Pour chaque couple utilisateur-keak du dataset de test nous avons comparé le temps de visionnage (rééchelonné) à la prédiction réalisée par le modèle pour ce même couple utilisateur-keak.

Les résultats ont montré une RMSE de 1.5 environ. Cela signifie que le modèle prédit avec une erreur moyenne de 1.5⭐.
Sachant que dans notre cas les notes vont de 1 à 5⭐ ce score est donc plutôt moyen.

## Conclusions, Pistes d'amélioration & Liens divers

* WIP - C: Un résultat mitigé, à relativiser vis-à-vis du temps disponible
* WIP - P: Meilleur travail compréhension de la données (acte de likes et dislikes)
* WIP - L: Fournir lien sur la SVD /MF en général et doc Surprise

