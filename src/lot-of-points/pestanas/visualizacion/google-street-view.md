# Google Street View
<!-- id: lop.view.open-google-street-view -->

El comando **Google Street View** abre en el navegador el mapa del lugar que señalas en la nube. El comando está deshabilitado si el documento no tiene un sistema de referencia de coordenadas conocido.

## Uso

1. Abre el menú del botón **Google Maps** del grupo **Mapa** de la [pestaña Visualización](README.md) y elige **Google Street View**. La barra de estado muestra «Señala un punto de la nube para abrir el mapa en esa posición. Pulsa Esc para cancelar la orden de abrir el mapa.»
2. Haz clic con el botón izquierdo en un punto de la nube.

Lot Of Points convierte las coordenadas del punto a latitud y longitud en el sistema WGS 84 (*World Geodetic System 1984*, sistema geodésico mundial de 1984) y abre el navegador. Google Maps abre la vista de calle (Street View) en la posición del punto. El comando termina con el clic.

Si el cambio de datum (el sistema de referencia geodésico) necesita descargar una rejilla de transformación, Lot Of Points te pide que elijas el cambio de datum. Los errores aparecen en la barra de estado.

Pulsa `Esc` para cancelar el comando antes de hacer clic.
