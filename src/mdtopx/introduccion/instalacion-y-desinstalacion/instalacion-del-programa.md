# Instalación del programa
<!-- id: instalacion-del-programa -->

En esta sección se describe cómo instalar MDTopX en el disco duro e iniciar la aplicación. Antes de comenzar, se deberá comprobar que se cumplen los requisitos mínimos indicados en los [Requisitos del sistema](/mdtopx/introduccion/requisitos-del-sistema.md).

* Descargue el archivo de instalación desde [www.digi21.net](https://www.digi21.net/MDTop/Download), que tendrá extensión MSI.
* Ejecute el archivo

![cuadro de diálogo bienvenida de instalación](../../../images/image-38.png)

* Siga las instrucciones que muestra el programa instalador, que le permitirá especificar el directorio de destino y los módulos opcionales a ser instalados. Estos módulos opcionales son los siguientes:
  * **Típica**: Instala todos los archivos adicionales salvo los ejemplos
  * **Personalizada**: Permite seleccionar los archivos a instalar
  * **Completa**: Instala todos los archivos, incluidos los ejemplos

![cuadro de diálogo tipo de instalación](../../../images/image-40.png)

* Si se elige la opción **Personalizada**, se podrá elegir los archivos a instalar:
  * Aplicación principal
  * Archivos con tablas de códigos
  * Archivos con rejillas de transformación
  * Secciones tipo: Instala un archivo con secciones tipo por defecto. No instale este archivo si tiene secciones tipo creadas por usted. Este archivo se instala en la misma carpeta de instalación del programa y tiene por nombre Secciones tipo.dat.
  * Tablas de peraltes: Instala un archivo con tablas de peraltes por defecto. No instale este archivo si tiene tablas creadas por usted. Este archivo se instala en la misma carpeta de instalación del programa y tiene por nombre Tablas peraltes.dat.
  * Archivo con imágenes de referencia
  * Librería ScanStation
  * Ejemplos

![cuadro de diálogo instalación personalizada](../../../images/image-41.png)

## Tipos de archivo

El instalador vincula a MDTopX estos tipos de archivo, de modo que se abren con el programa al hacer doble clic sobre ellos:

| Se vinculan | Extensiones |
| --- | --- |
| Siempre | MDT, DEM, VIA, T3D, MDTX, MXPC, BIN, BIND, LAS, LAZ, E57, PTX, DXF, DGN |
| Solo si ningún otro programa los tiene vinculados | GPKG, SHP, DWG, IFC, KML, PTS, PCD, XYZ, STL, GRD, GRDASC, ECW, JP2 |

En los dos casos, MDTopX aparece en el menú **Abrir con** del Explorador de Windows y en las aplicaciones predeterminadas de la configuración de Windows. Si para un tipo de archivo ya había elegido otro programa en Windows, se mantiene el suyo.
