Les fichiers de configuration .yml sont utilisés par pandoc pour créer les différents documents (pdf, présentation, gitbook).

:warning: **L'ensemble des chemins utilisés dans les fichiers de configuration.yml sont relatifs à la racine du projet MakeMD.**

## Métadonnées
Les fichiers .yml permettent créer les métadonnées d'un document telles que le titre, le nom des auteurs

```yml
---
author:
    - eonm
    - john doe
title: Documentation de MakeMD
---
```
## Données bibliographiques

Les fichiers de configuration .yml permettent aussi de préciser l'emplacement du fichier contenant les références bibliographiques à utiliser. Idem pour le fichier CSL.

```yml
---
bibliography: ./bib/bib.bib
csl: ./bib/style.csl
---
```

:warning: __Lorsque vous changer dans MakeMD l'emplacement du fichier contenant la bibliographie ou le fichier CSL, veillez aussi à bien procéder à ce changement dans le fichier de configuration .yml__

## Customisation des documents pdf avec latex

Pandoc utilise latex pour créer les documents pdf, il est donc possible d'utiliser latex pour changer la forme et le contenu des documents markdown.

### Configuration simple

__Préciser le type de document__

Le type de document (book, report, article) peut être précisé dans le fichier de configuration.

```yml
---
documentclass: book #report, memoir, article
classoption: twoside #oneside // permet de gérer les documents recto-verso
---
```

### Configuration avancée

Toutes les configurations avancées avec latex sont réalisées dans la section `header-includes`.

```yml
---
header-includes:
  - \usepackage[]{} #premier paquet latex
  - \usepackage[]{} #second paquet latex
  - ...
---
```

:warning: __Pour cette section, veillez à bien avoir les paquets latex nécessaires. Pour éviter les erreurs, vous pouvez installer l'ensemble des composants latex grâce au paquet `texlive-full`__

__Préciser la langue à utiliser__

```yml
---
header-includes:
  - \usepackage[french]{babel} # Le titre de la table des matières et les chapitres seront écrits en français
---
```

__Créer des liens hypertextes dans le document__

```yml
---
header-includes:
  - \usepackage[unicode=true]{hyperref}
---
```

__Ajouter un texte vertical dans la marge de chaque page contenant la date du jour__

```yml
---
header-includes: |
  \usepackage{fancyhdr}
  \pagestyle{fancy}
  \fancyhf{}
  \fancyhead[RE,RO]{\leftmark}
  \fancyfoot[CE,CO]{\thepage}
  \usepackage[all]{background}
  \backgroundsetup{color= black, position=current page.center, vshift=0.9\textwidth}
  \SetBgContents{\textbf{\sc MakeMD}, documentation de \it{MakeMD}, \today}
  \SetBgOpacity{1.0}
  \SetBgAngle{90.0}
  \SetBgScale{0.7}
---
```



