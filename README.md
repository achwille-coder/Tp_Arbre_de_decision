
##  Présentation du Projet
Ce projet s'inscrit dans le cadre d'un partenariat avec **MedTech Solutions**. L'objectif est de développer un modèle d'intelligence artificielle capable d'aider les oncologues à diagnostiquer les tumeurs du sein (Malignes vs Bénignes) à partir de mesures morphologiques issues de biopsies.

### Objectifs Business
* **Performance :** Dépasser le seuil de 80% de précision du système actuel.
* **Sécurité :** Maximiser le Rappel (Recall) pour éviter de rater des tumeurs malignes (Faux Négatifs).
* **Interprétabilité :** Fournir un modèle "Boîte Blanche" dont les décisions sont auditables par le personnel médical.

### 1. Analyse Exploratoire 
* Visualisation des corrélations entre les 30 caractéristiques (Radius, Texture, Perimeter, Area, etc.).
* Identification des variables clés liées à la géométrie cellulaire.

### 2. Prétraitement
* Nettoyage des données et vérification des valeurs manquantes.
* Découpage des données : **80% Entraînement / 20% Test**.
* Utilisation d'un `random_state=42` pour garantir la reproductibilité des résultats.

### 3. Modélisation & Comparaison
Nous avons entraîné et comparé trois variantes du `DecisionTreeClassifier` :
1.  **Modèle Gini (max_depth=3)** : Rapide et efficace pour une première approche.
2.  **Modèle Entropie (max_depth=3)** : Optimise le gain d'information.
3.  **Modèle Complet (sans limite)** : Utilisé comme témoin pour analyser le **surapprentissage (overfitting)**.

### Analyse des Erreurs (Matrice de Confusion)
La matrice de confusion révèle que le modèle est extrêmement robuste. Les rares erreurs sont principalement des **Faux Positifs**, ce qui, dans un contexte médical, est une erreur de "précaution" moins grave qu'un oubli de tumeur maligne.


### Importance des Caractéristiques
Le modèle a automatiquement identifié les facteurs les plus critiques pour le diagnostic :
1.  **Points concaves (worst)**
2.  **Périmètre (worst)**
3.  **Rayon (worst)**

### Visualisation de l'Arbre
L'arbre de décision a été visualisé pour permettre aux médecins de comprendre le cheminement logique de l'IA (ex: *"Si le périmètre est > X et que les points concaves sont > Y, alors le risque de malignité est de Z%"*).


## Recommandations au Client
1.  **Déploiement :** Intégrer le modèle comme outil d'assistance au diagnostic (CAD).
2.  **Sécurité :** Maintenir une validation humaine finale, le modèle servant de "second regard" ultra-performant.
3.  **Évolutivité :** Envisager l'ajout de techniques d'*Ensemble Learning* (Random Forest) pour stabiliser encore davantage le Rappel sur des datasets plus volumineux.

