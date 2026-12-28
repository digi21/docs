# Ortofoto
<!-- id: stereosat.orthophoto.compute-orthophoto -->
<!-- origen: 522d22ed0b56b38ea146678069b768273a4195c6 -->

A extensión «Calcular ortofoto» xera unha ortofoto: unha imaxe sen os desprazamentos da perspectiva e
do relevo, que se pode superpoñer a un mapa. Usa unha das dúas imaxes da parella e as alturas dun
modelo dixital de superficies (MDS) ou unha altura constante. Necesita unha parella con coeficientes polinómicos
racionais (RPC) e unha [licenza](README.md).

## Calcular

![Parte superior do cadro «Calcular ortofoto», coa imaxe de orixe e o tamaño do píxel](../../images/stereosat-ortofoto.png)

![Parte inferior do cadro «Calcular ortofoto», coa zona, a interpolación e as opcións de saída](../../images/stereosat-ortofoto-opciones.png)

1. Abre unha parella e, se queres usar un MDS, cárgao no [panel «Capas»](../panel-capas.md).
2. Preme «Calcular ortofoto» na pestana «Ortofoto», grupo «Ortorrectificación».
3. Axusta as opcións e preme «Calcular».
4. Escolle o nome do GeoTIFF. Proponse `<imagen>_orto.tif`.
5. Sigue o progreso en [Tarefas en segundo plano](../tareas-en-segundo-plano.md).

| Opción | Valores | Predeterminado |
|---|---|---|
| «Imaxe de orixe» | «Imaxe esquerda» ou «Imaxe dereita» | Esquerda |
| «Tamaño do píxel (m)» | Maior que 0 | O tamaño dun píxel da imaxe no terreo |
| «Alturas» | «MDS do panel Capas» ou «Altura constante» | «MDS do panel Capas» |
| «Altura elipsoidal constante (m)» | Só con «Altura constante» | A altura do cursor ou, se non a ten, a de referencia do RPC |
| «Distancia máxima de busca para rechear ocos do MDS (m)» | De 0 a 100, ambos incluídos; 0 desactiva o recheo de ocos do MDS | 10 |
| «Zona» | «Pegada da imaxe» (a zona que cobre) ou «Rectángulo» | Pegada |
| «Leste mínimo (m)», «Norte mínimo (m)», «Leste máximo (m)», «Norte máximo (m)» | Só con «Rectángulo» | O rectángulo que contén a pegada |
| «Interpolación» | «Veciño máis próximo», «Bilineal» ou «Bicúbica» | «Bilineal» |
| «Gardar un canal alfa (de transparencia)» | Si ou non | Si |
| «Gardar tamén un ficheiro TIFF World File (.tfw)» | Si ou non | Non |
| «Engadir a ortofoto ao panel Capas» | Si ou non | Si |

Se hai varios MDS, StereoSat usa, para cada punto de saída, o primeiro da lista que proporciona altura
nese punto. O recheo de ocos estima a
altura das zonas pequenas sen dato, como as que quedan a carón das árbores.

O cadro mostra o tamaño máximo estimado sen comprimir. O disco necesita ter libre catro veces ese tamaño
durante o cálculo.

## Ficheiros que escribe

- Un GeoTIFF optimizado para a nube (COG, con teselas e niveis reducidos) con todas as bandas da imaxe
  e, se o escolles, un canal alfa. Co canal alfa, os píxeles sen altura ou sen imaxe quedan transparentes.
- Se o escolles, un ficheiro `.tfw`, un texto de 6 liñas coa posición e o tamaño do píxel.

## Limitacións

StereoSat non detecta oclusións: cun MDS, a ortofoto pode repetir fachadas sobre zonas do terreo que
non aparecen na imaxe de orixe. Tampouco une as dúas imaxes nun mosaico.

## Mensaxes frecuentes

| Mensaxe | Que facer |
|---|---|
| «Ningún MDS do panel Capas dá alturas. Carga un MDS ou escolle unha altura constante.» | Carga un MDS que cubra a zona |
| «O rectángulo que contén os MDS do panel Capas que dan alturas non se solapa coa pegada da imaxe ….» | Carga un MDS da zona |
| «O tamaño do píxel debe ser un número maior que 0 m.» | Escribe un número |
| «Cun tamaño de píxel de … m, a ortofoto tería máis de … píxeles por lado. Escolle un tamaño de píxel maior ou unha zona menor.» | Aumenta o valor de «Tamaño do píxel (m)» |
| «O disco de … ten … GB libres, e o cálculo necesita … GB (catro veces o tamaño sen comprimir da ortofoto).» | Libera espazo ou escolle outro disco |
| «A ortofoto non pode substituír a …. Se a imaxe de destino está cargada no panel Capas, quítaa e volve tentalo.» | Quítaa do panel ou usa outro nome |
