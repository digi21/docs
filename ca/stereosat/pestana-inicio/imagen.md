# Grup «Imatge»
<!-- id: stereosat.group.image -->
<!-- origen: 6eb8edbc80142877e184b1f6cd355cedf52a0fd4 -->

El grup «Imatge» de la pestanya «Inici» canvia com es veuen les imatges. No modifica els fitxers. Els seus dos
botons són desplegables: en prémer-los apareix un panell de controls.

## Ajustos d'imatge

![Desplegable «Ajustos d'imatge» amb la lluminositat, el contrast i la gamma](../../images/stereosat-ajustes-de-imagen.png)

| Control | Efecte |
|---|---|
| «Lluminositat (%)» | Aclareix o enfosqueix; de -100 a 100, tots dos inclosos |
| «Contrast (%)» | Augmenta o redueix la diferència entre clars i foscos; de -100 a 100 |
| «Gamma» | Aclareix o enfosqueix els tons mitjans; de 0,1 a 10 |
| «Negatiu» | Inverteix els colors |
| «Escala de grisos» | Mostra la imatge en blanc i negre |
| «Restableix» | Treu tots els ajustos |

Els ajustos s'apliquen a les dues imatges i no es desen: StereoSat s'inicia sense ajustos.

## Bandes

Una banda és cadascun dels canals d'una imatge multiespectral. «Bandes» permet triar quines bandes es veuen com a
vermell, verd i blau a la pantalla.

![Desplegable «Bandes» amb «Fals color infraroig» triat](../../images/stereosat-bandas.png)

| Opció | Mostra | Requisit |
|---|---|---|
| «Color natural» | Els colors que veu l'ull (opció inicial) | Cap |
| «Fals color infraroig» | La vegetació en tons vermells | 3 bandes o més, amb infraroig proper, vermell i verd |
| «Aigua i costa» | Detalls de l'aigua i de la costa | 3 bandes o més, amb verd, blau i blau costaner |
| «Una banda en grisos» | La banda que tries a la llista | 2 bandes o més |
| «Personalitzada» | Les tres bandes que tries per al vermell, el verd i el blau | 3 bandes o més |
| «Restableix» | Torna a «Color natural» | |

Les bandes de transparència no compten. Les opcions que la imatge no admet estan deshabilitades. Amb un
parell, les dues imatges han de tenir les bandes triades. El panell indica d'on surt l'ordre de les
bandes:

- «Ordre de les bandes llegit de les metadades de la imatge.»
- «Ordre de les bandes triat al panell “Capes”.»
- «Ordre de les bandes suposat. Per canviar-lo, fes clic amb el botó dret a la imatge a “Capes”.» Vegeu
  [Ordre de les bandes](../panel-capas.md).

Una imatge de vermell, verd i blau no té infraroig ni blau costaner, de manera que «Fals color infraroig» i
«Aigua i costa» estan deshabilitades. El model d'exemple de [Primers passos](../primeros-pasos.md) té 8
bandes i admet totes les opcions.

Per veure altres bandes:

1. Prem «Bandes».
2. Selecciona una opció.
3. A «Una banda en grisos» o «Personalitzada», tria les bandes a les llistes.

Amb la disposició «Anàglif», si els tres canals no mostren la mateixa banda, l'anàglif envia a cada
ull una banda diferent i el relleu es percep malament. El panell ho adverteix; prem «Mostra en grisos» per
activar «Escala de grisos».

La tria es manté fins que tanques StereoSat. Amb imatges de 16 bits, StereoSat ajusta el
contrast de cada banda automàticament.
