# Memorizar parámetros
<!-- id: memorizar-parametros -->

Si se activa, se memorizan parámetros como las coordenadas, el nivel de zoom, etc., para recuperarlos la próxima vez que se cargue el modelo.

## Valores posibles

* **Sí**. Se memorizan los parámetros del modelo para recuperarlos la próxima vez que cargues el modelo.
* **No**. No se memorizan los parámetros del modelo.

Si un modelo no tiene una posición memorizada, el cursor se coloca en el punto de origen del modelo. Con los sensores **Cónico (estereoscópico)** y **Satélite RPC (estereoscópico)**, Digi3D.AI busca un [punto del terreno](/digi3d-ai/referencia/ventana-fotogrametrica/ordenes/i/ir-a-punto-origen.md) próximo al punto de origen del modelo y, si lo encuentra, mueve el cursor al punto encontrado.

<details>
<summary>Dónde se almacena</summary>

| Registro | `HKEY_CURRENT_USER\Software\Digi21\Digi3D.NET\App\Configuration\Scroll` |
| :--- | :--- |
| Valor | `MemorizarParametros` |
| Tipo | `REG_DWORD` |
| Valor por defecto | 1 |

Es un valor de cada usuario de _Windows_: no está en el archivo Digi3DNET.db y las sentencias SQL del cuadro de diálogo [Configuración avanzada](../../configuracion-avanzada.md) no lo modifican.

</details>
