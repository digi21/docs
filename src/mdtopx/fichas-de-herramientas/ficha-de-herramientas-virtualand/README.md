# Ficha de herramientas VirtuaLand
<!-- id: ficha-de-herramientas-virtualand -->

[Cinta de herramientas](/mdtopx/cinta-de-herramientas/)

![cinta de herramientas VirtuaLand](../../../images/ficha-de-herramientas-virtualand.jpg)

En esta ficha de herramientas aparecen los comandos relacionados con los documentos de modelos digitales de tipo rejilla del [módulo VirtuaLand](../../modulo-virtualand/).

Estos comandos aparecen agrupados según los siguientes epígrafes:

* [**General**](virtualand-general.md)
* [**Hidrología**](virtualand-hidrologia.md)
* [**Editar**](virtualand-editar.md)
* [**Cargar**](virtualand-cargar.md)
* [**Generar Video**](virtualand-generar-video.md)

## Con un MDT de trabajo

Con un MDT de trabajo abierto (en GeoPackage, con el visor), el suavizado, las líneas de ruptura y las cinco herramientas de hidrología están activos y trabajan con el MDT completo, sin abrir ningún DEM intermedio:

* El [suavizado](../../modulo-virtualand/suavizado.md) se guarda en el propio GeoPackage y lo usan las herramientas siguientes y la extracción de zonas. En el panel Propiedades se ve cuál tiene. Las cotas solo cambian con **Utilizar Bsplines previamente**. En los dos casos se puede deshacer.
* Las líneas de ruptura necesitan el MDT suavizado: si no lo está, MDTopX abre antes el cuadro del suavizado.
* El cuadro de cada herramienta se abre al momento y el MDT se lee después de pulsar **Aceptar**. La lectura se aprovecha para las herramientas siguientes mientras no se edite el MDT de trabajo.
* Los resultados se abren en documentos nuevos. Los informes de las cuencas y de la simulación 2D se proponen junto al GeoPackage.
* El MDT de trabajo puede tener hasta 100 millones de celdas. Con uno mayor, extraiga la zona que interese y trabaje con ella.
