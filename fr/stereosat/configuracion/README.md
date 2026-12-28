# Paramètres
<!-- id: stereosat.config -->
<!-- origen: cabf59ab4fde6b7d166c65ea5c829da176cd7736 -->

La fenêtre « Paramètres » regroupe les options de StereoSat. Les modifications s'appliquent immédiatement
et sont enregistrées ; aucun bouton de confirmation n'est nécessaire.

## Ouvrir la fenêtre

1. Cliquez sur le bouton « Paramètres », représenté par un engrenage, dans la barre de titre.

Vous pouvez aussi exécuter la commande « Paramètres… » (`settings`) depuis la [boîte de
commandes](../cuadro-de-comandos.md). La fenêtre s'ouvre sur la première section.

![Fenêtre des paramètres avec le menu des sections et la section « Stéréoscopie »](../../images/stereosat-configuracion.png)

## Sections

| Section | Contenu |
|---|---|
| [« Stéréoscopie »](estereoscopia.md) | La disposition des deux images et le nord dans la moitié supérieure |
| [« Coordonnées »](coordenadas.md) | Les coordonnées affichées sur l'image |
| [« Réalité virtuelle »](realidad-virtual.md) | La taille et la distance de la fenêtre de réalité virtuelle |
| [« Lunettes côte à côte »](gafas-lado-a-lado.md) | Le moniteur et la disposition des lunettes stéréoscopiques |
| [« Souris »](ratones.md) | Le rôle de chaque souris et le message de capture |
| [« Raccourcis clavier »](atajos.md) | Le raccourci de chaque commande |
| [« Géoïde »](geoide.md) | Le téléchargement de la grille du géoïde EGM2008 (la différence entre les hauteurs ellipsoïdales et les hauteurs au-dessus du géoïde) |
| [« Licences »](licencias.md) | L'enregistrement de l'ordinateur et les licences des extensions |
| [« À propos »](acerca-de.md) | La version, le support et les licences tierces |

Les paramètres sont enregistrés dans `%APPDATA%\StereoSat\StereoSat.WinUI.configuracion.json`. Si vous
supprimez ce fichier lorsque StereoSat est fermé, le programme démarre avec les options par défaut.
