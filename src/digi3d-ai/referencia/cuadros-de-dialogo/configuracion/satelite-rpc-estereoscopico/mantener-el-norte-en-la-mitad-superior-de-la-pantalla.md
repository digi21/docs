# Mantener el norte en la mitad superior de la pantalla
<!-- id: mantener-el-norte-en-la-mitad-superior-de-la-pantalla -->

Indica si Digi3D.AI gira 180 grados las dos imágenes de un par del sensor Satélite RPC (estereoscópico) cuando el norte quedaría en la mitad inferior de la pantalla. RPC significa coeficientes polinómicos racionales, del inglés Rational Polynomial Coefficients.

Al cargar un par, el sensor gira las dos imágenes para que la paralaje (la diferencia de posición de un mismo punto del terreno entre la imagen izquierda y la imagen derecha) quede horizontal. Según la geometría de la toma, el norte puede quedar en cualquier dirección de la pantalla. Consulta [Orientación de los pares estereoscópicos en la pantalla](../../../ventana-fotogrametrica/sensores/rpc/orientacion-de-los-pares-en-pantalla.md).

Digi3D.AI lee esta opción cada vez que carga un par. Un cambio de la opción no modifica el par que ya está cargado: se aplica al cargar otro par o al cargar de nuevo el mismo.

## Valores posibles

* **Sí**. Digi3D.AI calcula el ángulo que forma el norte con la vertical de la pantalla, en grados sexagesimales y en sentido horario: 0 grados si el norte apunta hacia arriba, 90 grados si apunta hacia la derecha y −90 grados si apunta hacia la izquierda. Si ese ángulo es menor o igual que −90 grados o mayor que 90 grados, el norte quedaría en la mitad inferior de la pantalla. En ese caso, Digi3D.AI gira 180 grados las dos imágenes y conmuta la opción **Intercambiar ojos** del panel [Propiedades de visualización](../../../paneles/propiedades-de-visualizacion.md), de modo que la imagen izquierda se presenta al ojo derecho y el relieve no se invierte. Si el ángulo está en el intervalo (−90, 90] grados, Digi3D.AI no gira las imágenes más allá del giro que deja horizontal la paralaje.
* **No** \(valor por defecto\). Digi3D.AI solo gira las imágenes para dejar horizontal la paralaje y el norte puede quedar en cualquier dirección de la pantalla.

## Dirección del norte con la opción en Sí

Con la opción en **Sí**, el norte queda en la mitad superior de la pantalla. La dirección concreta depende de la toma:

* En las pasadas descendentes de los satélites heliosíncronos (satélites cuya órbita pasa sobre cada latitud a la misma hora solar local), el norte queda arriba a la derecha.
* En las pasadas ascendentes de esos satélites, el norte queda arriba a la izquierda.
* En los pares de radar de apertura sintética (SAR, *Synthetic Aperture Radar*) de ICEYE, el norte queda arriba. Consulta la extensión [ICEYE](../../../ventana-fotogrametrica/sensores/rpc/extensiones/iceye.md).

<details>
<summary>Dónde se almacena</summary>

| Registro | `HKEY_CURRENT_USER\Software\Digi21\Digi3D.NET\Digi3D\Extensiones\Digi3D.RPC` |
| :--- | :--- |
| Valor | `MantenerNorteEnMitadSuperior` |
| Tipo | `REG_DWORD` |
| Valor por defecto | 0 |

Digi3D.AI guarda `MantenerNorteEnMitadSuperior` en el registro de cada usuario de _Windows_: no está en el archivo Digi3DNET.db y las sentencias del lenguaje de consulta estructurada (SQL) del cuadro de diálogo [Configuración avanzada](../../configuracion-avanzada.md) no lo modifican.

</details>
