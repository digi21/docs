# VirtuaLand Editar
<!-- id: virtualand-editar -->

[Ficha de herramientas VirtuaLand](/mdtopx/fichas-de-herramientas/ficha-de-herramientas-virtualand/)

Las principales herramientas del módulo VirtuaLand están agrupadas en esta sección y son las siguientes:

* [**Suavizado**](../../modulo-virtualand/suavizado.md): Herramienta destinada al suavizado de un modelo digital de tipo DEM utilizando el algoritmo de Splines cúbicos
* **Insertar líneas de ruptura**: Añade al DEM las líneas de un dibujo (BIN, GeoPackage, DXF, DGN…) como líneas de ruptura. Se suman a las que ya tenga. Después las usa el [suavizado](../../modulo-virtualand/suavizado.md) con la opción **Respetar líneas de ruptura**.
* **Borrar líneas de ruptura**: Quita del DEM todas sus líneas de ruptura, previa confirmación. Las cotas de la rejilla no cambian. No se puede deshacer. Solo está activa si el DEM tiene líneas de ruptura.
* [**Rellenar huecos**](../../modulo-virtualand/rellenar-huecos.md): Herramienta destinada al relleno de huecos interiores de la rejilla, por medio de la interpolación con los puntos vecinos.
* **Borra vértices por cercado**: Este comando permite borrar vértices de la rejilla seleccionándolos mediante un cercado. Para definir el cercado se van definiendo sus vértices mediante el botón izquierdo del ratón finalizando dicha definición con el botón derecho del ratón. Todos los puntos que queden en el interior del cercado serán seleccionados y serán borrados si se acepta pulsando el botón izquierdo del ratón o cancelando con el botón derecho del ratón.
* [**Borra en límites**](../../modulo-virtualand/borra-en-limites.md): Esta herramienta permitirá borrar puntos de la rejilla dentro o fuera de límites
* [**Borra por altitudes**](../../modulo-virtualand/borra-por-altitudes.md): Esta herramienta permite borrar puntos de la rejilla en función de la altitud de dichos puntos
* [**Copiar a DEM nuevo**](../../modulo-virtualand/seleccionar-nodos-de-un-dem.md#copiar-a-dem-nuevo): Abre un DEM nuevo con los nodos seleccionados de la rejilla, con el mismo paso y la malla alineada con la original. Los nodos se seleccionan con las herramientas de selección de la ficha Editar.
