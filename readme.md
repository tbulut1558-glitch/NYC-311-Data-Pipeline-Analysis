NYC 311 : Ingénierie et Analyse de Données Massives (SQL & Python)

Présentation du Projet
Ce projet traite de l'analyse de plus de 10 millions de requêtes de services (appels au 311) de la ville de New York. L'objectif était de transformer un dataset massif et "sale" en une base de données structurée pour extraire des insights stratégiques sur la vie urbaine.

Stack Technique
Langages : Python, SQL.

Bibliothèques Python : Pandas (Data Wrangling), Matplotlib (Visualisation), SQLite3 (Gestion de base de données).   

Étape 1 : Data Wrangling & Optimisation (Python)
Le défi majeur était la taille du fichier (plus de 3 Go).

Optimisation de la mémoire : Réduction de l'empreinte mémoire de 80% (de 3.3 Go à 619 Mo) en optimisant les types de données.

Nettoyage : Traitement des 478 000 valeurs manquantes dans la colonne 'City' et suppression des colonnes inutiles.

Feature Engineering : Conversion des dates (strings) en objets datetime pour analyser les tendances temporelles.

Étape 2 : Analyse Relationnelle (SQL)
Après le nettoyage, les données ont été migrées vers une base de données SQLite pour une analyse plus robuste.

Requêtes Complexes : Utilisation de GROUP BY et ORDER BY pour identifier les problématiques majeures par ville.

Indicateurs de Performance (KPI) : Analyse du taux de résolution des plaintes et distribution des statuts (Open/Closed).

Résultats Clés
Top Plaintes : Les problèmes de "Illegal Parking" et "Noise - Residential" sont les plus fréquents.

Saisonnalité : Le volume de plaintes atteint son maximum en octobre.

Rythme Hebdomadaire : Le lundi est la journée la plus chargée, tandis que le samedi enregistre le moins de signalements.

Compétences Démontrées 
Capacité à manipuler des Big Data.

Maîtrise du pipeline ETL (Extract, Transform, Load).

Double expertise en scripting Python et requêtage SQL.