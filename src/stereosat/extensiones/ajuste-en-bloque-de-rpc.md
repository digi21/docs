# Ajuste en bloque de RPC
<!-- id: stereosat.rpc-bundle-adjustment.adjust -->

La extensión «Ajuste en bloque de RPC» corrige los coeficientes polinómicos racionales (RPC, el modelo que
relaciona cada píxel con un punto del terreno) de las dos imágenes del par para que coincidan con puntos
conocidos. Usa puntos de apoyo (de coordenadas conocidas) y puntos de paso (el mismo detalle medido en las dos
imágenes, sin coordenadas conocidas del terreno). Necesita un par de imágenes locales con RPC y una [licencia](README.md).

![Panel «Ajuste en bloque de RPC» con los puntos medidos y la tabla de residuos](../../images/stereosat-ajuste-rpc.png)

## Preparar el archivo de puntos

Un punto por línea: nombre, X, Y, Z y, si quieres, una descripción. Los campos se separan con espacios,
tabuladores, comas, puntos y coma o el signo igual, y los números usan punto decimal. Los ficheros pueden ser
`.txt`, `.csv` o `.xyz`, en UTF-8 o Windows-1252. No puede haber dos puntos con el mismo nombre.

## Ajustar

1. Abre un par y pulsa «Ajuste en bloque de RPC» en la pestaña «Ajuste», grupo «Orientación». El panel se
   abre a la derecha.
2. Elige «Sistema de coordenadas del archivo»: «Proyectadas (UTM) + altura elipsoidal», «Proyectadas (UTM) +
   altura EGM2008» o «Geográficas WGS 84 + altura elipsoidal». UTM es la proyección Universal Transversa de
   Mercator, WGS 84 el sistema geodésico mundial de 1984 y EGM2008 el geoide del modelo gravitatorio de 2008,
   que requiere la [malla](../configuracion/geoide.md).
3. Pulsa «Abrir archivo de puntos…», bajo «Archivo de puntos», y selecciona el fichero.
4. Activa [«Mover la imagen con el ratón»](../pestana-inicio/raton.md) (barra espaciadora).
5. Selecciona un punto, pulsa «Medir», lleva la marca sobre el detalle en planta y en altura, y pulsa el
   botón izquierdo.
6. Repite con los demás puntos. Para un punto de paso, pulsa «Añadir punto de paso» y mídelo.
7. Revisa los residuos.
8. Pulsa «Aplicar» y confirma en «Sustituir las correcciones del RPC».

## Botones y opciones del panel

| Control | Acción |
|---|---|
| «Medir» | Mide el punto seleccionado |
| «Añadir punto de paso» | Mide un punto de paso nuevo |
| «Quitar medida» | Borra la medida; un punto de paso se elimina |
| «Saltar» | Selecciona el siguiente punto de apoyo sin medir |
| «Mayor residuo en imagen» | Va al punto con mayor error en píxeles en una de las imágenes |
| «Mayor residuo en el terreno» | Va al punto de apoyo con mayor error en metros |
| «Guardar informe…» | Guarda un informe de texto (`informe-ajuste-en-bloque-de-rpc.txt` propuesto) |
| «Aplicar» | Escribe las correcciones, vuelve a mostrar el par y termina el comando |
| «Seleccionar el siguiente punto de apoyo y solicitar su medida automáticamente» | Activada por defecto |

La tabla muestra el «Nombre», el «Tipo» («Apoyo» o «Paso»), si está «Medido», la posición en píxeles en cada
imagen («Fila I (px)», «Col. I (px)», «Fila D (px)» y «Col. D (px)»; I es la izquierda y D la derecha) y las
coordenadas «E (m)», «N (m)» y «h (m)» (este, norte y altura elipsoidal). «Residuos» resume la media, el máximo y el RMS (raíz de la media de los cuadrados).

## Qué parámetros se ajustan

| Puntos medidos | Ajuste |
|---|---|
| Solo puntos de paso, menos de 3 | La imagen izquierda no se ajusta; la derecha solo se desplaza |
| Un punto de apoyo y al menos un punto de paso | Solo el desplazamiento (A0, B0) de cada imagen |
| Solo puntos de paso, 3 o más, u otros casos | Todos los parámetros |

## Ficheros que escribe

«Aplicar» escribe `<nombre de la imagen>.digi3d_rpcba` junto a cada imagen. StereoSat lo lee cada vez que
abre la imagen. Para quitar la corrección, borra los dos ficheros. La sesión de medidas se guarda y se
recupera al abrir el mismo par.

## Mensajes frecuentes

| Mensaje | Qué hacer |
|---|---|
| «El ajuste requiere imágenes locales: una imagen del par es remota.» | Descarga las imágenes y ábrelas desde tu equipo |
| «No se pudo leer el archivo de puntos …: …» | Corrige el fichero, por ejemplo los nombres repetidos |
| «… líneas del archivo de puntos no son puntos de apoyo (cada punto necesita nombre, X, Y y Z) y se han ignorado.» | Revisa esas líneas |
| «Sin resultado: el cálculo no ha convergido.» | Revisa las medidas y el sistema de coordenadas |
| «No hay un resultado válido que aplicar.» | Mide puntos hasta que haya resultado |
| «… puntos de apoyo no se pueden convertir al sistema de coordenadas del par (latitud o longitud fuera de rango, o sin conversión) y no se usan: …» | Comprueba el sistema elegido |
