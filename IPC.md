Vous retrouverez ici toute les informations sur les échanges IPC entre le back-end et le front-end.

Les IPC sont des requêtes en EventListener ou WebSocket.

# ALBUM
## Demande d'album
```
EVENT: request.albums
```
Demande la liste des albums. 

Cette demande renvoi un évènement `response.albumsList`.

## Liste de albums
```
EVENT: response.albumsList
```
Envoi la liste des albums disponible dans le dossier des albums.

#### Data Prototype
```json
[
   {
      "title": "Titre de l'album",
      "path": "Chemin/vers/l'album",
      "author": "liste des auteur.e"
   },
   ...
}
````
#### Exemple
```json
[
   {
      "title": "Flume",
      "path": "Users/mayo/Music/MayoMusic/Flume",
      "author": "Äel,Norah"
   },
   ...
}
```
# MUSIQUE
## Demande la liste des musiques d'un album
```
EVENT: request.musics
```
DATA
```json
"Nom de l'album"
```
Demande la liste des musiques de l'album demandé.

Renvoi un évènement `response.musicsList`.

## Liste des musiques
```
EVENT: response.musicsList
```
Envoi la liste de musique de l'album demandé.

#### Prototype
```json
{
   "order": [
      "Liste",
      "Des",
      "Musiques"
   ]
}
```
#### Exemple
```json
{
   "order": [
      "Flume.m4a"
   ]
}
```

# PLAYER
## Jouer une musique
```
EVENT: 
```