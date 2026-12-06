# Filtrar transversales
<!-- id: filtrar-transversales -->

[Viales General](../../fichas-de-herramientas/ficha-de-herramientas-viales/viales-general.md)

Muestra solo los perfiles transversales del vial que cumplen unas condiciones: los de un tramo de PK, los de un gálibo, los de un
bombeo o un peralte, los de un ancho, los que tienen terreno o los que tienen techo (pasos superiores y túneles).

## Cómo se usa

Con la vista de transversales de un documento de viales, en la pestaña **Transversales**, grupo **Filtro**, pulse **Filtrar...**.
Escriba las condiciones y pulse **Aceptar**. Solo se dibujan los transversales que cumplen todas, y **Anterior** y **Siguiente**
pasan solo por ellos. El panel de información dice cuántos se ven. **Quitar filtro** vuelve a mostrarlos todos.

Si ningún transversal cumple el filtro, se dice y se queda el que había. El filtro vale para el vial que se ve y para los que se
elijan después, hasta que se quite. No se guarda con el documento.

## El cuadro de diálogo

Cada condición tiene un mínimo y un máximo. Uno vacío no limita; con los dos vacíos, la condición no cuenta. Los números admiten
punto o coma decimal.

| Campo | Significado |
|---|---|
| PK (m) | El PK del transversal. |
| Gálibo (m) | Lo más bajo que queda entre el techo (un paso superior o un túnel) y la rasante o, sin rasante, el terreno. Un transversal sin techo no cumple ninguna condición de gálibo. |
| Pendiente izquierda (%) y Pendiente derecha (%) | La pendiente de la rasante de cada lado, del eje al borde de la plataforma (sin la cuneta ni el talud de una sección tipo; si el transversal no tiene marcada la plataforma, hasta su último punto), en tanto por ciento: negativa si baja. Con bombeo, unos -2 % a los dos lados; con peralte, un lado sube y el otro baja. Sin rasante en el eje o sin rasante a ese lado, no la cumple. |
| Ancho de la rasante (m) | El de la plataforma: de un borde al otro (sin las cunetas ni los taludes); si no está marcada, de su primer punto al último. |
| Solo los que tienen terreno | Los que llevan terreno. |
| Solo los que tienen techo | Los que llevan techo: los de los pasos superiores y túneles. |

Por ejemplo, para ver los transversales con menos de 5 m de gálibo, escriba 5 en el máximo del gálibo; para ver los que tienen
más de un 4 % de peralte hacia la derecha, -4 en el máximo de la pendiente derecha.
