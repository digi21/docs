# Pestaña Selección
<!-- id: lop.tab.edit -->

La pestaña **Selección** selecciona puntos de las nubes para borrarlos, clasificarlos, recuperarlos o aislarlos, y copia coordenadas.

## Grupo Herramientas de selección

| Botón | Volumen que selecciona |
|---|---|
| [**Esfera**](esfera.md) | Una esfera alrededor del punto señalado. |
| [**Polilínea**](polilinea.md) | Los puntos cercanos a una línea de varios vértices. |
| [**Caja**](caja.md) | Una caja con cualquier orientación. |
| [**Caja aplomada**](caja-aplomada.md) | Una caja con los lados verticales u horizontales. |
| [**Selección con cilindro**](cilindro.md) | Un cilindro en la dirección de la mirada. |

El grupo contiene además estos tamaños:

| Control | Predeterminado | Qué ajusta |
|---|---|---|
| **Radio (unidades de la nube)** | 0,5 | Radio de la esfera y del cilindro, y distancia máxima a la polilínea de los puntos seleccionados. |
| **Profundidad (unidades de la nube)** | 5 | Longitud del cilindro. |
| **Margen (unidades de la nube)** | 0,05 | Distancia que se desplaza hacia fuera cada cara de la caja. |

## Grupo Punto

El botón [**Copiar coordenadas**](copiar-coordenadas.md) copia al portapapeles las coordenadas de los puntos que señalas.

## Cómo se usa una herramienta de selección

1. Pulsa el botón de la herramienta. Sobre la nube aparecen las medidas del volumen y el número de puntos seleccionados.
2. Marca el volumen como indica la página de la herramienta.
3. Comprueba la selección. La selección queda en pausa: puedes mover la cámara para mirar desde otro sitio.
4. Aplica una acción con los botones del visor o con las teclas.

| Botón o tecla | Acción |
|---|---|
| **Borrar** (`Intro`) | Borra los puntos seleccionados. |
| **Clasificar** (`C`) | Asigna a los puntos la clase elegida en [la pestaña Acciones](../acciones/README.md), 2 de forma predeterminada. |
| **Aislar** (`A`) | Muestra solo la región seleccionada. La herramienta **Polilínea** no permite aislar. |
| **Restaurar** (`R`) | Recupera los puntos borrados que están dentro del volumen. |
| **Continuar** (`Espacio`) | Reanuda la definición del volumen. |
| **Cancelar** (`Esc`) | Descarta la selección. |

Los demás comportamientos son comunes:

* `Espacio` también pone en pausa una selección a medio marcar. Si todavía no hay volumen, el visor muestra solo **Continuar** y **Cancelar**.
* Después de **Borrar**, **Clasificar** o **Restaurar**, la herramienta continúa activa para otra selección. La barra de estado indica cuántos puntos del nivel de detalle y cuántas nubes ha cambiado la acción, o «La selección no contiene puntos.».
* **Aislar** termina la herramienta. Las ediciones siguientes se limitan a la región aislada hasta que quitas el aislamiento en [la pestaña Vista aislada](../vista-aislada/README.md).
* `Esc` sin pausa termina la herramienta.
* `Ctrl` y la rueda cambian el ángulo de visión de la cámara.

## Botones de la barra de título relacionados

| Botón | Qué hace |
|---|---|
| **Deshacer** y **Rehacer** | Deshacen o rehacen el último cambio. |
| **Historial** | Muestra los cambios registrados, con la fecha, la operación y la tabla o el número de nubes. |
| **Exportar nube** | Guarda una nube en un fichero LAS, LAZ o E57 con sus ediciones confirmadas y sus puntos añadidos. Una nube remota solo se puede exportar si el propietario lo permite en el catálogo. Sin la licencia `lop.exportacion`, el botón solo ofrece las nubes cuyas ediciones confirmadas hizo una extensión con permiso de exportación; si no hay ninguna, muestra el aviso de licencia necesaria. |
