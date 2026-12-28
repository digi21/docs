# Géoïde
<!-- id: stereosat.config.geoide -->
<!-- origen: ebfa9fe30ee4deac9aa8f35966d7bab543707498 -->

La section « Géoïde » permet de télécharger la grille du géoïde EGM2008. Le géoïde est la surface de référence des
altitudes orthométriques (celles qu'utilisent les cartes), et EGM2008 est le modèle gravitationnel terrestre de 2008 de la
National Geospatial-Intelligence Agency (NGA). La grille, au pas de 1 minute d'arc, occupe 933 MB (1 MB = 1.000.000
octets) et n'est pas incluse dans StereoSat.

La grille est nécessaire pour :

- afficher l'altitude EGM2008 du curseur (voir [« Coordonnées »](coordenadas.md)) ;
- utiliser un [modèle numérique de surface](../modelos-digitales-de-superficies.md) (MNS) avec des altitudes EGM2008 ;
- saisir des altitudes EGM2008 dans « Aller aux coordonnées » et dans le fichier de points de la compensation en bloc des RPC
  (coefficients polynomiaux rationnels).

## Télécharger

1. Cliquez sur « Télécharger ».
2. Confirmez dans « Télécharger la grille EGM2008 ? ».
3. Suivez la progression dans cette section ou dans [Tâches en arrière-plan](../tareas-en-segundo-plano.md). Cliquez sur
   « Annuler » pour arrêter le téléchargement.

L'état passe de « Non téléchargée » à « Téléchargée (…) ». La grille est enregistrée dans
`%LOCALAPPDATA%\StereoSat\Mallas`.

## Supprimer

1. Cliquez sur « Supprimer ».
2. Confirmez dans « Supprimer la grille EGM2008 ? ». StereoSat cesse d'afficher les altitudes EGM2008.

## Erreurs

| Message | Que faire |
|---|---|
| « Le téléchargement a échoué : … » | Vérifiez la connexion et l'espace libre, puis relancez le téléchargement |
| « le fichier téléchargé n'a pas la taille attendue. Téléchargez-le à nouveau. » | Téléchargez à nouveau |
| « le serveur n'a envoyé aucune donnée pendant 60 secondes. Relancez le téléchargement. » | Réessayez plus tard |
| « Impossible de supprimer la grille : … » | Corrigez la cause indiquée dans le message, par exemple un fichier en cours d'utilisation, puis relancez la suppression |
