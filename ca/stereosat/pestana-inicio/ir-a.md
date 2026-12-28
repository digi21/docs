# Grup «Vés a»
<!-- id: stereosat.view.go-to-coordinates -->
<!-- origen: 7b96d4f7f497e3d44fde1aea47d1f511e2f3fe41 -->

El grup «Vés a» de la pestanya «Inici» porta el cursor, el punt del terreny de la marca central, a una
posició. Els dos botons necessiten un parell obert i no tenen cap drecera per defecte. L'escala i el gir de la
vista no canvien.

## Vés a l'origen

«Vés a l'origen» situa el cursor al punt d'origen del model: la longitud, la latitud i l'alçada de
referència dels coeficients polinòmics racionals (RPC, el model matemàtic de la imatge) de la imatge
esquerra.

## Vés a coordenades

![Quadre «Vés a coordenades» amb els tres sistemes de coordenades i un fitxer de punts obert](../../images/stereosat-ir-a-coordenadas.png)

1. Prem «Vés a coordenades».
2. Tria una opció a «Sistema de coordenades».
3. Escriu les coordenades al quadre de text, titulat «X Y [Z]» o, amb coordenades geogràfiques,
   «Longitud Latitud [h]». El quadre s'obre amb la posició actual del cursor.
4. Prem «D'acord».

| Sistema | Què hi escrius |
|---|---|
| «Projectades (UTM) + alçada el·lipsoïdal» | X (est), Y (nord) i Z en metres. UTM significa Universal Transversa de Mercator |
| «Projectades (UTM) + alçada EGM2008» | X i Y en metres, i Z en metres sobre el geoide EGM2008, el model gravitatori terrestre de 2008 |
| «Geogràfiques WGS 84 + alçada el·lipsoïdal» | Longitud i latitud en graus decimals del sistema geodèsic mundial de 1984 (WGS 84), i alçada en metres |

L'alçada el·lipsoïdal es mesura sobre l'el·lipsoide WGS 84. L'opció EGM2008 està deshabilitada si no has
baixat la reixa del geoide a [«Geoide»](../configuracion/geoide.md).

Escriu 2 o 3 nombres separats per espais, comes, punts i coma o tabuladors. Fes servir el punt com a
separador decimal, perquè la coma separa nombres. Sense el tercer nombre, el cursor conserva l'alçada
actual. Si «Projecta Z» està activat i hi ha una alçada a la destinació, el cursor pren aquesta alçada.

Si les coordenades no són vàlides o el punt queda fora d'una de les imatges, el quadre continua obert i
mostra el motiu en vermell, per exemple «El punt … queda fora d'almenys una de les dues imatges del
parell.» o «S'esperaven 2 o 3 nombres (X Y Z) i se n'han trobat …».

StereoSat recorda l'últim sistema triat.

## Triar el punt d'un fitxer

1. Prem «Obre fitxer de punts…» al quadre.
2. Selecciona un fitxer de text.
3. Fes clic en un punt de la llista, que mostra «Nom», X, Y, Z i «Descripció». Les seves coordenades passen
   al quadre de text.
4. Comprova que «Sistema de coordenades» és el del fitxer. StereoSat no converteix les coordenades.
5. Prem «D'acord».

El fitxer té un punt per línia, amb el nom, X, Y, Z i una descripció opcional, separats per
espais, tabuladors, comes, punts i coma o el signe igual. Fes servir el punt decimal. StereoSat ignora una
primera línia de capçalera i mostra el número de les línies no vàlides. Exemple:

```text
V1 431250.20 4475120.75 652.31 Esquina de nave
V2 431400.00 4475300.50 649.10
```
