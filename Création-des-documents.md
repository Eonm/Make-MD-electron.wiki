## Créer son projet

Les projets MakeMD sont créés depuis l'écran d’accueil du logiciel.

Après avoir créé un nouveau projet avec MakeMD, les fichiers markdown doivent être placés dans le dossier `./md/` situé à la racine du projet.

## Créer des documents

Make MD permet de créer des pdf, des présentations (reveal.js) ainsi que des gitbook.

### Ordre de création des documents

Par défaut MakeMD concatène par ordre alphabétique les documents markdown pour ne former qu'un seul fichier de sortie.

### Créer des documents individuels

Pour le format pdf, il est possible de créer pour chaque fichier d'entrée un fichier de sortie en utilisant l'option _Create file individually_. Dans ce cas précis, MakeMD utilisera, en plus des [fichiers de configuration](../Fichiers-de-configuration-.yml) .yml, les métadonnées présentes dans les entêtes de chaque fichier markdown lors de la création des documents. Il est ainsi possible de spécifier pour chaque document un titre et un auteur spécifiques.

```md
---
title: Documentation de MakeMD
author: eonm
---

Lorem ipsum dolor sit amet, consectetur adipisicing elit.
sed eiusmod tempor incididunt ut labore et dolore magna aliqua

```

