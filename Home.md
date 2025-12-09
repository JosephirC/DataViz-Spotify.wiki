# Document de cadrage – Projet Data Visualisation Spotify avec D3.js

Université Lyon 1 - Master 2 - Visualisation Interactive de Données (2025-2026)

Youssef ABIDA p2024398

Nathan Corroller p2208035

Arthur YVARS p2006219

--- 

## Problème abordé et besoin

Les plateformes de streaming comme Spotify publient des classements de type « Top 50 » par pays, mais ces listes sont difficiles à comparer entre elles et ne permettent pas de comprendre facilement les grandes tendances musicales mondiales. Un utilisateur curieux ne voit qu’un classement local, sans savoir comment se situent les autres pays, ni comment les caractéristiques musicales des hits évoluent dans le temps.

Notre projet vise à répondre à ce besoin en proposant une visualisation interactive des titres du Top 50 Spotify par pays, continents et grandes régions du monde. Nous nous concentrons sur quelques indicateurs musicaux clés – BPM (tempo), danceability et volume d’écoutes – afin de mettre en évidence des tendances culturelles, géographiques et temporelles. L’objectif est d’offrir un outil simple à manipuler qui permette de passer d’une vue d’ensemble mondiale à des analyses plus fines par pays ou période.

## Public cible et tâches

La visualisation s’adresse en priorité à des personnes intéressées par la musique et les données : étudiants et étudiantes en data/data-visualisation, amateurs de musique curieux de comparer les pays, ainsi qu’à des journalistes ou créateurs de contenu cherchant à illustrer des tendances musicales globales. Le projet reste accessible à un public plus large, grâce à des interactions simples et à des représentations visuelles familières.

Nous identifions trois tâches principales que notre visualisation doit permettre de réaliser :

### Tâche 1 – Comparer la place des pays dans les tops Spotify.
Permettre à l’utilisateur de voir quels pays contribuent le plus aux écoutes des titres du Top 50 mondial, et de comparer plusieurs pays ou régions entre eux. Cette tâche est centrale pour répondre à la question « où écoute-t-on le plus ces titres ? » et visualiser les déséquilibres géographiques.

### Tâche 2 – Analyser l’évolution des caractéristiques des hits dans le temps.
Offrir une vue temporelle de l’évolution des métriques musicales (BPM, danceability, volume d’écoutes) entre plusieurs années, à l’échelle mondiale ou pour un pays donné. Cette tâche permet de comprendre si, par exemple, les hits deviennent plus rapides, plus “dansables” ou plus écoutés au fil des années.

### Tâche 3 – Étudier les familles de morceaux assimilables à des genres musicaux.
Visualiser comment la part des principales “familles” de morceaux évolue selon les années et/ou les régions. Ces familles seront obtenues par un clustering (par exemple k-means) sur les caractéristiques audio Spotify (tempo, danceability, energy, loudness, etc.), que nous interpréterons comme des genres ou sous-genres musicaux. Cette tâche répond à la question : « quels types de morceaux dominent les tops à un moment donné ? » et complète les métriques audio en donnant une lecture plus claire des tendances.

## Organisation du groupe

- Communication : Nous utilisons principalement Discord pour communiquer dans le groupe car nous y sommes familier. 
- Code :  Notre projet est disponible sur github à l’adresse suivante : https://github.com/JosephirC/DataViz-Spotify
- Documentation : Le Wiki GitHub du projet sera utilisé comme documentation pour le rendu du document de cadrage ainsi que le livrable final.

Nous travaillerons la plupart du temps à distance tout en se tenant informés des changements et améliorations.

## Esquisses et Maquettes

#### Comparaison entre pays :
![1](/pics/1.png)
#### Comparaison des métriques retenues :
![2](/pics/2.png)
#### Comparaison des genres les plus écoutés selon les années :
![3](/pics/3.png)
