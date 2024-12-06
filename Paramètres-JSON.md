# Toutes les configurations de base JSON de MayoMusic
Vous retrouverez ici toutes les configurations de base avec exemple de chaque donnée qui est nécéssaire au bon fonctionnement de l'application MayoMusic.

## Album JSON
Les albums ont besoin d'un certain paramétrage JSON pour fonctionner correctement.

Emplacement:
```
<Dossier Musique>/MayoMusic/<Nom de l'album>/setting.json
```
Exemple\*:
```sh
# Windows
C:\Users\Mayo\Music\MayoMusic\Flume\setting.json
# macOS
/Users/mayo/Music/MayoMusic/Flume/setting.json
# Linux
--------
```
\* À noter que l'emplacement de stockage des albums peut être changé dans les paramètres.

### Prototype
```json
{
   "cover": "path/to/cover",
   "author": [
        "list",
        "of",
        "authors"
   ],
   "order": [
        "music",
        "order",
        "of",
        "album"
   ]
}
```

### Exemple
```json
{
  "cover": "cover.jpeg",
  "author": [
    "Äel",
    "Norah"
  ],
  "order": [
    "Flume.m4a"
  ]
}
```

## MayoMusic Parameters JSON
Les paramètres de base de l'application.

Emplacement:
```
<UserData>/mayomusic/MayoMusicSettings/settings.json
```
Exemple\*:
```sh
# Windows
%AppData%\mayomusic\MayoMusicSettings\settings.json
# macOS
/Users/mayo/Library/Application Support/mayomusic/MayoMusicSettigs/settings.json
# Linux
----------
```
\* Chemin d'accès non modifiable

### Prototype
```json
{
  "settings": {
    "savePath": "Path/to/Music/Folder"
  },
}
```
### Exemple
```json
{
  "settings": {
    "savePath": "/Users/mayo/Music/MayoMusic"
  },
}
```