# Juntar entidades cercanas
<!-- id: juntar-entidades-cercanas -->

[Elementos](/mdtopx/fichas-de-herramientas/ficha-de-herramientas-editar/editar-elementos.md)

Esta herramienta une las líneas abiertas que tienen el mismo código y cuyos extremos están cerca. El hueco se cubre con un tramo recto y las dos líneas quedan convertidas en una sola.

Se encuentra en la ficha **Editar**, con el nombre **Juntar cercanas**.

## Qué extremos se unen

* Un extremo se une solo con **el más cercano**, y solo si el otro también lo tiene a él como el más cercano. Nunca se une con uno más lejano por encima de un vecino más próximo.
* Si en un sitio se juntan tres extremos, se unen los dos más próximos entre sí y el tercero queda libre.
* Los extremos que ya tocan a otra línea del mismo código no buscan pareja. Si en un punto coinciden los extremos de dos líneas del mismo código y no acaba ninguna otra, las dos quedan unidas en una.

La línea resultante conserva el código y los atributos de una de las dos, y recibe también los atributos de la otra.

Si después de ejecutarla quedan huecos que interesa cerrar, se puede volver a ejecutar: en la nueva pasada, el más cercano de cada extremo se busca entre los que han quedado libres.

## Opciones del cuadro de diálogo

* **Máxima distancia**: distancia máxima en planta entre dos extremos para unirlos, en metros. Con 0 no hay límite.
* **Desvío máximo**: ángulo máximo, en grados, entre la prolongación de cada línea y el tramo que cubre el hueco. Sirve para no unir líneas que no siguen la misma dirección. Con 0 no hay límite.
* **Unir puntos**: une también los puntos sueltos que tienen el mismo código. Los puntos pasan a ser vértices de la línea.
* **Permitir cerrar entidades**: una línea se puede cerrar sobre sí misma. Solo se cierra si sus dos extremos son los más cercanos entre sí y el hueco es pequeño respecto a su longitud.
* **Permitir voltear**: permite unir dos líneas por el principio de las dos o por el final de las dos. Para ello se cambia el sentido de una de ellas. Desactívelo si el sentido de las líneas es importante, por ejemplo en los cauces.

Al acabar, el panel de resultados indica cuántas líneas se han unido y cuántas quedan. La operación se puede deshacer.
