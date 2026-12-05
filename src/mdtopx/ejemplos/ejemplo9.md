# Ejemplo 9: MDTopX desde la línea de órdenes
<!-- id: ejemplo9 -->

[Ejemplos](/mdtopx/ejemplos/)

Este ejemplo se abre desde el botón **?**, opción **Ejemplos**. En el cuadro de los ejemplos, el botón **Abrir datos iniciales** abre los ficheros de la carpeta *datos* y **Abrir resultados esperados**, los de la carpeta *resultados*.

* Categoría: Automatización.
* Nivel: Intermedio.
* Duración: 5 minutos.

## Objetivo

Calcular sin abrir la interfaz el curvado de un taquimétrico, con una sola orden: MDTopX triangula los puntos, curva el modelo dentro de un límite, guarda el curvado y termina. Así se automatizan cálculos repetitivos, por ejemplo desde un fichero *.bat* o desde un programa que procese muchos ficheros.

## Ficheros iniciales

En la carpeta *datos*:

* *Radia.pts*: los puntos del taquimétrico en formato TopCal (los mismos del [ejemplo 1](ejemplo1.md)).
* *limite.DXF*: el límite de la zona que se quiere curvar.
* *MDTopX.ini*: la configuración de la triangulación y del curvado.
* *Curvar.bat*: la orden que lanza el cálculo.

## Proceso

1. Abra la carpeta del ejemplo con el botón **Abrir carpeta** y entre en la carpeta *datos*.
2. Abra *MDTopX.ini* con el Bloc de notas. La sección `[Triangulacion]` configura la triangulación (sin `Codigo1`, usa todos los códigos) y la sección `[Curvado]`, el curvado: curvas finas cada metro y maestras cada 5 metros, rotuladas y recortadas por *limite.DXF*. Una clave que no aparece toma el valor que se usó por última vez en el cuadro de la herramienta. Vea [Triangulación y curvado](../desde-linea-de-comando/linea-de-comando-triangulacion-y-curvado.md).
3. Abra *Curvar.bat* con el Bloc de notas para ver la orden:

   ```bash
   MDTopX.exe Radia.pts /TRICUR "Curvado de Radia.dxf"
   ```

   El fichero de entrada va primero; `/TRICUR` es triangular y curvar, y lo que le sigue es el fichero de salida. La extensión elige el formato: DXF, DGN o BIN.
4. Haga doble clic en *Curvar.bat*. MDTopX se ejecuta con la ventana minimizada, muestra el progreso, guarda el curvado en la carpeta *datos* y termina. Si MDTopX no está instalado en la carpeta habitual, ejecute desde una ventana de órdenes `Curvar.bat "C:\ruta\de\MDTopX.exe"`.
5. Abra *Curvado de Radia.dxf* en MDTopX con el botón **Abrir** y compárelo con el resultado esperado. Mire también *MDTopX.LOG*: registra cada paso del cálculo y los errores, si los hay.
6. Pruebe a cambiar `Finas = 0.5` en *MDTopX.ini* y a ejecutar de nuevo *Curvar.bat*: el curvado sale más denso.

Vea [Desde línea de comando](../desde-linea-de-comando/README.md) para el resto de las órdenes y los códigos de salida del proceso.

## Resultados esperados

En la carpeta *resultados*:

* *Curvado de Radia.dxf*: las curvas de nivel finas y maestras, rotuladas, dentro del límite.

Además, en la carpeta *datos* queda *MDTopX.LOG*, con el registro del cálculo (lectura de los puntos, triangulación, curvado y escritura del DXF).
