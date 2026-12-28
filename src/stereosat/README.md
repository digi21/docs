# StereoSat
<!-- id: stereosat -->

StereoSat es un visor gratuito de pares estereoscópicos de imágenes de satélite para Windows. Un par
estereoscópico son dos imágenes del mismo terreno tomadas desde posiciones distintas. StereoSat lee los
coeficientes polinómicos racionales (RPC, el modelo matemático que relaciona cada píxel de una imagen con
un punto del terreno) de las dos imágenes, calcula la geometría del par y muestra una imagen para cada ojo.

![Ventana de StereoSat con un par abierto en anáglifo, el panel «Capas» a la izquierda y las coordenadas sobre la imagen](../images/stereosat-ventana.jpg)

## Requisitos

- Windows 10 versión 2004 (compilación 19041) o posterior, de 64 bits.
- Tarjeta gráfica compatible con Direct3D 11.
- Conexión a Internet para abrir imágenes desde una dirección web, descargar la malla del geoide, abrir
  mapas, instalar extensiones y activar licencias.

La interfaz está en alemán, catalán, español, euskera, finés, francés, gallego, inglés, italiano, portugués y sueco.
StereoSat usa el idioma de Windows y, si ese idioma no es uno de los nueve, usa el inglés.

## Partes de la ventana

| Parte | Contenido | Página |
|---|---|---|
| Ribbon (cinta de opciones) | La pestaña «Inicio» y las pestañas de las extensiones instaladas | [Pestaña «Inicio»](pestana-inicio/README.md) |
| Barra de título | El botón «Crear un ticket de soporte técnico», el botón «Ver el tutorial», con un signo de interrogación, y el botón «Configuración», con un engranaje | [Configuración](configuracion/README.md) |
| Panel «Capas» | Las imágenes y los modelos digitales de superficies cargados | [Panel «Capas»](panel-capas.md) |
| Zona de la imagen, en el centro | La imagen o el par, y las coordenadas del cursor | [Primeros pasos](primeros-pasos.md) |
| Panel «Tareas en segundo plano» | El progreso de las conversiones, las descargas y los cálculos | [Tareas en segundo plano](tareas-en-segundo-plano.md) |
| Panel «Tienda» | La instalación de extensiones | [Tienda](tienda.md) |

StereoSat guarda la posición de los paneles al cerrar la ventana y la restaura al arrancar.

## Ayuda con la tecla F1

La tecla F1 ejecuta el comando `help`, que abre en el navegador predeterminado la página de ayuda del
elemento activo de la interfaz, en el idioma de la interfaz. Por ejemplo:

- Con el panel «Capas» activo, F1 abre la página del panel «Capas».
- Con la ventana de configuración activa, F1 abre la página de la sección seleccionada.
- Con un cuadro o un panel de un comando abierto, F1 abre la página de ese comando.
- Con la pestaña «Inicio» y sin otro elemento activo, F1 abre la página de la pestaña «Inicio».

Si no hay una página de ayuda para el elemento activo de la interfaz, F1 abre esta portada. Para usar otra tecla, cambia el atajo
del comando `help` en [Atajos de teclado](configuracion/atajos.md).

## Soporte técnico

Para hacer una consulta a Digi21 o informar de un problema, pulsa el botón «Crear un ticket de soporte técnico»
de la barra de título, a la izquierda del signo de interrogación. Los pasos están en
[Informar de un problema](configuracion/acerca-de.md#informar-de-un-problema).

## Índice

- [Primeros pasos](primeros-pasos.md)
- [Abrir imágenes](abrir-imagenes.md)
- [Panel «Capas»](panel-capas.md)
- [Modelos digitales de superficies](modelos-digitales-de-superficies.md)
- [Pestaña «Inicio»](pestana-inicio/README.md)
- [Cuadro de comandos](cuadro-de-comandos.md)
- [Tareas en segundo plano](tareas-en-segundo-plano.md)
- [Tienda](tienda.md)
- [Configuración](configuracion/README.md)
- [Extensiones](extensiones/README.md)

## Ficheros de StereoSat

| Fichero o carpeta | Contenido |
|---|---|
| `%APPDATA%\StereoSat\StereoSat.WinUI.configuracion.json` | Las opciones de configuración |
| `%APPDATA%\StereoSat\StereoSat.WinUI.layout.xml` | La posición de los paneles |
| `%LOCALAPPDATA%\StereoSat\` | La malla del geoide, las extensiones instaladas y sus datos, y la autorización de uso |
| `%TEMP%\StereoSat.WinUI.log` | El registro de errores; envíalo si informas de un problema |

En la versión instalada desde Microsoft Store, Windows puede redirigir `%APPDATA%` y `%LOCALAPPDATA%` a la
carpeta de datos de la aplicación.
