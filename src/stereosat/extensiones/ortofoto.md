# Ortofoto
<!-- id: stereosat.orthophoto.compute-orthophoto -->

La extensión «Calcular ortofoto» genera una ortofoto: una imagen sin los desplazamientos de la perspectiva y
del relieve, que se puede superponer a un mapa. Usa una de las dos imágenes del par y las alturas de un
modelo digital de superficies (MDS) o una altura constante. Necesita un par con coeficientes polinómicos
racionales (RPC) y una [licencia](README.md).

## Calcular

![Parte superior del cuadro «Calcular ortofoto», con la imagen de origen y el tamaño del píxel](../../images/stereosat-ortofoto.png)

![Parte inferior del cuadro «Calcular ortofoto», con la zona, la interpolación y las opciones de salida](../../images/stereosat-ortofoto-opciones.png)

1. Abre un par y, si quieres usar un MDS, cárgalo en el [panel «Capas»](../panel-capas.md).
2. Pulsa «Calcular ortofoto» en la pestaña «Ortofoto», grupo «Ortorrectificación».
3. Ajusta las opciones y pulsa «Calcular».
4. Elige el nombre del GeoTIFF. Se propone `<imagen>_orto.tif`.
5. Sigue el progreso en [Tareas en segundo plano](../tareas-en-segundo-plano.md).

| Opción | Valores | Por defecto |
|---|---|---|
| «Imagen de origen» | «Imagen izquierda» o «Imagen derecha» | Izquierda |
| «Tamaño del píxel (m)» | Mayor que 0 | El tamaño de un píxel de la imagen en el terreno |
| «Alturas» | «MDS del panel Capas» o «Altura constante» | «MDS del panel Capas» |
| «Altura elipsoidal constante (m)» | Solo con «Altura constante» | La altura del cursor o, si no la tiene, la de referencia del RPC |
| «Distancia máxima de búsqueda para rellenar huecos del MDS (m)» | De 0 a 100, ambos incluidos; 0 desactiva el relleno de huecos del MDS | 10 |
| «Zona» | «Huella de la imagen» (la zona que cubre) o «Rectángulo» | Huella |
| «Este mínimo (m)», «Norte mínimo (m)», «Este máximo (m)», «Norte máximo (m)» | Solo con «Rectángulo» | El rectángulo que contiene la huella |
| «Interpolación» | «Vecino más próximo», «Bilineal» o «Bicúbica» | «Bilineal» |
| «Guardar un canal alfa (de transparencia)» | Sí o no | Sí |
| «Guardar también un archivo TIFF World File (.tfw)» | Sí o no | No |
| «Añadir la ortofoto al panel Capas» | Sí o no | Sí |

Si hay varios MDS, StereoSat usa, para cada punto de salida, el primero de la lista que proporciona altura
en ese punto. El relleno de huecos estima la
altura de las zonas pequeñas sin dato, como las que quedan junto a árboles.

El cuadro muestra el tamaño máximo estimado sin comprimir. El disco necesita libre cuatro veces ese tamaño
durante el cálculo.

## Ficheros que escribe

- Un GeoTIFF optimizado para la nube (COG, con teselas y niveles reducidos) con todas las bandas de la imagen
  y, si lo eliges, un canal alfa. Con el canal alfa, los píxeles sin altura o sin imagen quedan transparentes.
- Si lo eliges, un fichero `.tfw`, un texto de 6 líneas con la posición y el tamaño del píxel.

## Limitaciones

StereoSat no detecta oclusiones: con un MDS, la ortofoto puede repetir fachadas sobre zonas del terreno que
no aparecen en la imagen de origen. Tampoco une las dos imágenes en un mosaico.

## Mensajes frecuentes

| Mensaje | Qué hacer |
|---|---|
| «Ningún MDS del panel Capas da alturas. Carga un MDS o elige una altura constante.» | Carga un MDS que cubra la zona |
| «El rectángulo que contiene los límites de los MDS del panel Capas que dan alturas no se solapa con la huella de la imagen ….» | Carga un MDS de la zona |
| «El tamaño del píxel debe ser un número mayor que 0 m.» | Escribe un número |
| «Con un tamaño de píxel de … m, la ortofoto tendría más de … píxeles por lado. Elige un tamaño de píxel mayor o una zona menor.» | Aumenta el valor de «Tamaño del píxel (m)» |
| «El disco de … tiene … GB libres, y el cálculo necesita … GB (cuatro veces el tamaño sin comprimir de la ortofoto).» | Libera espacio o elige otro disco |
| «La ortofoto no puede sustituir a …. Si la imagen de destino está cargada en el panel Capas, quítala y vuelve a intentarlo.» | Quítala del panel o usa otro nombre |
