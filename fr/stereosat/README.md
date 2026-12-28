# StereoSat
<!-- id: stereosat -->
<!-- origen: 4ab35cd6ef81a965011817356cf86e282bf250a7 -->

StereoSat est un logiciel gratuit de visualisation de paires stéréoscopiques d'images satellite pour Windows. Une paire
stéréoscopique se compose de deux images du même terrain prises depuis des positions différentes. StereoSat lit les
coefficients polynomiaux rationnels (RPC, le modèle mathématique qui relie chaque pixel d'une image à
un point du terrain) des deux images, calcule la géométrie de la paire et affiche une image pour chaque œil.

![Fenêtre de StereoSat avec une paire ouverte en anaglyphe, le panneau « Couches » à gauche et les coordonnées sur l'image](../images/stereosat-ventana.jpg)

## Configuration requise

- Windows 10 version 2004 (build 19041) ou version ultérieure, 64 bits.
- Carte graphique compatible avec Direct3D 11.
- Connexion à Internet pour ouvrir des images depuis une adresse web, télécharger la grille du géoïde, ouvrir
  des cartes, installer des extensions et activer des licences.

L'interface est disponible en allemand, catalan, espagnol, basque, finnois, français, galicien, anglais, italien, portugais et suédois.
StereoSat utilise la langue de Windows et, si elle ne fait pas partie de ces neuf langues, utilise l'anglais.

## Éléments de la fenêtre

| Élément | Contenu | Page |
|---|---|---|
| Ruban | L'onglet « Accueil » et les onglets des extensions installées | [Onglet « Accueil »](pestana-inicio/README.md) |
| Barre de titre | Le bouton « Créer un ticket de support », le bouton « Afficher le didacticiel », avec un point d'interrogation, et le bouton « Paramètres », avec une roue dentée | [Paramètres](configuracion/README.md) |
| Panneau « Couches » | Les images et les modèles numériques de surface chargés | [Panneau « Couches »](panel-capas.md) |
| Zone de l'image, au centre | L'image ou la paire, et les coordonnées du curseur | [Premiers pas](primeros-pasos.md) |
| Panneau « Tâches en arrière-plan » | La progression des conversions, des téléchargements et des calculs | [Tâches en arrière-plan](tareas-en-segundo-plano.md) |
| Panneau « Boutique » | L'installation d'extensions | [Boutique](tienda.md) |

StereoSat enregistre la position des panneaux à la fermeture de la fenêtre et la restaure au démarrage.

## Aide avec la touche F1

La touche F1 exécute la commande `help`, qui ouvre dans le navigateur par défaut la page d'aide de
l'élément actif de l'interface, dans la langue de l'interface. Par exemple :

- Lorsque le panneau « Couches » est actif, F1 ouvre la page du panneau « Couches ».
- Lorsque la fenêtre des paramètres est active, F1 ouvre la page de la section sélectionnée.
- Lorsqu'une boîte de dialogue ou un panneau de commande est ouvert, F1 ouvre la page de cette commande.
- Lorsque l'onglet « Accueil » est actif et qu'aucun autre élément ne l'est, F1 ouvre la page de l'onglet « Accueil ».

Si aucune page d'aide ne correspond à l'élément actif de l'interface, F1 ouvre cette page d'accueil. Pour utiliser une autre touche, modifiez le raccourci
de la commande `help` dans [Raccourcis clavier](configuracion/atajos.md).

## Support technique

Pour poser une question à Digi21 ou signaler un problème, cliquez sur le bouton « Créer un ticket de support »
dans la barre de titre, à gauche du point d'interrogation. La marche à suivre est décrite dans
[Signaler un problème](configuracion/acerca-de.md#signaler-un-problème).

## Sommaire

- [Premiers pas](primeros-pasos.md)
- [Ouvrir des images](abrir-imagenes.md)
- [Panneau « Couches »](panel-capas.md)
- [Modèles numériques de surface](modelos-digitales-de-superficies.md)
- [Onglet « Accueil »](pestana-inicio/README.md)
- [Boîte de commandes](cuadro-de-comandos.md)
- [Tâches en arrière-plan](tareas-en-segundo-plano.md)
- [Boutique](tienda.md)
- [Paramètres](configuracion/README.md)
- [Extensions](extensiones/README.md)

## Fichiers de StereoSat

| Fichier ou dossier | Contenu |
|---|---|
| `%APPDATA%\StereoSat\StereoSat.WinUI.configuracion.json` | Les paramètres de configuration |
| `%APPDATA%\StereoSat\StereoSat.WinUI.layout.xml` | La position des panneaux |
| `%LOCALAPPDATA%\StereoSat\` | La grille du géoïde, les extensions installées et leurs données, ainsi que l'autorisation d'utilisation |
| `%TEMP%\StereoSat.WinUI.log` | Le journal des erreurs ; envoyez-le si vous signalez un problème |

Dans la version installée depuis Microsoft Store, Windows peut rediriger `%APPDATA%` et `%LOCALAPPDATA%` vers le
dossier de données de l'application.
