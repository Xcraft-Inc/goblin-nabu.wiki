# Nabu tools

*goblin-nabu* contient un service d'application qui fonctionne en ligne de commande.

Cette application permet d'extraire les messages d'une ou plusieurs applications goblin, d'importer les messages sur un serveur nabu-thrall, et finalement de produire des fichiers JSON pour le traducteur, et pour le développeur.

Les traductions peuvent être ensuite réimportée une fois le fichier JSON complété.

On peut alors produire le fichier de ressource pour chaque application, contenant le cache des traductions.

## Configuration de l'application

Voir l'application `nabu-tools` dans le bundle goblin.

## Processus d'utilisation

Il est important de faire le processus dans l'ordre suivant :

`extraction` → `traduction` → `packing`

On peut répéter ce processus au fil du développement.

Pour effectuer les commandes suivantes, positionnez-vous dans le dossier du bundle goblin avec votre shell 🐚 préféré.

### Extraction 🎞️

Pour créer les fichiers `[appName]` à la racine du bundle :

```
node . --app=nabu-tools --extract
```

- `[AppName].json` fichier à compléter pour le traducteur
- `dev-[AppName].json` fichier de debug pour contrôler le travail de l'extracteur

### Traduction 🎏

Effectuez cette étape une fois que le traducteur à compléter le fichier `[AppName].json`. La commande suivante va reprendre le fichier à la racine du bundle.

```
node . --app=nabu-tools --translate
```

Si le fichier `[AppName].json` existe, les traductions complétées seront ajoutées sur le serveur de traductions et disponible pour la création des fichiers de cache (pack).

### Packing des ressources 📦

Vous pouvez alors (re)construire les fichiers `translations.json` dans les dossiers de ressources de chaque application.

```
node . --app=nabu-tools --pack
```

## Attention ⚠️, ne faites pas n'importe quoi

Il est formellement interdit de directement modifier les fichiers `translations.json` qui sont contenus dans les dossiers de ressource des applications. Le traducteur doit forcément adapter le fichier `[AppName].json` situé à la racine du bundle goblin, ou alors utiliser l'interface graphique Nabu en travaillant avec le serveur nabu-thrall.