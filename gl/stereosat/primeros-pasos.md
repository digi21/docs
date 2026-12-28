# Primeiros pasos
<!-- id: stereosat.getting-started -->
<!-- origen: db3826447bd880e3247c2f125203eb395f09aa57 -->

Esta páxina explica o percorrido básico: abrir un modelo de exemplo, velo en estéreo, moverte por el e
ler a altura do terreo. Unha parella estereoscópica, tamén chamada modelo, son dúas imaxes do mesmo
terreo tomadas desde posicións distintas.

## Abrir o modelo de exemplo

O modelo de exemplo está en Internet, así que necesitas conexión.

1. Inicia StereoSat.
2. Preme o botón «Engadir desde un URL…», cunha icona de nube, do panel «Capas». Se o panel está
   oculto no bordo esquerdo, preme antes a súa pestana «Capas».
3. Comproba que o cadro «Abrir desde un URL» ten escrita a ligazón do exemplo e que as listas
   «Imaxe esquerda» e «Imaxe dereita» mostran as imaxes. Se aínda non se ve ningunha imaxe, StereoSat selecciona
   `WV3_2015-12-18_A.tif` á esquerda e `WV3_2015-12-18_B.tif` á dereita.
4. Preme «Abrir».

O modelo mostra San Fernando (Argentina) con imaxes WorldView-3, por cortesía de DigitalGlobe, do
conxunto de datos IARPA MVS3DM. Cada imaxe ten 8 bandas, entre elas dúas de infravermello próximo. StereoSat
descarga só as partes das imaxes que mostra.

![Cadro «Abrir desde un URL» coa ligazón do modelo de exemplo e as dúas imaxes escollidas](../images/stereosat-primeros-pasos-url.png)

Para abrir imaxes propias, consulta [Abrir imaxes](abrir-imagenes.md).

## Escoller a disposición estereoscópica

Ao instalar StereoSat, a disposición é «Monoscópica», que mostra unha soa imaxe.

1. Preme o botón «Configuración» (a engrenaxe da barra de título).
2. Selecciona a sección [«Estereoscopía»](configuracion/estereoscopia.md).
3. Escolle en «Disposición» a opción que corresponde ao teu equipo. Cuns lentes anaglifo vermello e cian,
   escolle «Anaglifo». Cun monitor 3D compatible co modo de pantalla 3D de Windows, escolle
   [«Quad-buffer»](configuracion/estereoscopia.md#quad-buffer).

StereoSat aplica o cambio no momento. O anaglifo é unha imaxe que contén as dúas vistas en cores
distintas, e os lentes fan que cada ollo vexa a súa.

## Mover a imaxe co rato

1. Preme a barra espazadora ou o botón «Mover a imaxe co rato» do grupo «Rato».
2. Move o rato. A marca do centro avanza sobre a imaxe no sentido do rato.
3. Xira a roda para cambiar o zoom. Cunha parella, mantén premida Maiús e xira a roda para subir ou baixar
   a altura do cursor. Se prefires que a roda soa cambie a altura, escolle «Rato XYZ» na sección
   [«Ratos»](configuracion/ratones.md) da configuración.
4. Preme a barra espazadora ou Esc para desactivar a captura do rato.

Mentres mantés premida Ctrl, o rato queda libre temporalmente.

Sen activar ese modo, tamén podes arrastrar a imaxe co botón esquerdo ou central, xirar a roda
para cambiar o zoom e facer dobre clic para axustar a imaxe á xanela.

## Proxectar Z

Cunha parella, o cursor é un punto do terreo: ten unha posición horizontal e unha altura. A altura é
correcta cando a marca se ve apoiada sobre o terreo en relevo.

1. Preme o botón «Proxectar Z» do grupo «Rato».
2. Move a imaxe. StereoSat coloca o cursor automaticamente sobre o terreo coa altura dun modelo
   dixital de superficies (MDS, unha grella de alturas) ou, se ningún MDS cargado dá altura nese punto, coa
   altura que calcula por correlación das dúas imaxes, é dicir, buscando en ambas os mesmos detalles.
3. Le a altura no texto da esquina inferior esquerda da imaxe.

## Cambiar o zoom

Usa os botóns «Ampliar», «Reducir», «Zoom extensión» e «Zoom 1x1» do grupo «Zoom», descritos en
[Zoom](pestana-inicio/zoom.md).

## Volver ver o titorial

StereoSat mostra un titorial no primeiro inicio. Cada paso pídeche unha acción, por exemplo premer un botón,
e avanza cando a fas. «Omitir este paso» pasa ao seguinte e «Saír do titorial» péchao. Se o rematas
ou saes del, StereoSat non o volve mostrar automaticamente. Para velo outra vez, preme o botón co signo de interrogación, «Ver o
titorial», da barra de título. Tamén podes executar o comando «Ver o titorial» desde o [cadro de comandos](cuadro-de-comandos.md).
