Vous retrouverez ici toute les informations sur les échanges IPC entre le back-end et le front-end.

Les IPC sont des requêtes en EventListener ou WebSocket.

# ALBUM
## Demande d'album
```
EVENT: reqAlbums
SEND SIDE: Front-end
```
Demande la liste des albums. 

Cette demande renvoi un évènement `AlbumList`.

## Recharger les albums
```
EVENT: reloadAlbums
SEND SIDE: Front-end
```
Demande à recharger la liste des albums. Fait la même chose que `reqAlbums` mais permet, côté Front-end, de ne pas recharger la page.

Cette demande renvoi un évènement `AlbumList`.

## Liste de albums
```
EVENT: AlbumList
SEND SIDE: Back-end
```
Envoi la liste des albums disponible dans le dossier des albums.

#### Data Prototype
```json
[
   {
      "title": "Titre de l'album",
      "path": "Chemin/vers/l'album",
      "author": "liste des auteur.e",
      "cover": "image en Base64"
      "order": [
          "Liste",
          "Des",
          "Musiques"
      ]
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
      "author": "Äel,Norah",
      "cover": "data:image/png;base64,/9j/4AAQSk..."
      "order": [
          "Flume.m4a"
      ]
   },
   ...
}
```
# MUSIQUE
## Demande la liste des musiques d'un album
```
EVENT: reqMusics
SEND SIDE: Front-end
```
DATA
```json
"Nom de l'album"
```
Demande la liste des musiques de l'album demandé.

Renvoi un évènement `MusicList`.

## Liste des musiques
```
EVENT: MusicList
SEND SIDE: Back-end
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
SEND SIDE:
```