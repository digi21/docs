# Vectorial de la Superficie mágica
<!-- id: vectorial-superficie-magica -->

[Superficie mágica](README.md)

Este cuadro de diálogo elige qué elementos tiene el vectorial de una nube clasificada con la [Superficie mágica](README.md) y con qué códigos. El vectorial sale de las clases de los puntos, así que se puede calcular al terminar la clasificación o después, sobre una nube retocada a mano. Abren el cuadro:

* La orden **Vectorial SM**, del panel **Superficie mágica** de la [ficha Clasificar LiDAR](/mdtopx/fichas-de-herramientas/ficha-de-herramientas-clasificar-lidar.md). Calcula el vectorial de la nube ya clasificada, sin cambiar las clases de sus puntos. Con un archivo de nube de puntos usa ese archivo; con un proyecto, después de **Aceptar** se eligen los archivos, y el vectorial se calcula con todos a la vez, de modo que un edificio partido entre dos archivos sale entero.
* El botón **Vectorial...** del cuadro de la [Superficie mágica](README.md), para el vectorial que se calcula al terminar la clasificación con la casilla **Vectorial al terminar**.

Las dos usan las mismas opciones. El vectorial se abre en un documento nuevo titulado «Vectorial de» seguido del título del documento de origen, y el [panel de Resultados](../../../introduccion/paneles-de-la-aplicacion/panel-resultados.md) muestra cuántos edificios, patios, calzadas, puentes y vehículos ha encontrado.

![Cuadro de diálogo Vectorial de la Superficie mágica](../../../../images/vectorial-superficie-magica.png)

* **Huellas de los edificios y sus patios**: La huella de cada edificio, con lados rectos, y la de sus patios, a la cota del suelo, a partir de los puntos de las clases de edificación y de suelo.
* **En 3D: cuerpos con sus cubiertas y aristas**: Además de la huella, divide cada edificio en cuerpos, que son las partes de su huella con la cubierta a distinta altura (por ejemplo, una torre y un cuerpo bajo). Cada cuerpo sale como un prisma: el contorno de su cubierta a su cota y una línea vertical en cada vértice, desde el suelo o desde la cubierta del cuerpo en el que se apoya. La huella sigue a la cota del suelo. Solo se puede marcar si **Huellas de los edificios y sus patios** está marcada.
* **Calzada: bordes y ejes**: Los bordes y el eje de la calzada, en rectas y arcos, a su cota, a partir de los puntos de la clase de calzada. Los vehículos y los tableros de los puentes cuentan como calzada, de modo que la calzada no se corta bajo un vehículo ni sobre un puente.
* **Contorno de los puentes**: El contorno del tablero de cada puente, con lados rectos.
* **Contorno de los vehículos**: El rectángulo mínimo que encierra los puntos de cada vehículo, a la cota más baja de sus puntos.

Por defecto están marcadas todas las casillas salvo **En 3D: cuerpos con sus cubiertas y aristas**. Las clases de los puntos son las del cuadro [Clases LiDAR](codigos-lidar.md) de la Superficie mágica. Los puntos sintéticos no cuentan.

* [**Códigos...**](codigos-vectorial.md): Abre el cuadro donde se cambia el código de cada elemento del vectorial.
* **Aceptar**: Con la orden **Vectorial SM**, guarda las opciones y calcula el vectorial; desde el cuadro de la Superficie mágica, vuelve a él con las opciones nuevas. Si no hay ninguna casilla marcada, avisa y el cuadro sigue abierto.
* **Ayuda**: Abre esta página.
* **Salir**: Vuelve sin cambiar nada.
