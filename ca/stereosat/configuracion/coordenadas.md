# Coordenades
<!-- id: stereosat.config.coordenadas -->
<!-- origen: 2ed8ff3a50070a8287d4d76169dc485029eb4b7c -->

La secció «Coordenades» permet triar quines coordenades del cursor mostra StereoSat sobre la imatge, a baix a
l'esquerra. El cursor és el punt del terreny de la marca central. Les coordenades només es mostren amb un
parell obert.

![Coordenades UTM i alçada el·lipsoïdal del cursor sobre la imatge](../../images/stereosat-coordenadas.jpg)

## Coordenades horitzontals

1. Tria una opció a «Coordenades horitzontals».

| Opció | Mostra |
|---|---|
| «Cap» | Res |
| «Geogràfiques (WGS 84)» | Longitud i latitud en graus amb 7 decimals, en el sistema geodèsic mundial de 1984 |
| «UTM» (per defecte) | Est i nord en metres amb 3 decimals i el nom del sistema de la projecció Universal Transversa de Mercator |
| «Píxel del nivell 0» | Fila i columna a cada imatge a resolució completa, amb 1 decimal |

## Alçada

1. Tria una opció a «Alçada».

| Opció | Mostra |
|---|---|
| «Cap» | Res |
| «El·lipsoïdal» (per defecte) | L'alçada en metres sobre l'el·lipsoide WGS 84, amb 3 decimals |
| «Ortomètrica (EGM2008)» | L'alçada en metres sobre el geoide EGM2008 (model gravitatori terrestre de 2008), amb 3 decimals |

L'alçada ortomètrica necessita la reixa del [geoide](geoide.md). Sense aquesta reixa, StereoSat mostra «Reixa EGM2008
no baixada (vegeu Configuració… → Geoide)».

Amb [«Projecta Z»](../pestana-inicio/raton.md) activat, l'alçada acaba en «(MDS)» si la proporciona un model
digital de superfícies o en «(correlació)» si StereoSat la calcula comparant les dues imatges. Un valor que
no es pot calcular es mostra com a «—».
