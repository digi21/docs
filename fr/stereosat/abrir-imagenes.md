# Ouvrir des images
<!-- id: stereosat.open-images -->
<!-- origen: 588834dd841266fad0d1f1a67d3e2bb53241b9a6 -->

StereoSat ouvre des images de votre ordinateur et d'un conteneur Azure Blob Storage (un espace de stockage de fichiers dans
le cloud de Microsoft). Chaque image ouverte apparaît dans le [panneau « Couches »](panel-capas.md).

## Formats

| Format | Depuis votre ordinateur | Depuis une adresse web (URL) |
|---|---|---|
| TIFF tuilé (divisé en blocs carrés) | Oui | Oui |
| COG (Cloud Optimized GeoTIFF, un TIFF tuilé avec des niveaux de résolution réduite) | Oui | Oui |
| TIFF en bandes (divisé en rangées) | Oui, après conversion en COG | Non |
| JPEG 2000 (`.jp2`, `.j2k`) | Oui, après conversion en COG | Non |
| Produit DIMAP (format de livraison d'images comme celles de Pléiades ; son fichier `DIM_*.XML` est ouvert) avec des images JPEG 2000 | Oui, après conversion en COG | Non |

Les échantillons doivent être des entiers non signés de 8 ou 16 bits (12 bits avec la compression JPEG).

## Coefficients RPC

Pour former une paire, les deux images doivent disposer de leurs coefficients polynomiaux rationnels (RPC), le modèle
qui relie chaque pixel à un point du terrain. StereoSat les recherche dans :

- l'image elle-même (balise TIFF 50844) ;
- les fichiers du même dossier `<nombre de la imagen>.rpb`, `<nombre de la imagen>_rpc.txt`,
  `<nombre de la imagen>.json` et `DIM_*.xml`.

Si StereoSat ne trouve pas les RPC d'une image d'une paire, il vous demande de choisir le fichier. Si un
fichier `<nombre de la imagen>.digi3d_rpcba` se trouve à côté de l'image, StereoSat applique cette correction aux RPC.
Ce fichier est créé par l'[ajustement en bloc des RPC](extensiones/ajuste-en-bloque-de-rpc.md).

## Ouvrir des fichiers de votre ordinateur

1. Cliquez sur « Ajouter des images… » dans le panneau « Couches ».
2. Sélectionnez un ou plusieurs fichiers.
3. Cliquez sur « Ouvrir » dans le sélecteur de fichiers.

Si aucune image n'est encore affichée au centre de la fenêtre :

- Avec un fichier, StereoSat affiche cette image.
- Avec deux fichiers, StereoSat les affiche sous forme de paire stéréoscopique : le premier est l'image de l'œil
  gauche et le second, celle de l'œil droit.
- Avec trois fichiers ou plus, StereoSat affiche la première image et ajoute les autres à la liste du panneau « Couches ».

Si une image ou une paire est déjà affichée, StereoSat conserve la vue actuelle et ajoute les nouvelles images à la
liste du panneau « Couches ». Pour les afficher, utilisez les boutons de leur ligne (voir [Panneau « Couches »](panel-capas.md)).

La commande « Ouvrir une image… » de la [boîte de commandes](cuadro-de-comandos.md) ouvre le même sélecteur de fichiers
que « Ajouter des images… ».
La commande « Ouvrir une paire stéréoscopique… » demande deux fichiers l'un après l'autre : d'abord l'image gauche,
puis l'image droite.

Un fichier TIFF local à une seule bande en virgule flottante de 32 bits est chargé comme
[modèle numérique de surface](modelos-digitales-de-superficies.md), et non comme image.

## Convertir un TIFF en bandes

StereoSat affiche la boîte de dialogue « Convertir le TIFF en COG ? ». Le fichier d'origine n'est pas modifié.

1. Cliquez sur « Convertir » pour créer `<nombre>_cog.tif` dans le dossier de l'image, ou sur « Autre emplacement… » pour
   l'enregistrer dans un autre dossier.
2. Attendez la fin de la conversion. StereoSat charge la copie.

## Convertir un JPEG 2000 ou un produit DIMAP

Lorsque vous ouvrez à nouveau une image JPEG 2000 ou un produit DIMAP, StereoSat réutilise le COG existant,
sauf si les fichiers d'origine ont changé.

1. Dans la boîte de dialogue « Convertir l'image JPEG 2000 en COG ? », consultez le chemin du COG, sa taille estimée et
   l'espace libre nécessaire.
2. Cliquez sur « Convertir » ou sur « Autre emplacement… ».
3. Suivez la progression dans [Tâches en arrière-plan](tareas-en-segundo-plano.md).

Les conversions s'exécutent une par une. Les parties d'un produit DIMAP forment une seule image. Pour une
paire, StereoSat charge les deux images lorsque les deux conversions sont terminées. « Convertir » est désactivé
si la destination n'est pas valide, et la boîte de dialogue en indique la raison (par exemple, un espace disque insuffisant).

## Ouvrir depuis une adresse web

Le lien doit pointer vers un conteneur public ou comporter une signature d'accès partagé (SAS, une autorisation
temporaire incluse dans le lien) qui autorise la lecture et l'énumération. Le lien peut se terminer par un dossier du
conteneur.

1. Cliquez sur « Ajouter depuis une URL… » dans le panneau « Couches ».
2. Collez le lien dans « Lien du conteneur ».
3. Cliquez sur « Afficher les images ». Les listes affichent les fichiers `.tif` et `.tiff`.
4. Sélectionnez l'image gauche et l'image droite. Pour charger une seule image, choisissez « (aucune) » dans
   « Image droite ».
5. Cliquez sur « Ouvrir ».

La commande « Ouvrir une image depuis une URL… » affiche la boîte de dialogue avec une liste d'images.
La commande « Ouvrir une paire depuis une URL… » affiche la boîte de dialogue avec des listes séparées pour les images gauche
et droite. StereoSat n'enregistre la signature SAS ni dans le journal ni dans les paramètres.

## Messages d'erreur

| Message | Que faire |
|---|---|
| « La signature d'accès du lien a expiré le … Demandez un nouveau lien. » | Demandez un nouveau lien au propriétaire du conteneur |
| « La signature d'accès doit autoriser la lecture et l'énumération (sp=rl). » | Demandez un lien avec des autorisations de lecture et d'énumération |
| « Le conteneur ne contient aucune image .tif ou .tiff. » | Vérifiez le dossier indiqué dans le lien |
| « L'image n'est pas tuilée » | Pour une image distante, convertissez-la en COG et téléversez-la dans le conteneur |
| « Coefficients RPC introuvables » | Copiez le fichier RPC à côté de l'image ou sélectionnez-le lorsque StereoSat vous le demande |
| « Les images ne se chevauchent pas » | Choisissez deux images qui couvrent le même terrain |
| « Les deux images sont le même fichier » | Choisissez deux images différentes |
| « Compression non prise en charge », « Modèle de couleur non pris en charge » ou « Format d'échantillon non pris en charge » | Convertissez l'image dans un format pris en charge |

Si la signature SAS expire alors que l'image est ouverte, StereoSat demande un nouveau lien vers le même conteneur.
