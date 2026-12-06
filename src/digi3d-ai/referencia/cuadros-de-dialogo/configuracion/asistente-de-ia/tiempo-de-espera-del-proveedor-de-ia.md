# Tiempo de espera de recepción (segundos)
<!-- id: tiempo-de-espera-del-proveedor-de-ia -->

Segundos que Digi3D.AI espera la respuesta de un proveedor de IA antes de cancelar la petición. Cada proveedor de la categoría [Asistente de IA](README.md) tiene su propio valor.

El asistente no recibe la respuesta por partes: el proveedor no envía datos hasta que termina de generarla. Si Digi3D.AI no recibe datos del proveedor durante este tiempo, cancela la petición y el panel de chat muestra el mensaje *se ha agotado el tiempo de espera de recepción configurado (N s)*, con el valor configurado. Digi3D.AI no repite una petición cancelada por tiempo de espera.

Un modelo local grande puede tardar varios minutos en responder, especialmente cuando el modelo debe cargarse en memoria para responder a una petición, o si se ejecuta en el procesador en lugar de en la tarjeta gráfica (ver [Configurar Ollama](../../../asistente-ia/ollama.md)). Si aparece el mensaje de tiempo de espera de recepción agotado y el servidor sigue procesando la petición, aumenta el tiempo de espera de recepción de ese proveedor.

Este valor no cambia el tiempo máximo para conectar con el servidor (15 s) ni para enviarle la petición (60 s).

## Valores posibles

Un número entero de segundos, mayor o igual que 30 y menor o igual que 86.400 (24 horas). Si el valor está fuera de ese rango, Digi3D.AI muestra un aviso al pulsar **Aceptar** y no cierra el cuadro Configuración.

Estos son los valores por defecto:

| Proveedor | Tiempo de espera por defecto |
| :--- | :--- |
| Claude | 300 s (5 minutos) |
| OpenAI | 300 s (5 minutos) |
| Azure OpenAI | 300 s (5 minutos) |
| Kimi | 300 s (5 minutos) |
| OpenRouter | 300 s (5 minutos) |
| LM Studio | 1800 s (30 minutos) |
| Ollama | 1800 s (30 minutos) |
| OpenAI-compatible | 1800 s (30 minutos) |

Para solicitar la lista de modelos al servidor, el panel de chat usa un tiempo de espera fijo de 300 s.

Si el valor escrito es igual al valor por defecto del proveedor, Digi3D.AI guarda 0. Si el valor guardado es 0 y una versión posterior cambia el valor por defecto del proveedor, Digi3D.AI usa el valor nuevo.

El cambio se aplica al pulsar **Aceptar** en el cuadro Configuración. Si el proveedor es el activo en el panel de chat, el panel crea una nueva instancia del asistente sin el contexto de la conversación en curso.

<details>
<summary>Dónde se almacena</summary>

| Registro | `HKEY_CURRENT_USER\Software\Digi21\Digi3D.NET\App\Configuration` |
| :--- | :--- |
| Valor | `<clave del proveedor>TimeoutSeconds` |
| Tipo | `REG_DWORD` |
| Valor por defecto | 0 (se usa el tiempo de espera por defecto del proveedor) |

Las claves de proveedor son `Claude`, `OpenAI`, `AzureOpenAI`, `Kimi`, `OpenRouter`, `LMStudio`, `Ollama` y `Generico`. Por ejemplo, el tiempo de espera de Ollama está en el valor `OllamaTimeoutSeconds`.

Si el valor no existe o es menor o igual que 0, Digi3D.AI usa el tiempo de espera por defecto del proveedor. Si el valor almacenado está entre 1 y 29 segundos, ambos incluidos, Digi3D.AI usa 30 s; si el valor almacenado supera 86.400 segundos, Digi3D.AI usa 86.400 s.

Es un valor de cada usuario de _Windows_: no está en el archivo Digi3DNET.db y las sentencias SQL del cuadro de diálogo [Configuración avanzada](../../configuracion-avanzada.md) no lo modifican.

</details>
