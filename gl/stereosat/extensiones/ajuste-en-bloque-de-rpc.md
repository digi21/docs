# Axuste en bloque de RPC
<!-- id: stereosat.rpc-bundle-adjustment.adjust -->
<!-- origen: 8f389071d6373a413f22c1ee8298fbd50c1f199a -->

A extensión «Axuste en bloque de RPC» corrixe os coeficientes polinómicos racionais (RPC, o modelo que
relaciona cada píxel cun punto do terreo) das dúas imaxes da parella para que coincidan con puntos
coñecidos. Usa puntos de apoio (de coordenadas coñecidas) e puntos de paso (o mesmo detalle medido nas dúas
imaxes, sen coordenadas coñecidas do terreo). Necesita unha parella de imaxes locais con RPC e unha [licenza](README.md).

![Panel «Axuste en bloque de RPC» cos puntos medidos e a táboa de residuos](../../images/stereosat-ajuste-rpc.png)

## Preparar o ficheiro de puntos

Un punto por liña: nome, X, Y, Z e, se queres, unha descrición. Os campos sepáranse con espazos,
tabuladores, comas, puntos e coma ou o signo igual, e os números usan punto decimal. Os ficheiros poden ser
`.txt`, `.csv` ou `.xyz`, en UTF-8 ou Windows-1252. Non pode haber dous puntos co mesmo nome.

## Axustar

1. Abre unha parella e preme «Axuste en bloque de RPC» na pestana «Axuste», grupo «Orientación». O panel
   ábrese á dereita.
2. Escolle «Sistema de coordenadas do ficheiro»: «Proxectadas (UTM) + altura elipsoidal», «Proxectadas (UTM) +
   altura EGM2008» ou «Xeográficas WGS 84 + altura elipsoidal». UTM é a proxección Universal Transversa de
   Mercator, WGS 84 o sistema xeodésico mundial de 1984 e EGM2008 o xeoide do modelo gravitatorio de 2008,
   que require a [malla](../configuracion/geoide.md).
3. Preme «Abrir ficheiro de puntos…», baixo «Ficheiro de puntos», e selecciona o ficheiro.
4. Activa [«Mover a imaxe co rato»](../pestana-inicio/raton.md) (barra espazadora).
5. Selecciona un punto, preme «Medir», leva a marca sobre o detalle en planta e en altura, e preme o
   botón esquerdo.
6. Repite cos demais puntos. Para un punto de paso, preme «Engadir punto de paso» e mídeo.
7. Revisa os residuos.
8. Preme «Aplicar» e confirma en «Substituír as correccións do RPC».

## Botóns e opcións do panel

| Control | Acción |
|---|---|
| «Medir» | Mide o punto seleccionado |
| «Engadir punto de paso» | Mide un punto de paso novo |
| «Quitar medida» | Borra a medida; un punto de paso elimínase |
| «Saltar» | Selecciona o seguinte punto de apoio sen medir |
| «Maior residuo en imaxe» | Vai ao punto con maior erro en píxeles nunha das imaxes |
| «Maior residuo no terreo» | Vai ao punto de apoio con maior erro en metros |
| «Gardar informe…» | Garda un informe de texto (`informe-ajuste-en-bloque-de-rpc.txt` proposto) |
| «Aplicar» | Escribe as correccións, volve mostrar a parella e remata o comando |
| «Seleccionar automaticamente o seguinte punto de apoio e pedir a súa medida» | Activada de xeito predeterminado |

A táboa mostra o «Nome», o «Tipo» («Apoio» ou «Paso»), se está «Medido», a posición en píxeles en cada
imaxe («Fila E (px)», «Col. E (px)», «Fila D (px)» e «Col. D (px)»; E é a esquerda e D a dereita) e as
coordenadas «L (m)», «N (m)» e «h (m)» (leste, norte e altura elipsoidal). «Residuos» resume a media, o máximo e o RMS (raíz da media dos cadrados).

## Que parámetros se axustan

| Puntos medidos | Axuste |
|---|---|
| Só puntos de paso, menos de 3 | A imaxe esquerda non se axusta; a dereita só se despraza |
| Un punto de apoio e polo menos un punto de paso | Só o desprazamento (A0, B0) de cada imaxe |
| Só puntos de paso, 3 ou máis, ou outros casos | Todos os parámetros |

## Ficheiros que escribe

«Aplicar» escribe `<nombre de la imagen>.digi3d_rpcba` a carón de cada imaxe. StereoSat leo cada vez que
abre a imaxe. Para quitar a corrección, borra os dous ficheiros. A sesión de medidas gárdase e
recupérase ao abrir a mesma parella.

## Mensaxes frecuentes

| Mensaxe | Que facer |
|---|---|
| «O axuste require imaxes locais: unha imaxe da parella é remota.» | Descarga as imaxes e ábreas desde o teu equipo |
| «Non se puido ler o ficheiro de puntos …: …» | Corrixe o ficheiro, por exemplo os nomes repetidos |
| «… liñas do ficheiro de puntos non son puntos de apoio (cada punto necesita nome, X, Y e Z) e ignoráronse.» | Revisa esas liñas |
| «Sen resultado: o cálculo non converxeu.» | Revisa as medidas e o sistema de coordenadas |
| «Non hai un resultado válido que aplicar.» | Mide puntos ata que haxa resultado |
| «… puntos de apoio non se poden converter ao sistema de coordenadas da parella (latitude ou lonxitude fóra de rango, ou sen conversión) e non se usan: …» | Comproba o sistema escollido |
