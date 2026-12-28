# Tienda
<!-- id: stereosat.panel.store -->

El panel «Tienda» instala [extensiones](extensiones/README.md), que añaden funciones a StereoSat, desde
stereosat.xyz. De forma predeterminada, el panel está oculto en el borde derecho de la ventana. Ábrelo con su pestaña «Tienda» o con
el comando `store` del [cuadro de comandos](cuadro-de-comandos.md). Necesita conexión a Internet.

![Panel «Tienda» con la lista de extensiones y la ficha de una de ellas](../images/stereosat-tienda.png)

## La lista y la ficha

La lista separa «Instaladas» y «Disponibles». Al seleccionar una extensión aparece su ficha, con las
pestañas «Detalles», «Instrucciones» y «Novedades».

| Control | Acción |
|---|---|
| «Buscar extensiones» | Filtra la lista |
| «Buscar con un código de acceso» | Muestra una extensión oculta con el código de 20 letras y cifras, o el enlace, que te ha enviado su desarrollador |
| «Actualizar el catálogo» | Vuelve a descargar la lista |
| «Cancelar la operación en curso» | Detiene la descarga o la instalación |
| «Cerrar la ficha» | Vuelve a la lista |
| «Ver la ficha en stereosat.xyz» | Abre la ficha en el navegador |

## Instalar una extensión

1. Selecciona la extensión.
2. Pulsa «Instalar».
3. Confirma en el cuadro «Instalar …». La extensión ejecuta código en tu equipo con los mismos permisos que
   StereoSat; Digi21 revisa cada versión antes de publicarla.
4. Cierra StereoSat y vuelve a abrirlo. Las extensiones se cargan al arrancar.

Las extensiones se instalan en `%LOCALAPPDATA%\StereoSat\extensions`.

## Licencia y demostración

Una extensión de pago necesita que este equipo tenga activada una licencia del módulo de la extensión
(ver [«Licencias»](configuracion/licencias.md)). Algunas ofrecen una demostración gratuita durante un número
de días.

1. Selecciona la extensión.
2. Pulsa «Pedir una demostración».
3. Si el cuadro «Este equipo no está activado» aparece, continúa: StereoSat abre la página de registro en el
   navegador y muestra el código en la sección «Licencias». Aprueba el registro. StereoSat vuelve a pedir la
   demostración.
4. Si la extensión no está instalada, instálala. Reinicia StereoSat.

Cada cuenta y cada equipo pueden tener una sola demostración por módulo.

Si ejecutas un comando de una extensión de pago sin una licencia para esa extensión, StereoSat muestra
«Licencia necesaria» con el botón «Abrir la Tienda».

## Actualizar y desinstalar

StereoSat comprueba las versiones nuevas y muestra un aviso sobre la imagen con el botón «Abrir la Tienda».
Para actualizar, pulsa «Instalar la versión …» y reinicia StereoSat. Para quitar una extensión, pulsa
«Desinstalar».

Las versiones beta (de prueba) se instalan con «Instalar la versión beta …». Pulsa «Volver a la versión estable …»
para sustituir la versión beta instalada de la extensión por su versión estable.

## Mensajes frecuentes

| Mensaje | Qué hacer |
|---|---|
| «No se ha podido descargar el catálogo o la lista de versiones retiradas de stereosat.xyz.» | Comprueba la conexión y pulsa «Actualizar el catálogo» |
| «Requiere StereoSat … o posterior» | Pulsa «Actualizar StereoSat en Microsoft Store» |
| «El paquete descargado no coincide con el manifiesto firmado; no se ha instalado.» | Vuelve a instalar la extensión |
| «La versión … se publicó después del fin del soporte de tu licencia (…)» | Renueva el soporte o adquiere una licencia nueva |
| «Licencia activada. Reinicia StereoSat para cargar la extensión.» | Reinicia StereoSat |
