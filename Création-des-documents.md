## Créer son projet

Les projet MakeMD sont créer depuis l'écran d’accueil du logiciel.

Après avoir créer un nouveau projet avec MakeMD les fichiers markdown doivent êtres placés dans le dossier `./md/` situé à la racine du projet.

## Créer des documents

Make MD permet de créer des pdf, des présentation (reveal.js) ainsi que des gitbook.

### Ordre de création des documents

Par défaut MakeMD concatène par ordre alphabétique les documents markdown pour ne former qu'un seul fichier de sortie. Il est néanmoins possible, pour le format pdf, de générer pour chaque fichier markdown un fichier pdf différent. Il s'agît de l'option : Create file individualy. Dans ce cas précis MakeMD utilisera, en plus du [fichier de configuration](../Fichiers-de-configuration-.yml) .yml, les métadonnées présentes dans les entêtes de chaque fichier markdown pour créer les différents documents. Il est ainsi possible de spécifier en entête de chaque fichier le titre et l'auteur du document.

```md
---
title: Documentation de MakeMD
author: eonm
---
```

