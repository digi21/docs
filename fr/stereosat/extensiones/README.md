# Extensions
<!-- id: stereosat.extensions -->
<!-- origen: 1d457b9cb69fef7b92fab8007bcf8fb474150bf1 -->

Une extension ajoute des fonctions à StereoSat. Vous les installez depuis la [Boutique](../tienda.md). Les trois extensions
de Digi21 sont payantes, nécessitent une licence et proposent une démonstration de 7 jours. Chacune crée son propre
onglet dans le ruban.

| Extension | Ce qu'elle calcule | Onglet | Page |
|---|---|---|---|
| MNS et nuage dense | Le modèle numérique de surface (MNS, une grille de hauteurs) et un nuage de points du terrain couvert par les deux images | « MNS » | [MNS et nuage dense](mds-y-nube-densa.md) |
| Orthophoto | Une image corrigée des effets de la perspective et du relief, qui se superpose à une carte | « Orthophoto » | [Orthophoto](ortofoto.md) |
| Compensation en bloc des RPC | Des corrections des coefficients polynomiaux rationnels (RPC) des deux images à partir de points mesurés | « Compensation » | [Compensation en bloc des RPC](ajuste-en-bloque-de-rpc.md) |

Les trois nécessitent une paire ouverte avec des RPC.

## Installer une extension

1. Ouvrez la [Boutique](../tienda.md).
2. Sélectionnez l'extension et cliquez sur « Installer ».
3. Cliquez sur « Demander une démonstration », ou activez la licence que vous avez achetée (voir
   [« Licences »](../configuracion/licencias.md)).
4. Fermez StereoSat et rouvrez-le.

L'onglet de l'extension apparaît dans le ruban. Si vous exécutez sa commande sans licence, StereoSat affiche
« Licence requise ».

## Choisir l'extension

- Pour calculer un MNS ou un nuage de points à partir de la paire, utilisez MNS et nuage dense.
- Pour obtenir une image qui se superpose à une carte, utilisez Orthophoto. L'extension Orthophoto peut utiliser le MNS calculé par MNS et nuage dense.
- Pour corriger la position des images à l'aide de points d'appui, utilisez Compensation en bloc des RPC avant de
  calculer le MNS ou l'orthophoto.

Les extensions effectuent leurs calculs avec les corrections que la compensation enregistre dans les fichiers `.digi3d_rpcba`.
