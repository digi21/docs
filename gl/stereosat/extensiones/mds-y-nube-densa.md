# MDS e nube densa
<!-- id: stereosat.dense-matching.compute-dsm -->
<!-- origen: 1663fc90df11224244adbedba096d9b667bb8be7 -->

A extensión «Calcular MDS» calcula as alturas da zona que cobren as dúas imaxes da parella. Busca nas
dúas os mesmos detalles (correlación densa) e garda o resultado como modelo dixital de superficies (MDS,
unha grella coa altura do terreo e do que hai sobre el), como nube de puntos LAS (formato de
intercambio de nubes de puntos) ou os dous. Necesita unha parella con coeficientes polinómicos racionais (RPC) e
unha [licenza](README.md). As alturas son elipsoidais, como as dos RPC.

## Calcular

![Cadro «Calcular MDS» co lado de cela, os ficheiros de saída e a estimación do número de puntos](../../images/stereosat-mds.png)

1. Abre unha parella.
2. Preme «Calcular MDS» na pestana «MDS», grupo «Correlación densa».
3. Axusta as opcións e preme «Calcular».
4. Escolle onde gardar cada ficheiro.
5. Sigue o progreso en [Tarefas en segundo plano](../tareas-en-segundo-plano.md).

| Opción | Efecto | Predeterminado |
|---|---|---|
| «Lado de cela (m)» | O lado de cada cela do MDS. Un lado menor dá máis detalle e tarda máis | O tamaño no terreo dun píxel da imaxe esquerda |
| «Gardar o MDS como GeoTIFF» | Escribe un GeoTIFF (TIFF con xeorreferencia) | Activada |
| «Cargar o MDS ao rematar o cálculo» | Engade o MDS ao panel «Capas» | Activada; só co GeoTIFF |
| «Gardar unha nube de puntos LAS coa cor da imaxe esquerda» | Escribe a nube de puntos | Desactivada |

Se activas a saída de nube de puntos LAS, o cadro indica o número máximo de puntos e o tamaño estimado
do ficheiro LAS.

## Ficheiros que escribe

| Ficheiro | Nome proposto | Contido |
|---|---|---|
| GeoTIFF | `<imagen izquierda>_mds.tif` | Alturas en metros almacenadas en coma flotante de 32 bits, no sistema de coordenadas da parella; -32767 indica unha cela sen altura |
| LAS 1.2 | O nome do GeoTIFF con `.las`, ou `<imagen izquierda>_nube.las` | Un punto no centro de cada cela con altura, coa cor da imaxe esquerda |

A cancelación borra os ficheiros temporais e conserva os ficheiros de destino que xa existisen.

## Zonas sen altura

Unha cela queda sen altura se as dúas imaxes non permiten atopar o mesmo detalle: superficies uniformes,
auga, sombras ou zonas ocultas. Os píxeles con todas as bandas no valor máximo, como o bordo branco dunha
imaxe, considéranse sen dato.

## Mensaxes frecuentes

| Mensaxe | Que facer |
|---|---|
| «O lado de cela debe ser un número maior que 0 m.» | Escribe un número |
| «Escolle polo menos unha saída: o GeoTIFF ou a nube de puntos LAS.» | Activa unha caixa de gardado |
| «O GeoTIFF e o ficheiro LAS non poden ser o mesmo ficheiro. Escolle unha ruta distinta para cada ficheiro.» | Escolle dúas rutas |
| «Cun lado de cela de … m, o MDS tería máis de … celas por lado. Escolle un lado de cela maior.» | Aumenta o lado de cela |
| «Con este lado de cela, a grella ten … celas, máis dos … puntos que admite un ficheiro LAS 1.2. Escolle un lado de cela maior.» | Aumenta «Lado de cela (m)» ou desmarca «Gardar unha nube de puntos LAS coa cor da imaxe esquerda» |
| «Non se pode abrir o GeoTIFF para escritura en exclusiva. Se o MDS está cargado no panel Capas, quítao do panel e volve calculalo. Detalle: …» | Quita o MDS do panel |
| «Non se puido ler a imaxe …: …» | Comproba que a imaxe segue accesible |
| «Os intervalos de alturas dos RPC das dúas imaxes (HEIGHT_OFF ± HEIGHT_SCALE) non se solapan ou non son válidos.» | Comproba que cada RPC é o da súa imaxe |
