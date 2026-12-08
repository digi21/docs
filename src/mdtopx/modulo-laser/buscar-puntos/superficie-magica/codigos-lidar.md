# Clases LiDAR
<!-- id: codigos-lidar -->

[Superficie mágica](/mdtopx/modulo-laser/buscar-puntos/superficie-magica/)

Este cuadro de diálogo, que abre el botón **Clases LiDAR...** del cuadro de [Superficie mágica](README.md), muestra en una tabla todas las clases que escribe la herramienta y la clase LiDAR con que se guarda cada una. Para cambiar una, pulse sobre su valor y elija otra en la lista, que tiene las clases LiDAR de la aplicación.

![Cuadro de diálogo Clases LiDAR de la Superficie mágica](../../../../images/clases-lidar-superficie-magica.png)

| Clase | Por defecto | Qué es |
| --- | --- | --- |
| **Sin clasificar** | 1 | Los puntos que la herramienta no clasifica. |
| **Suelo** | 2 | El terreno. |
| **Vegetación baja**, **media** y **alta** | 3, 4 y 5 | La vegetación, según su altura sobre el suelo. |
| **Edificación** | 6 | Los tejados y cubiertas. |
| **Ruido (puntos hundidos)** | 7 | Los puntos cuya cota es muy inferior a la del entorno, producido por algún error en la medida. |
| **Paredes y muros** | 91 | Las fachadas y los muros. |
| **Puntos aéreos (ruido alto)** | 18 | Los puntos registrados con una cota muy superior a la del entorno debido a un error de medida o al rebote del rayo sobre un objeto aéreo. |
| **Otros objetos** | 80 | Los puntos que no han podido ser identificados como vegetación, suelo o edificación, por ejemplo, mobiliario urbano. |
| **Tableros de puente** | 17 | Los tableros de los puentes sobre cauces y vías y las pasarelas, con sus pretiles y barandillas. La clase 17 representa los tableros de puente en el formato de archivo LAS de nubes de puntos. Las versiones anteriores traían 250: si ya había usado la herramienta, el cuadro conserva ese valor hasta que lo cambie. |
| **Calzada** | 11 | Las calles y carreteras: el asfalto y, en la zona urbana, las calles de fachada a fachada con sus aceras. |
| **Vehículos** | 82 | Los vehículos sobre la calzada o junto a ella. |
| **Cables** | 14 | Los conductores y cables de guarda de las líneas eléctricas. Sus puntos sintéticos llevan esta clase más 32 (46 por defecto). |
| **Apoyos** | 15 | Las torres y postes de las líneas eléctricas. |
| **Bancal** | 96 | Los muros que sujetan una terraza, con la casilla **Bancales** marcada y en una nube muy densa (ver [Bancales](README.md#bancales)). |

Las versiones anteriores traían 12 (Paredes), 13 (Aéreos), 90 (Otros), 35 (Calzada) y 103 (Vehículos). Para Paredes, Aéreos, Otros, Calzada y Vehículos, el cuadro ignora los códigos guardados por versiones anteriores y muestra los códigos por defecto de la tabla hasta que usted los cambie.

* **Valores por defecto**: Pone en la tabla las clases por defecto. No se guardan hasta que pulse **Aceptar**.
* **Aceptar**: Guarda las clases de la tabla y vuelve al cuadro de Superficie mágica, que muestra las nuevas junto a sus casillas.
* **Ayuda**: Abre esta página.
* **Salir**: Vuelve sin cambiar nada.

Ver qué clasifica la herramienta con cada clase en [Superficie mágica](README.md#qué-clasifica).
