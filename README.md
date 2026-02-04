# First DataProjet : Analyse et Prédiction de la Qualité des Animes
**Étudiante :** Arianne MALTA

## Concept du projet
Ce projet a été réalisé dans le cadre d'un apprentissage de la Data Science. L'objectif est de transformer une liste personnelle d'animes en une base de données propre, d'en tirer des conclusions visuelles et de tester une Intelligence Artificielle.

## Installation et Utilisation
Pour exécuter ce projet sur votre ordinateur :

1. **Prérequis** : Avoir installé Anaconda.
2. **Bibliothèques nécessaires** :
   Les outils suivants ont été utilisés : `pandas`, `matplotlib`, `seaborn`, `wordcloud` et `scikit-learn`.
3. **Lancement** :
   - Placer le fichier `animes.csv` dans le même dossier que le notebook.
   - Ouvrir le Notebook et lancer les cellules dans l'ordre.

## Étape 1 : Nettoyage des données (Data Cleaning)
Le fichier d'origine présentait des doublons et des espaces inutiles. 
- Utilisation de la fonction `strip()` pour nettoyer le texte.
- Suppression des doublons.
- Remplacement des valeurs manquantes par "Non spécifié".

## Étape 2 : Analyse et Visualisation
J'ai créé un graphique et un wordcloud pour mieux comprendre ma collection :
- **Top 20 des Animes** : Un graphique à barres classant les animes par note globale.
- **Nuage de Mots (Wordcloud)** : Une image montrant les genres les plus fréquents. Plus le mot est gros, plus le genre est présent dans ma liste.

## Étape 3 : Intelligence Artificielle
Il était question de mettre en place un modèle de **Classification**.
- **Objectif** : Prédire si un anime sera un "Succès" (Note ≥ 7/10).
- **Résultat** : Je n'ai pas réussi car j'ai pas encore assez de notion et le code que je réalisais ne fonctionnait pas.

## Contenu du dossier
- `Notebook.ipynb` : Le code source Jupyter.
- `animes.csv` : Les données d'origine.
- `Clean_Dataset.csv` : Les données propres exportées.
- `Graphique.png` : Le graphique à barre.
- `Wordcloud.png` : Le nuage de mots.
- `README.md` : Ce document d'explication.