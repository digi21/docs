# Boutique
<!-- id: stereosat.panel.store -->
<!-- origen: 3777dac5bb9f20df624ed72d44c6a1c2042d0131 -->

Le panneau « Boutique » installe depuis stereosat.xyz des [extensions](extensiones/README.md) qui ajoutent
des fonctions à StereoSat. Par défaut, le panneau est masqué sur le bord droit de la fenêtre. Ouvrez-le avec
son onglet « Boutique » ou avec la commande `store` de la [boîte de commandes](cuadro-de-comandos.md). Il
nécessite une connexion à Internet.

![Panneau « Boutique » avec la liste des extensions et la fiche de l'une d'elles](../images/stereosat-tienda.png)

## La liste et la fiche

La liste distingue les extensions « Installées » et « Disponibles ». La sélection d'une extension affiche
sa fiche, avec les onglets « Détails », « Instructions » et « Nouveautés ».

| Commande | Action |
|---|---|
| « Rechercher des extensions » | Filtre la liste |
| « Rechercher avec un code d'accès » | Affiche une extension masquée à l'aide du code de 20 lettres et chiffres, ou du lien, envoyé par son développeur |
| « Actualiser le catalogue » | Télécharge à nouveau la liste |
| « Annuler l'opération en cours » | Arrête le téléchargement ou l'installation |
| « Fermer la fiche » | Revient à la liste |
| « Voir la fiche sur stereosat.xyz » | Ouvre la fiche dans le navigateur |

## Installer une extension

1. Sélectionnez l'extension.
2. Cliquez sur « Installer ».
3. Confirmez dans la boîte de dialogue « Installer … ». L'extension exécute du code sur votre ordinateur
   avec les mêmes autorisations que StereoSat ; Digi21 examine chaque version avant sa publication.
4. Fermez StereoSat et ouvrez-le à nouveau. Les extensions sont chargées au démarrage.

Les extensions sont installées dans `%LOCALAPPDATA%\StereoSat\extensions`.

## Licence et démonstration

Une extension payante nécessite qu'une licence de son module soit activée sur cet ordinateur
(voir [« Licences »](configuracion/licencias.md)). Certaines proposent une démonstration gratuite pendant un
certain nombre de jours.

1. Sélectionnez l'extension.
2. Cliquez sur « Demander une démonstration ».
3. Si la boîte de dialogue « Cet ordinateur n'est pas activé » apparaît, continuez : StereoSat ouvre la
   page d'enregistrement dans le navigateur et affiche le code dans la section « Licences ». Approuvez
   l'enregistrement. StereoSat demande à nouveau la démonstration.
4. Si l'extension n'est pas installée, installez-la. Redémarrez StereoSat.

Chaque compte et chaque ordinateur ne peuvent bénéficier que d'une seule démonstration par module.

Si vous exécutez une commande d'une extension payante sans licence pour cette extension, StereoSat affiche
« Licence requise » avec le bouton « Ouvrir la Boutique ».

## Mettre à jour et désinstaller

StereoSat recherche les nouvelles versions et affiche un avis sur l'image avec le bouton « Ouvrir la Boutique ».
Pour mettre à jour, cliquez sur « Installer la version … » et redémarrez StereoSat. Pour supprimer une
extension, cliquez sur « Désinstaller ».

Les versions bêta (de test) s'installent avec « Installer la version bêta … ». Cliquez sur « Revenir à la version stable … »
pour remplacer la version bêta installée de l'extension par sa version stable.

## Messages fréquents

| Message | Que faire |
|---|---|
| « Impossible de télécharger depuis stereosat.xyz le catalogue de la boutique ou la liste des versions retirées. » | Vérifiez la connexion et cliquez sur « Actualiser le catalogue » |
| « Nécessite StereoSat … ou une version ultérieure » | Cliquez sur « Mettre à jour StereoSat dans le Microsoft Store » |
| « Le paquet téléchargé ne correspond pas au manifeste signé ; il n'a pas été installé. » | Réinstallez l'extension |
| « La version … a été publiée après la fin du support de votre licence (…) » | Renouvelez le support ou achetez une nouvelle licence |
| « Licence activée. Redémarrez StereoSat pour charger l'extension. » | Redémarrez StereoSat |
