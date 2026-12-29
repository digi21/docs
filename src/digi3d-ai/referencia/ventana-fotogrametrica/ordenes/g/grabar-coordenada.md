# GRABAR\_COORDENADA
<!-- id: grabar-coordenada -->

La orden GRABAR_COORDENADA graba las coordenadas X, Y y Z del terreno en las que está el cursor de la ventana fotogramétrica.

## Parámetros

No admite parámetros.

## Observaciones

Al ejecutar la orden, Digi3D.AI graba la coordenada, muestra el globo **Grabar coordenada** con los valores de X, Y y Z, y emite un pitido. Si la ventana fotogramétrica no tiene un modelo cargado, Digi3D.AI emite el sonido de error y no graba nada.

Digi3D.AI conserva una sola coordenada grabada para todas las ventanas fotogramétricas: si la ventana fotogramétrica tiene un modelo cargado, cada ejecución de GRABAR\_COORDENADA sustituye la coordenada grabada anteriormente. La coordenada grabada se conserva al cargar otro modelo y se pierde al cerrar Digi3D.AI. La orden [IR\_A\_COORDENADA\_GRABADA](/digi3d-ai/referencia/ventana-fotogrametrica/ordenes/i/ir-a-coordenada-grabada.md) lleva el cursor a la coordenada grabada.

Por ejemplo, en un par de imágenes muy grande puedes grabar la posición del cursor antes de ir a mirar otra zona y, a continuación, volver a esa posición sin alejar el zoom.

La orden no tiene opción de menú ni botón. Puedes asignar la orden a una tecla con la orden [TECLA](/digi3d-ai/referencia/ventana-de-dibujo/ordenes/t/tecla.md).

## Características de la orden

| Tipo de orden | [Orden inmediata](/digi3d-ai/referencia/ordenes/ordenes-no-interactivas.md) |
| :--- | :--- |
| Repite automáticamente | No |
| Opción del menú donde aparece la orden | _Esta orden no tiene asociada ninguna opción de menú_ |
| Barra de herramientas en la que aparece la orden | _Esta orden no tiene asociado ningún botón en ninguna barra de herramientas_ |
| Extensión | Digi3D.CommonCommands.dll |
| Implementación | Nativa |
| Variables relacionadas | No tiene variables relacionadas |
| Órdenes relacionadas | [IR\_A\_COORDENADA\_GRABADA](/digi3d-ai/referencia/ventana-fotogrametrica/ordenes/i/ir-a-coordenada-grabada.md) |
| Nombre interno | {0B7E5A1D-6C42-4F39-8A5E-91D3C2F4B760} |
