# WIP - Cette page est dédiée à l'approche type collaborative filtering choisie par l'équipe E. Moll, F. Oru, etc.

## Présentation générale

Notre équipe (composée de F. Oru, C. Charon, E. Moll & A. Mbogol Touye) a choisi de traiter cette problématique avec une approche de type _Collaborative Filtering_. Il s'agit d'une approche se basant uniquement l'historique de consommation (i.e. le visionnage de keaks).
Les caractéristiques propres aux produits (type de contenu, tags, etc.) ou aux utilisateurs (informations personnelles) ne sont donc pas utilisées par les modèles.

## Points Techniques
Les détails techniques présentés ci-dessous se baseront sur les travaux réalisés durant l'atelier et regroupés (essentiellement) dans le notebook _"Equipe_MF_Keakr.ipynb"_.

### Pre-processing

La première étape du pre-processing a été de filtrer les utilisateurs et keaks. Le but est de se concentrer sur les keaks et utilisateurs ayant le plus d'historique (utilisateurs les plus actifs, keaks les plus regardés). Cela permet de réduire les dimensions des données utilisées et augmenter leur densité (plus d'informations sur la partie modèle). Quelques nettoyages de données ont aussi été réalisés, sans intérêts particuliers vis-à-vis de la solution envisagée.
L'ensemble de ces étapes ont été réalisée dans le notebook _"FO_Notebook.ipynb"_ (cellule [59]).

La seconde étape essentielle en vue de notre approche a été de générer un feedback utilisateur explicite à partir des informations de visionnage. Un feedback explicite est un retour utilisateur consternant sa satisfaction (notes, like/dislike, etc.). Compte tenu du peu de feedback explicite présents dans les données nous avons converti le temps de visionnage en note : 
* 1 ⭐ : 0 à 24% de taux de visionnage
* 2 ⭐ : 25 à 49% de taux de visionnage
* 3 ⭐ : 50 à 74% de taux de visionnage
* 4 ⭐ : 75 à 99% de taux de visionnage
* 5 ⭐ : 100% de taux de visionnage

Dans la même optique d'estimation d'un retour utilisateur, nous avons pris en compte les multiples visionnages possibles (une vidéo regardée qu'à 25% après plusieurs visionnages ne signifie pas que l'utilisateur n'aime pas le contenue). Pour cela nous avons conservé le temps maximum de visionnage pour chaque couple utilisateur-keak. De même, toute vidéo _likée_, partagée, ou commentée a été assignée à une note de 5⭐.

### Solution technique et modèle(s)
La solution retenue dans cet atelier par notre équipe a été une décomposition matricielle.

Le principe de cette famille d'algorithmes est de venir transformer une matrice utilisateurs*produits en plusieurs sous-matrices. Ces sous-matrices calculées permettent ensuite de prédire les meilleurs produits pour chaque utilisateur. 

Pour créer ces matrices plusieurs techniques sont possibles (ALS, SVD, NMF, etc.). Nous avons choisi une décomposition matricielle "SVD" pour les raisons suivantes : 

* Une implémentation déjà réalisée dans le package "Surprise"
* De bons résultats théoriques (voir [benchmarks](http://surpriselib.com/))
* Un temps de calcul relativement rapide (voir [benchmarks](http://surpriselib.com/))

Rappel : La partie de l'atelier dédiée à la création d'une solution n'était que d'une après-midi. Le temps de calcul était donc un facteur important !

C'est dans l'optique d'utiliser cette librairie que nous avons procédés à la transformation des données de visionnage en retours explicites.

Les faiblesses de cette approche : 
* Cette technique suppose des retours utilisateurs explicites (notes, like/dislikes, etc.). Or, sur l'application Keakr, les retours explicites sur les keaks sont loin d'être systématiques.
* L'approche de décomposition matricielle nécessite généralement une matrice utilisateurs*produits plutôt dense. C'est rarement le cas sur les plateformes en lignes (milliers/millions de produits et utilisateurs).

### Évaluation

L'évaluation du modèle a été faite sur le dataset de test (données de 2022).
Pour chaque couple utilisateur-keak du dataset de test nous avons comparé le temps de visionnage (rééchelonné) à la prédiction réalisée par le modèle pour ce même couple utilisateur-keak.

Les résultats ont montré une RMSE de 1.5 environ. Cela signifie que le modèle prédit avec une erreur moyenne de 1.5⭐.
Sachant que dans notre cas les notes vont de 1 à 5⭐ ce score est donc plutôt moyen.

## Conclusions, Pistes d'amélioration & Liens divers

En conclusion, les premiers résultats restent assez mitigés mais restent à relativiser vis-à-vis du temps disponible et du choix simpliste de notes utilisées comme retour utilisateur.
Les améliorations possibles pour cette méthode devraient se concentrer en priorité sur la création d'une meilleure mesure de retour utilisateur. 
D'autres approches, utilisant seulement les données de consommation pourraient aussi s'envisager, tel que les approches à base de LSTM.

Voici la documentation officielle de la librairie python utilisée pour les modèles : http://surpriselib.com/

