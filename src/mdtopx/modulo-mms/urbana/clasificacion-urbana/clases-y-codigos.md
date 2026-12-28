# Clases y códigos
<!-- id: clases-y-codigos -->

[Clasificación urbana](../clasificacion-urbana.md)

Desde el cuadro de diálogo de la [clasificación urbana](../clasificacion-urbana.md) se pueden cambiar la clase LiDAR que recibe cada tipo de punto y el código vector de cada línea o elemento del inventario. **Valores por defecto** recupera los de esta página. Los valores se guardan con las preferencias de MDTopX.

## Clases LiDAR

| Tipo de punto | Clase por defecto |
| --- | --- |
| Calzada | 11 |
| Acera | 64 |
| Bordillo | 65 |
| Fachada (edificación) | 6 |
| Otro suelo | 2 |
| Objeto sin tipo | 1 |
| Sin clasificar | 1 |
| Copa de árbol | 5 |
| Farola | 81 |
| Vehículo | 82 |
| Barrera (quitamiedos, New Jersey, pretil de puente) | 83 |
| Señal | 85 |
| Bolardo | 87 |
| Mobiliario | 88 |
| Elemento de fachada | 89 |
| Alcorque | 76 |
| Bajo el pavimento (pozo) | 75 |
| Rejilla de pozo | 74 |
| Cable aéreo | 92 |
| Tronco | 93 |
| Poste y otros | 80 |
| Calzada inferida | 11 |
| Acera inferida | 64 |
| Bordillo inferido | 65 |
| Suelo inferido | 2 |
| Marca vial lineal | 67 |
| Marca vial superficial | 68 |
| Tapa de registro y sumidero | 73 |
| Cable inferido | 92 |
| Valla | 90 |
| Otro asfalto | 66 |
| Peatón | 97 |

La clase «Poste y otros» reúne los postes sin placa y los objetos sin tipo conocido que se apoyan en el suelo y tienen el tamaño del mobiliario urbano, de 0,4 a 3 m de alto y hasta 3 m de largo: una fuente, un bloque de hormigón, una jardinera, una señal de obra. Los objetos más grandes o más pequeños quedan sin clasificar.

La clase «Peatón» es la de las personas de pie y separadas de otros objetos, que se reconocen por el tamaño y por la forma de la cabeza. Las que van agachadas o muy juntas pueden quedar en «Poste y otros». Con la precisión de estas nubes, algún objeto del tamaño y la forma de una persona puede acabar en «Peatón».

Las clases «inferidas» del suelo son las de los puntos sintéticos del suelo que tapan los coches aparcados (solo con MMS). La de cable inferido, la de los puntos sintéticos que rellenan los huecos de un cable aéreo. Son las mismas clases que las de los puntos medidos: los puntos sintéticos se distinguen por su marca de sintético.

## Códigos vector

Un código vector tiene de 1 a 6 caracteres, sin espacios.

### Líneas de rotura

| Línea | Código por defecto |
|---|---|
| Bordillo abajo | BOR_AB |
| Bordillo arriba | BOR_AR |
| Pie de fachada | PIEFAC |
| Rígola (línea de aguas) | RIGOLA |
| Bordillo abajo inferido (bajo coches) | BORIAB |
| Bordillo arriba inferido (bajo coches) | BORIAR |
| Bordillo de una fila de coches | BORFIL |

### Inventario

| Elemento | Código por defecto |
|---|---|
| Marca vial lineal (eje) | LB_L |
| Marca vial superficial (contorno) | LB_S |
| Tapa redonda | TAPA_R |
| Alcorque | ALCORQ |
| Sumidero | SUMID |
| Fachada (alzado) | FACHAD |
| Puerta | PUERTA |
| Ventana | VENTAN |
| Tronco (pie y sección) | TRONCO |
| Centro de copa sin tronco | CCOPA |
| Copa (huella) | COPA |
| Cable aéreo | CABLE |
| Balcón | BALCON |
| Terraza | TERRAZ |
| Aire acondicionado | AIREAC |
| Otro elemento de fachada | ELEFAC |
| Objeto sin tipo | OBJETO |
| Farola | FAROLA |
| Poste | POSTE |
| Árbol (objeto) | ARBOL |
| Bolardo | BOLARD |
| Papelera | PAPEL |
| Banco | BANCO |
| Vehículo | VEHIC |
| Peatón | PEATON |
| Contenedor | CONTEN |
| Barrera | BARRER |
| Señal | SENAL |
| Valla | VALLA |

Las barreras y las vallas salen como una línea: su eje, generalizado en rectas y curvas suaves.
