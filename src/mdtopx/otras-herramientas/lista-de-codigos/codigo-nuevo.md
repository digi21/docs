# Código Nuevo
<!-- id: codigo-nuevo -->

[Lista de códigos](/mdtopx/otras-herramientas/lista-de-codigos/)

Desde este cuadro de diálogo se puede crear o editar un código de entidad. La aplicación diferencia las entidades geográficas por códigos, de tal manera que cada código tendrá su propia simbología, pudiendo diferenciar visualmente las entidades geográficas que aparecen en el archivo. En este cuadro de diálogo aparecen los siguientes campos a rellenar:

* **Nombre del código**: Se especificará el nombre del código nuevo, o en caso de no ser un código nuevo, se editará el existente. Este código designará el tipo de entidad cartográfica.
* **Tipo de entidad**: Podrá ser línea \(C) o texto \(T). Dentro del tipo línea también se incluirían las entidades puntuales. En caso de estar introduciendo una tipología LiDAR nuevo o un nuevo eco, este campo no se mostrará
* **Grosor**: Se especificará un grosor de línea entre 0 y 10.
* **Estilo de línea**: Podrá ser _Sólida_ \(línea continua), _Líneas_ \(línea a trazos), _Puntos_ \(línea a puntos), _Línea-Punto_, _Línea-Punto-Punto_. En caso de estar introduciendo una tipología LiDAR nuevo o un nuevo eco, este campo no se mostrará.
* **Color**: Se podrá especificar un color desde la paleta de color de Windows.
* **Nemotécnico**: Se podrá asignar un texto explicativo o descripción del código nuevo. Este campo es opcional.
* **Relleno**: Indica si las entidades cerradas con este código se ven rellenas y con qué color. Solo se activa con el tipo línea. En caso de estar introduciendo una tipología LiDAR nueva o un nuevo eco, este grupo no se mostrará.
  * **Rellenar si está cerrada**: Con esta casilla marcada, las entidades cerradas se rellenan. Por defecto está sin marcar.
  * **Color del perímetro**: Con esta casilla marcada, el relleno tiene el color de la línea y, si este cambia, cambia con él. Es la opción por defecto.
  * **Color del relleno**: Con la casilla anterior sin marcar, permite elegir otro color desde la paleta de color de Windows.
* **Total ecos**: En caso de estar introduciendo un eco LiDAR nuevo, este valor indicará la cantidad total de ecos de registro.

## Relleno de las entidades cerradas

Para ver los rellenos hay que activar la opción **Superficies** del epígrafe [Vista](/mdtopx/fichas-de-herramientas/ficha-de-herramientas-inicio/vista.md) de la ficha de herramientas Inicio; al abrir un archivo está desactivada. Con la opción **Opacidad** se indica cuánto dejan ver lo que tienen detrás.

Una entidad está cerrada si su último vértice coincide en planta con el primero. Las entidades abiertas y los textos no se rellenan.

El relleno es una superficie en 3D que pasa por todos los vértices de la entidad: el de una cubierta inclinada sigue su pendiente y el de una fachada es una pared vertical. Si los vértices no están en un mismo plano, la superficie se forma con triángulos entre ellos.

Un contorno cerrado dentro de otro no hace un hueco en su relleno.

### Paredes de los prismas

Algunas herramientas dibujan los edificios, las barreras o los muros con sus aristas: un contorno cerrado arriba, a veces otro abajo, y una línea vertical en cada vértice, todo con el mismo código. Si ese código se rellena, también se rellenan las paredes:

* **Con contorno abajo y arriba**: Si los dos tienen los mismos vértices en planta, las paredes van de uno a otro, aunque falte alguna línea vertical.
* **Solo con contorno arriba**: Las paredes van entre cada dos líneas verticales seguidas que llegan al contorno. Si en una esquina falta la línea vertical, los dos lados de esa esquina se quedan sin pared.

En las cubiertas a varias aguas, el triángulo de la fachada que queda bajo la cumbrera no se rellena.

Los documentos de trabajo (nube, imagen, MDT o dibujo abiertos con el visor) no muestran estos rellenos.
