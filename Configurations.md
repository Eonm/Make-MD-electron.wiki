# Modifier les fichiers de configuration

L'ensemble des fichiers de configuration sont situés dans le dossier `~/.config/MakeMD/`. Les fichiers présents dans ce répertoire peuvent être changés pour modifier le comportement de MakeMD.

## Restaurer la configuration par défaut

Pour restaurer la configuration par défaut, il suffit de supprimer le dossier `~/.config/MakeMD/`. Les fichiers de configuration seront automatiquement réinstallés au prochain démarrage de l'application.

Il est possible de ne restaurer que certains fichiers en procédant à leur suppression.

## Makefile

Le fichier Makefile est utilisé par le logiciel [make](https://fr.wikipedia.org/wiki/Make) pour créer l'ensemble des documents. Ce fichier peut être modifié pour changer la façon dont pandoc crée les documents.

## make-md.rc

Ce fichier contient les variables d’environnement qu'utilise par défaut MakeMD pour créer de nouveaux projets. 

Ces variables sont utilisées pour créer le fichier `.env` situé à la racine de chaque projet MakeMD. Elles servent également à créer les différents dossiers du projet (`./md/`, `./pdf/`, `./presentation/`, etc).

## Templates/

Le dossier Templates contient les [fichiers de configuration](../Fichiers-de-configuration-.yml) `.yml` qu’utilise pandoc pour générer les différents documents (présentation, pdf, gitbook).

Ces fichiers permettent de [modifier les métadonnées](../Fichiers-de-configuration-.yml) des documents (auteur, titre) ainsi que leur mise en forme (livre, article, rapport, profondeur de la table des matières).
