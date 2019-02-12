# Les variables d'environnement

Pour éviter de dévoiler ses clés d'API dans un fichier de configuration, il est possible d'utiliser à la place des variables d’environnement.

Dans notre cas, la clé d'API de Zotero pourra être remplacée par la variable d'environnement suivante dans le champ  Zotero API Key : `$ZOTERO_API_KEY`

Le contenu de la variable d’environnement `$ZOTERO_API_KEY` devra ensuite être défini dans le fichier `~/.bashrc` en y rajoutant la ligne de code suivante :
```sh
export ZOTERO_API_KEY="c34bf3ba5da5baa88c9f5dbcd78f3dc43ccc2fad"
```
Le fichier `~/.bashrc` doit être rechargé pour que les modifications prennent effet immédiatement.

```sh
source ~/.bashrc
```
Les variables d'environnement sont ensuite accessibles depuis n'importe quel shell ainsi que depuis MakeMD.

```sh
echo $ZOTERO_API_KEY
# c34bf3ba5da5baa88c9f5dbcd78f3dc43ccc2fad
```