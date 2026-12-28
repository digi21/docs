# Modelos digitales de superficies
<!-- id: stereosat.dsm -->

Un modelo digital de superficies (MDS; en inglés, DSM) es una rejilla que guarda la altura del terreno y de
lo que hay sobre él (edificios, árboles). StereoSat usa los MDS cargados para colocar el cursor a la altura
correcta y las extensiones los usan para calcular ortofotos. StereoSat no dibuja los MDS.

## Requisitos del fichero

- Un fichero TIFF local con una sola banda de números de coma flotante de 32 bits.
- Georreferencia GeoTIFF (la posición de la rejilla en el terreno) con el norte arriba y sin giro.
- Un sistema de referencia de coordenadas proyectado con código EPSG (el registro de sistemas de
  coordenadas de la Asociación Internacional de Productores de Petróleo y Gas (IOGP)).
- Alturas elipsoidales (medidas sobre el elipsoide, como las de los coeficientes polinómicos racionales,
  RPC) o alturas EGM2008 (referidas al geoide del modelo gravitatorio terrestre de 2008, código
  EPSG 3855).

## Cargar un MDS

1. Pulsa «Añadir imágenes…» en el [panel «Capas»](panel-capas.md).
2. Selecciona el fichero del MDS. Puedes seleccionar a la vez imágenes y MDS.

El MDS aparece debajo de las imágenes. Para quitarlo, pulsa el botón «×» de su fila.

## Usar el MDS con «Proyectar Z»

1. Abre un par.
2. Pulsa [«Proyectar Z»](pestana-inicio/raton.md).

El cursor toma la altura del primer MDS de la lista que tiene altura en su posición, interpolada entre las
4 celdas vecinas. Donde ningún MDS tiene altura, StereoSat calcula la altura por correlación de las dos
imágenes. StereoSat escribe «(MDS)» o «(correlación)» detrás de la altura que muestra sobre la imagen.

## MDS con alturas EGM2008

Para usar alturas EGM2008 se necesita la malla del geoide (933 MB), que contiene la diferencia entre las
alturas elipsoidales y las EGM2008. Si cargas un MDS EGM2008 sin tenerla, StereoSat muestra el cuadro
«Malla del geoide EGM2008 no descargada»:

1. Pulsa «Sí» para descargar la malla en segundo plano, o «No» para descargarla más tarde en la sección
   [«Geoide»](configuracion/geoide.md) de la configuración.

Sin la malla, la fila del MDS termina en «· EGM2008 (malla no descargada)» y «Proyectar Z» no usa ese MDS.

## Errores de carga

El cuadro «No se pudo cargar el MDS» indica el motivo:

| Motivo del mensaje | Causa |
|---|---|
| «no se puede abrir como TIFF» | El fichero no se puede leer |
| «no es un MDS admitido» | No tiene una sola banda de coma flotante de 32 bits |
| «no tiene georreferenciación GeoTIFF» | El fichero no indica dónde está la rejilla |
| «la rejilla debe tener el norte arriba, sin giro» | La rejilla está girada |
| «debe ser proyectado» o «no tiene código EPSG» | El sistema de coordenadas no está admitido |
| «tiene un sistema de referencia de coordenadas vertical» | El sistema vertical no es EGM2008 |
| «No se puede crear el sistema de referencia de coordenadas EPSG» | StereoSat no conoce ese código |

## Crear un MDS

La extensión [MDS y nube densa](extensiones/mds-y-nube-densa.md) calcula el MDS de un par. Si está
activada la opción «Cargar el MDS al finalizar el cálculo», StereoSat lo carga en el panel «Capas».
