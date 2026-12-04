# Perfiles en pantalla
<!-- id: perfiles-en-pantalla-mdt -->

[Ficha de herramientas Herramientas MDT](./)

En el epígrafe **Perfiles** están agrupados los comandos para ver en pantalla el perfil de un modelo digital del terreno a lo largo de una línea, moverlo a un lado y a otro de esa línea y editar el modelo desde el perfil. Funcionan como los de [Editar mediante perfil](../ficha-de-herramientas-puntos-lidar/editar-mediante-perfil.md) de la ficha Puntos LiDAR, con los mismos iconos. A diferencia de las nubes de puntos, no se pide un ancho de corte: el modelo digital es una superficie continua y la línea se proyecta directamente sobre él.

Estas herramientas están disponibles cuando el documento activo es un modelo digital de tipo TIN o un DEM de paso fijo (los DEM de paso variable no tienen perfil).

* **Definir perfil**: Pide dos puntos en la ventana del modelo. La línea del perfil se dibuja en rojo sobre el modelo y la ventana se divide: abajo aparece el corte del modelo en alzado, visto de frente y con el primer punto a la izquierda. En un TIN, además del terreno, se cortan los objetos del MDT que estén visibles, cada uno con su color. En un DEM, el corte se interpola dentro de cada celda y se interrumpe donde a la celda le falta algún nodo. La exageración vertical se calcula para que el corte ocupe la mitad de la altura de la ventana. Al mover el cursor por la ventana del perfil, la barra de estado muestra las coordenadas del terreno sobre el plano vertical de la línea. Para cerrar el perfil se vuelve a pulsar este botón. Se recomienda definir la línea con una vista cenital.
* **Distancia**: Indica la distancia, en metros, a la que se mueve el perfil con los dos comandos siguientes. El valor se guarda para las siguientes sesiones; por omisión es de 10 m.
* **Mover izquierda**: Desplaza la línea del perfil la distancia indicada hacia la izquierda, mirando del primer punto al segundo, y vuelve a calcular el corte. Así se puede recorrer la zona perfil a perfil.
* **Mover derecha**: Igual que el anterior, hacia la derecha de la línea.
* **Seleccionar**: Permite seleccionar los vértices del TIN o los nodos del DEM desde la ventana del perfil. En esa ventana se muestran en blanco los vértices que están a menos de la mitad de la distancia entre perfiles de la línea, y en amarillo los que están seleccionados. En un DEM se muestran además, en gris, los nodos de las celdas que corta la línea aunque estén más lejos: son los que dan la cota del corte, y también se pueden seleccionar. Se dibuja una línea en la ventana del perfil, con tantos puntos como se desee con el botón izquierdo, y se termina con el botón derecho; con la tecla MAYÚS pulsada, los vértices se añaden a la selección que ya hubiera. La selección queda en la ventana del modelo, de modo que se puede seguir trabajando con ella con el resto de herramientas. Hay cuatro formas de seleccionar:
  * **Seleccionar arriba**: Selecciona los vértices que están verticalmente por encima de la línea dibujada.
  * **Seleccionar abajo**: Selecciona los vértices que están verticalmente por debajo de la línea dibujada.
  * **Seleccionar izquierda**: Selecciona los vértices que están horizontalmente a la izquierda de la línea dibujada.
  * **Seleccionar derecha**: Selecciona los vértices que están horizontalmente a la derecha de la línea dibujada.

## Borrar vértices desde el perfil

Con vértices o nodos seleccionados, la tecla Supr o el comando Borrar los eliminan, tanto si está activa la ventana del modelo como la del perfil. Mientras el perfil está abierto, el programa pregunta si se desean cubrir los huecos que dejan los puntos borrados:

* **Sí**: En un TIN, se borran los vértices y se vuelve a triangular la zona, como con Borra vértices por cercado. En un DEM, cada nodo borrado toma la cota interpolada entre los nodos válidos más cercanos de su fila y de su columna; en el borde, la del nodo válido más cercano. El modelo y el perfil quedan sin hueco.
* **No**: Se borran los vértices junto con sus triángulos (en un DEM, los nodos quedan sin cota) y queda un hueco en el modelo; si la línea del perfil lo cruza, el corte aparece interrumpido.
* **Cancelar**: No se borra nada.

Cualquier cambio en el modelo, desde la ventana del perfil o desde la del modelo, se refleja en el perfil sin cambiar el encuadre de su ventana.
