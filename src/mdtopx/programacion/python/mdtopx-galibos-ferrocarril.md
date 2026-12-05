# Gálibos de ferrocarril
<!-- id: mdtopx-galibos-ferrocarril -->

Funciones del paquete [`mdtopx`](mdtopx.md) para medir los gálibos de las vías en una nube ya clasificada, que es lo que hace la herramienta [Gálibos FFCC](../../modulo-mms/ffcc/galibos-ffcc.md) de MDTopX, y para calcular por fórmulas el gálibo límite de obstáculos y el gálibo del pantógrafo de la Instrucción Ferroviaria de Gálibos (Orden FOM/1630/2015) en ancho ibérico.

Las distancias van en metros, los ángulos en radianes y las velocidades en km/h.

## Contornos de gálibo

### `ClearanceProfile`

Un contorno cerrado en **coordenadas de vía**, como los .THP de TuView: `x` hacia la derecha, `y` hacia arriba, y el origen en el eje de la vía a la cota de los carriles. El último vértice se une con el primero.

| Miembro | Contenido |
| --- | --- |
| `name` | Nombre del contorno. |
| `vertices` | Lista de `(x, y, measures)`. `measures` es `True` en los vértices desde los que se acota (los `m` de un .THP). Para cambiarla, asigne la lista entera. |
| `mirror()` | El contorno reflejado (x por −x), como el «Mirror THP» de TuView. |

### `read_clearance_profile`, `clearance_profile` y `clearance_distance`

```python
read_clearance_profile(path)
clearance_profile(vertices, name="")
clearance_distance(profile, x, y)
```

* `read_clearance_profile` lee un .THP de TuView: unas líneas de cabecera y una línea por vértice con `p` o `m`, `x` e `y`. El nombre del contorno es el del archivo, sin carpeta ni extensión.
* `clearance_profile` construye el contorno a partir de los vértices de una polilínea cerrada `[(x, y), ...]`. Se acota desde todos ellos. Si el último repite el primero, se quita.
* `clearance_distance` devuelve `(normal, inside, horizontal, vertical)`: la distancia del punto `(x, y)` al contorno, negativa si está dentro; `inside`, si está dentro; y las distancias a lo largo de la horizontal y la vertical del punto (`NaN` si no cortan el contorno).

## Gálibos de la Instrucción Ferroviaria de Gálibos

### `iberian_clearance_limit`

```python
iberian_clearance_limit(profile="GHE16", radius=0, cant=0, cant_deficiency=0, vertical_radius=0,
                        speed=200, slab_track=False, poor_condition=False, wheelset_width=1.698,
                        inner_side="left", straight_as_curve=False, name="")
```

El gálibo límite de implantación de obstáculos de las partes altas (h ≥ 0,4 m) del perfil ibérico `"GHE16"`, `"GEA16"`, `"GEB16"` o `"GEC16"` (apartados 3.3 y 3.10 de la Instrucción). Es la envolvente de sus cuatro contornos: circulando a la velocidad máxima con la insuficiencia de peralte, y parado con el peralte, a cada lado. En GEA16 y GEB16, `s0`, `k` y las oscilaciones cambian con la altura por encima de 3,32 m (cuadro 2.9).

| Argumento | Contenido |
| --- | --- |
| `radius` | Radio de la curva (m); 0 o infinito: recta. La Instrucción no da gálibo para radios de menos de 150 m. |
| `cant`, `cant_deficiency` | Peralte e insuficiencia de peralte (m). |
| `vertical_radius` | Radio del acuerdo vertical (m); 0: sin acuerdo. Si lo hay, de 500 m o más (apartado 3.10.1.5). |
| `speed` | Velocidad máxima: da la tolerancia del peralte (0,020 m hasta 80 km/h y 0,015 m por encima; 0,005 m en vía en placa). |
| `slab_track`, `poor_condition` | Vía en placa y vía en mal estado: dan las oscilaciones del cuadro 3.8. En placa no se aplica el mal estado. |
| `wheelset_width` | Ancho entre caras activas (m) para los salientes. |
| `inner_side` | Dónde queda el interior de la curva: `"left"`, `"right"` o `"both"` (simétrico, como los contornos LIM de TuView). |
| `straight_as_curve` | En recta, las fórmulas de la curva a cada lado, como hace TuView. La Instrucción usa en recta la oscilación del exterior a los dos lados. |

Devuelve un `ClearanceProfile`. Lanza `ValueError` si no hay gálibo (radio de menos de 150 m o acuerdo de menos de 500 m) o si un dato no es finito.

> Entre 3,32 m y 3,70 m (GEA16) o 4,11 m (GEB16), `s0` vale entre 0,4 y 0,3. El cuadro 3.8 solo da las oscilaciones para esos dos valores; en medio se interpolan.

### `iberian_pantograph_gauge`

```python
iberian_pantograph_gauge(contact_wire_height, radius=0, cant=0, cant_deficiency=0, speed=200,
                         slab_track=False, poor_condition=False, wheelset_width=1.698,
                         head_half_width=0.975, insulated_horn=0.2, static_insulation=0.150,
                         dynamic_insulation=0.050, uplift_max_speed=0.015, uplift_stopped=0.015,
                         head_rise=0.070, electrical=False, inner_side="left", name="")
```

El gálibo mecánico del pantógrafo en ancho ibérico (apartados 3.5 y 3.10.4), o el eléctrico con `electrical=True`, como un contorno:

* Va desde la altura de verificación más baja (5 m) hasta `h_eff` = `contact_wire_height` + elevación + `head_rise`. Se toma la mayor de las dos situaciones: circulando a la velocidad máxima (`uplift_max_speed`) y parado (`uplift_stopped`).
* En el eléctrico se suma el aislamiento: `dynamic_insulation` circulando y `static_insulation` parado.
* El techo es plano (sin chaflán).
* Las anchuras a 5 m y a 6,5 m son `head_half_width`, más el balanceo del pantógrafo, el sobreancho y los desplazamientos cuasiestáticos y aleatorios. En el eléctrico se suma el aislamiento (el estático en el interior de la curva y el dinámico en el exterior) y se resta `insulated_horn`.

De la vía usa `radius`, `cant`, `cant_deficiency`, `speed`, `slab_track`, `poor_condition` y `wheelset_width`, como `iberian_clearance_limit`.

Los valores por omisión son los de un arco de 1950 mm, el aislamiento de 3 kV en continua, las trompas aislantes de 0,2 m de las líneas existentes y una catenaria rígida (15 mm de elevación y 70 mm de subida del arco).

Lanza `ValueError` si el techo no queda por encima de 5 m, si el radio es de menos de 150 m o si un dato no es finito.

```python
import mdtopx

limite = mdtopx.iberian_clearance_limit("GHE16", radius=600, cant=0.1, cant_deficiency=0.08, speed=160)
pantografo = mdtopx.iberian_pantograph_gauge(5.3, radius=600, cant=0.1, cant_deficiency=0.08, speed=160)
print(limite, len(limite.vertices))
print(mdtopx.clearance_distance(limite, 1.9, 3.0))   # (normal, inside, horizontal, vertical)
```

## Medir los gálibos de una nube

### `railway_clearance`

```python
railway_clearance(x, y, z, classification, profiles, output_dir, intensity=None, name="clearance",
                  network="none", speed=0, construction=False, reach=1.0, row_step=0.25, near=0.10,
                  platform_precision=0.005, chainage_start=0, table_step=5.0, series=None,
                  critical_sections=10, dimension_profile=-1, company="", object="", date="",
                  map=True, map_center_height=2.0, progress=None)
```

Mide los gálibos de una nube clasificada con las clases del catálogo, como la deja [Clasificación FFCC](../../modulo-mms/ffcc/clasificacion-ffcc.md):

1. Saca las vías de los carriles clasificados, como Vectorial FFCC.
2. Coloca en cada vía los contornos de `profiles` con el peralte medido. El primero es el más estricto: si algo lo invade, hay invasión; si algo invade otro contorno, hay que revisarlo.

`x`, `y`, `z` (`float64`), `classification` (`uint8`) e `intensity` (`uint16`, opcional) son arrays de numpy de la misma longitud.

En `output_dir` deja:

* La tabla por PK: `<name>_tabla.txt`, `.csv` y `.html`, una fila cada `table_step` m de PK, con s = 0 en `chainage_start`.
* La serie de secciones en DXF, en `Vía n/Secciones`, con `series = (inicio, fin, paso)` en PK.
* Las `critical_sections` secciones críticas de cada vía, en `Vía n/Sección Crítica`.
* El mapa longitudinal, si `map` es `True`: hojas A3 a 1:200 alrededor de un centro a `map_center_height` m sobre los carriles.
* El informe `<name>_informe.html`.

Otros argumentos:

* `network`: `"none"`, `"iberian"` (1668 mm) o `"standard"` (1435 mm). Es la red para los andenes: sus cotas bq y hq se comparan con las de la Instrucción.
* `dimension_profile`: el contorno de las cotas de los DXF y de los colores del mapa (−1: el último).
* `progress(fracción)`: tiene que devolver `True` para seguir; con `False` o `None` se cancela.
* `classification`: si no es `uint8`, se convierte como lo hace numpy (263 pasa a ser 7).
* El resto de los argumentos son los del cuadro de la herramienta.

Devuelve un `RailwayClearance`, o `None` si se cancela desde `progress`.

| `RailwayClearance` | Contenido |
| --- | --- |
| `tracks` | Vías medidas (con sus dos carriles). |
| `rows` | Las filas medidas, como un diccionario de arrays de numpy (ver debajo). |
| `stretches` | Lista de `ClearanceStretch`. |
| `stretch_points` | Por tramo, los puntos que lo invaden. Cada punto cuenta solo en un tramo: el del contorno más estricto que lo tiene dentro. |
| `report`, `maps` | Ruta del informe y, por vía, la de la página de su mapa (`None` si no se escribió). |
| `map_sheets`, `series_dxf`, `critical_dxf`, `not_written` | Hojas del mapa, DXF escritos y archivos que no se pudieron escribir. |

Las claves de `rows`:

* `track` y `s`.
* `x`, `y`, `z`: el eje en coordenadas terreno, a la cota de los carriles.
* `separation`: la distancia entre los centros de las cabezas de los carriles.
* `cant`: la cota del carril izquierdo menos la del derecho.
* `inclination`: positiva si el carril derecho está más alto.
* `radius`: con signo, positivo girando a la izquierda; infinito en recta y `NaN` donde no se mide.
* `gauge`.
* Por cada contorno k y cada lado (`left` o `right`): `pk_side` (la menor distancia con signo, negativa dentro), `pk_side_h` y `pk_side_v` (en horizontal y en vertical) y `pk_side_inside` (los puntos dentro).

| `ClearanceStretch` | Contenido |
| --- | --- |
| `track`, `side` | Vía y lado (`"left"` o `"right"`). |
| `profile`, `near` | Índice del contorno que se invade (o del último, si solo está cerca) y si está cerca en vez de invadirlo. |
| `s_start`, `s_end`, `rows` | Dónde empieza y acaba el tramo, y sus filas. |
| `s_worst`, `worst`, `worst_x`, `worst_y`, `worst_class`, `zone` | El peor punto: dónde, a qué distancia con signo, en qué posición de la sección, de qué clase y en qué zona del contorno. |
