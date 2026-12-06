# Receive timeout (seconds)
<!-- id: tiempo-de-espera-del-proveedor-de-ia -->
<!-- origen: d09988399c47c3de52cd536463e7045f083d89ec -->

Seconds that Digi3D.AI waits for the response of an AI provider before it cancels the request. Each provider in the [AI assistant](README.md) category has its own value.

The assistant does not receive the response in parts: the provider sends no data until it finishes generating it. If Digi3D.AI receives no data from the provider during this time, it cancels the request and the chat pane shows the message *the configured receive timeout (N s) expired*, with the configured value. Digi3D.AI does not repeat a request that was canceled by a timeout.

A large local model can take several minutes to respond, especially when the model must be loaded into memory to answer a request, or when it runs on the processor instead of the graphics card (see [Configuring Ollama](../../../asistente-ia/ollama.md)). If the receive timeout message appears and the server is still processing the request, increase that provider's receive timeout.

This value does not change the maximum time to connect to the server (15 s) or to send the request to it (60 s).

## Possible values

A whole number of seconds, greater than or equal to 30 and less than or equal to 86,400 (24 hours). If the value is outside that range, Digi3D.AI shows a warning when you click **Accept** and does not close the Configuration dialog.

These are the default values:

| Provider | Default timeout |
| :--- | :--- |
| Claude | 300 s (5 minutes) |
| OpenAI | 300 s (5 minutes) |
| Azure OpenAI | 300 s (5 minutes) |
| Kimi | 300 s (5 minutes) |
| OpenRouter | 300 s (5 minutes) |
| LM Studio | 1800 s (30 minutes) |
| Ollama | 1800 s (30 minutes) |
| OpenAI-compatible | 1800 s (30 minutes) |

When requesting the model list from the server, the chat pane uses a fixed timeout of 300 s.

If the entered value matches the default value of the provider, Digi3D.AI saves 0. If the saved value is 0 and a later version changes the default value of the provider, Digi3D.AI uses the new value.

The change takes effect when you click **Accept** in the Configuration dialog. If this provider is active in the chat pane, the pane creates a new assistant instance without the current conversation context.

<details>
<summary>Where it is stored</summary>

| Registry | `HKEY_CURRENT_USER\Software\Digi21\Digi3D.NET\App\Configuration` |
| :--- | :--- |
| Value | `<provider key>TimeoutSeconds` |
| Type | `REG_DWORD` |
| Default value | 0 (the default timeout of the provider is used) |

Provider keys are `Claude`, `OpenAI`, `AzureOpenAI`, `Kimi`, `OpenRouter`, `LMStudio`, `Ollama`, and `Generico`. For example, the Ollama timeout is in the `OllamaTimeoutSeconds` value.

If the value does not exist or is less than or equal to 0, Digi3D.AI uses the default timeout of the provider. If the stored value is between 1 and 29 seconds, inclusive, Digi3D.AI uses 30 s; if the stored value exceeds 86,400 seconds, Digi3D.AI uses 86,400 s.

This is a per-user _Windows_ value: it is not in the Digi3DNET.db file, and SQL statements in the [Advanced configuration](../../configuracion-avanzada.md) dialog do not modify it.

</details>
