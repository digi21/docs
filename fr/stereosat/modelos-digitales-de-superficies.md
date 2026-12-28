# Modèles numériques de surface
<!-- id: stereosat.dsm -->
<!-- origen: 6d509edf1d0f8e3e4dad13b52ec2f05184eec020 -->

Un modèle numérique de surface (MNS ; en anglais, DSM) est une grille qui contient la hauteur du terrain et de
ce qui le recouvre (bâtiments, arbres). StereoSat utilise les MNS chargés pour placer le curseur à la bonne
hauteur, et les extensions les utilisent pour calculer des orthophotos. StereoSat n'affiche pas les MNS.

## Caractéristiques requises du fichier

- Un fichier TIFF local à une seule bande de nombres en virgule flottante de 32 bits.
- Un géoréférencement GeoTIFF (la position de la grille sur le terrain) avec le nord en haut et sans rotation.
- Un système de référence de coordonnées projeté avec un code EPSG (le registre des systèmes de
  coordonnées de l'Association internationale des producteurs de pétrole et de gaz (IOGP)).
- Des hauteurs ellipsoïdales (mesurées par rapport à l'ellipsoïde, comme celles des coefficients polynomiaux rationnels,
  RPC) ou des altitudes EGM2008 (référencées au géoïde du modèle gravitationnel terrestre de 2008, code
  EPSG 3855).

## Charger un MNS

1. Cliquez sur « Ajouter des images… » dans le [panneau « Couches »](panel-capas.md).
2. Sélectionnez le fichier du MNS. Vous pouvez sélectionner à la fois des images et des MNS.

Le MNS apparaît sous les images. Pour le retirer, cliquez sur le bouton « × » de sa ligne.

## Utiliser le MNS avec « Projeter Z »

1. Ouvrez une paire.
2. Cliquez sur [« Projeter Z »](pestana-inicio/raton.md).

Le curseur prend la hauteur du premier MNS de la liste qui fournit une hauteur à sa position, interpolée entre les
4 cellules voisines. Là où aucun MNS ne fournit de hauteur, StereoSat calcule la hauteur par corrélation des deux
images. StereoSat ajoute « (MNS) » ou « (corrélation) » après la hauteur affichée sur l'image.

## MNS à altitudes EGM2008

Pour utiliser des altitudes EGM2008, la grille du géoïde (933 MB) est nécessaire : elle contient la différence entre les
hauteurs ellipsoïdales et les altitudes EGM2008. Si vous chargez un MNS EGM2008 sans disposer de cette grille, StereoSat affiche la boîte de dialogue
« Grille du géoïde EGM2008 non téléchargée » :

1. Cliquez sur « Oui » pour télécharger la grille en arrière-plan, ou sur « Non » pour la télécharger plus tard dans la section
   [« Géoïde »](configuracion/geoide.md) des paramètres.

Sans la grille, la ligne du MNS se termine par « · EGM2008 (grille non téléchargée) » et « Projeter Z » n'utilise pas ce MNS.

## Erreurs de chargement

La boîte de dialogue « Impossible de charger le MNS » indique la raison :

| Motif indiqué dans le message | Cause |
|---|---|
| « Impossible d'ouvrir […] comme fichier TIFF » | Le fichier ne peut pas être lu |
| « n'est pas un MNS pris en charge » | Il ne comporte pas une seule bande en virgule flottante de 32 bits |
| « n'a pas de géoréférencement GeoTIFF » | Le fichier n'indique pas où se trouve la grille |
| « la grille doit être orientée au nord, sans rotation » | La grille présente une rotation |
| « doit être projeté » ou « n'a pas de code EPSG » | Le système de coordonnées n'est pas pris en charge |
| « a un système de référence de coordonnées vertical » | Le système vertical n'est pas EGM2008 |
| « Impossible de créer le système de référence de coordonnées EPSG » | StereoSat ne connaît pas ce code |

## Créer un MNS

L'extension [MNS et nuage dense](extensiones/mds-y-nube-densa.md) calcule le MNS d'une paire. Si l'option
« Charger le MNS à la fin du calcul » est activée, StereoSat le charge dans le panneau « Couches ».
