# Liste des données par étapes pour la toolbox

## Données d'entrées

1. Vidéos brut
2. Calibrations brut

## Étapes de la toolbox

1. Vidéos rangées
2. Vidéos tournées/mises à l'échelle
3. Points 2D pour l'ensemble des participants
4. Points 2D pour chaque participant
5. Calibrations intrinsèques
6. Calibrations totales
7. Points 3D

## Données par étapes:

### Video organised

SI Image: Dossier par caméra (nom du dossier = nom de la caméra) => nom image = numéro de la frame
Si Vidéo: nom vidéo = nom de la caméra

Pas de fichier de métadonnées

### Video formatted

SI Image: Dossier par caméra (nom du dossier = nom de la caméra) => nom image = numéro de la frame
Si Vidéo: nom vidéo = nom de la caméra

Fichier métadonnées: .hdf5 (nom fixe)

### Points 2D multi-subject

Format: .hdf5

dict["camera"]["frame"]["bbox"]["poi"] array[u, v, confiance] (3,)

### Points 2D mono-subject

Format: .hdf5

dict["camera"]["poi"] array[frame][u, v, confiance] (frame x 3)

### Calibration intrasèque

Format: .toml

[cam_01]
name = "M11139"
size = [ 1920.0, 1080.0]
matrix = [ [ 1237.0284339307132, 0.0, 951.8049061116914], [ 0.0, 1239.2592485704645, 528.5344016190471], [ 0.0, 0.0, 1.0]]
distortions = [ -0.13060079196920754, 0.13400864981470154, 0.00018961778799407008, -0.0010206183805026338]
fisheye = false

### Calibration totale

Format: .toml

[cam_01]
name = "M11139"
size = [ 1920.0, 1080.0]
matrix = [ [ 1237.0284339307132, 0.0, 951.8049061116914], [ 0.0, 1239.2592485704645, 528.5344016190471], [ 0.0, 0.0, 1.0]]
distortions = [ -0.13060079196920754, 0.13400864981470154, 0.00018961778799407008, -0.0010206183805026338]
rotation = [ 0.9618561526427922, 1.5294483485830126, 0.5242193500626191]
translation = [ -0.6270525677142821, -0.486046176284735, 1.664813522720072]
fisheye = false

### Points 3D

Points 3D: format .c3d
=> Convertisseur .hdf5/.trc

## Métadonnées
Métadonnées: Métadonnées[i-1] + Ajout: paramètres étape i

# Idée fichiers optionnels

Points 2D: fichier optionnel: Heatmaps (confiance sur une carte)

Points 3D: fichier optionnel: qualité de triangulation (caméras utilisées à chaque point 3D pour trianguler)