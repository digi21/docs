# Memorize parameters
<!-- id: memorizar-parametros -->
<!-- origen: 07e8bd7b7bfcc18f14fb9daa608cc275ed1d00ce -->

If enabled, parameters such as coordinates, zoom level, etc. are remembered for retrieval the next time the model loads.

## Possible values

* **Yes**. Model parameters are remembered for retrieval the next time you load the model.
* **No**. Model parameters are not remembered.

If a model has no remembered position, the cursor is placed at the model origin. With the **Conical (Stereoscopic)** and **RPC Satellite (stereoscopic)** sensors, Digi3D.AI searches for a [terrain point](/digi3d-ai/referencia/ventana-fotogrametrica/ordenes/i/ir-a-punto-origen.md) close to the model origin and, if the search finds one, moves the cursor to the point found.

<details>
<summary>Where it is stored</summary>

| Registry | `HKEY_CURRENT_USER\Software\Digi21\Digi3D.NET\App\Configuration\Scroll` |
| :--- | :--- |
| Value | `MemorizarParametros` |
| Type | `REG_DWORD` |
| Default value | 1 |

This is a per-user _Windows_ value: it is not in the Digi3DNET.db file, and SQL statements in the [Advanced configuration](../../configuracion-avanzada.md) dialog do not modify it.

</details>
