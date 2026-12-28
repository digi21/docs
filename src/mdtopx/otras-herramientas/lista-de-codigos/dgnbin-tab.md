# Códigos de los archivos DGN (DGNBIN.tab)
<!-- id: dgnbin-tab -->

[Lista de códigos](/mdtopx/otras-herramientas/lista-de-codigos/)

Un archivo DGN de MicroStation no guarda códigos: cada elemento lleva un nivel, un estilo de línea, un color y un peso. Al abrir un DGN, MDTopX da un código a cada combinación de esos cuatro valores con una tabla, el archivo de texto **DGNBIN.tab**, que está en la misma carpeta que el DGN.

## Si no hay tabla

MDTopX la crea con todas las combinaciones del archivo y lo indica en el panel de resultados. Los códigos que genera tienen seis caracteres: el nivel y un número de orden, por ejemplo `20-001`, `20-002`… (`150-01` si el nivel tiene tres cifras).

La tabla vale para todos los DGN de la carpeta. Si al abrir otro aparecen combinaciones nuevas, MDTopX las añade al final, sin cambiar las que ya había.

Para usar tus propios códigos, abre DGNBIN.tab con el Bloc de notas, cambia los códigos de la primera columna y vuelve a abrir el DGN. MDTopX respeta las filas cambiadas.

## Formato

Una fila por combinación, con las columnas separadas por espacios:

```
// DGNBIN.tab - MDTopX
// Columnas: COD LV ST CO WT FONT GG CELL ALTO SIMB
001106 20 0 3 0 84 1106 "1" 1.5 @150
20-002 20 0 4 0
```

| Columna | Contenido |
| --- | --- |
| COD | Código de MDTopX. |
| LV | Nivel. |
| ST | Estilo de línea. |
| CO | Color. |
| WT | Peso. |
| FONT | Tipo de letra. MDTopX no la usa al leer. |
| GG | Grupo gráfico. Si no es 0, la fila se aplica a los elementos de ese grupo gráfico, sea cual sea su simbología. |
| CELL | Nombre de la celda. MDTopX no lo usa al leer. |
| ALTO | Altura del texto. MDTopX no la usa al leer. |
| SIMB | Símbolo. MDTopX no lo usa al leer. |

Solo son obligatorias las cinco primeras. Las líneas que empiezan por `/` son comentarios.

## De dónde sale cada código

Por este orden:

1. La fila de la tabla, si la tabla es tuya o si has cambiado el código de esa fila.
2. El nombre del nivel, si es un nombre propio (no `Default` ni `Level 20`) y todos los elementos del nivel tienen la misma simbología. Así, un DGN exportado con MDTopX conserva sus códigos.
3. La fila que generó MDTopX.
4. Un código nuevo, que se añade a la tabla.

## Si la tabla no la ha creado MDTopX

MDTopX no la modifica. Las combinaciones que faltan se leen con un código generado y se listan en el panel de resultados, para que las añadas. Se considera de MDTopX la tabla cuya primera línea es `// DGNBIN.tab - MDTopX`; si borras esa línea, MDTopX deja de modificarla.

Si la carpeta es de solo lectura, el DGN se abre igualmente y el panel de resultados avisa de que no se ha podido crear la tabla.
