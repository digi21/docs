# Grupo «Visión estereoscópica»
<!-- id: stereosat.group.stereo-viewing -->
<!-- origen: 9f0f746daf1211af3a1984c07d5663a2af75835f -->

O grupo «Visión estereoscópica», á dereita da lapela «Inicio», contén os controis da marca central,
das lentes estereoscópicas e da xanela de realidade virtual. A disposición das imaxes na xanela principal escóllese en
[«Estereoscopía»](../configuracion/estereoscopia.md).

## Índice

«Índice» é a marca situada no centro da vista de cada ollo cando hai unha parella aberta. Sinala a posición do cursor. O
botón abre un panel.

1. Escolle en «Forma»: «Cruz» (por defecto), «Aspa», «Punto pequeno», «Punto mediano» ou «Punto grande»
   (círculos de 3, 5 e 9 píxeles de diámetro).
2. Escolle a cor en «Cor». A cor por defecto é amarela.
3. Preme «Restablecer» para volver á cruz amarela.

StereoSat garda a forma e a cor.

## Estéreo SBS

SBS (side-by-side, lado a lado) é o formato das lentes e dos monitores 3D que reciben as dúas imaxes
unha a carón da outra. Windows debe detectar as lentes como un segundo monitor.

1. Conecta as lentes.
2. Preme «Estéreo SBS». StereoSat abre no monitor das lentes unha xanela a pantalla completa coa
   imaxe esquerda na metade esquerda e a dereita na metade dereita.
3. Preme «Estéreo SBS» de novo para pechar a xanela.

O rato e o teclado actúan sobre a xanela principal. A frecha do botón abre dúas entradas:

| Entrada | Efecto |
|---|---|
| «Full SBS (sen compresión horizontal)» | A imaxe de cada ollo ocupa a metade do ancho da xanela, sen compresión horizontal |
| «Half SBS (escala horizontal do 50 %)» | Cada imaxe comprímese á metade do seu ancho e as lentes estírana |

Escolle a que teñan configurada as lentes. Con Full SBS, o monitor debe medir polo menos o dobre de ancho
que de alto; se non, StereoSat mostra un aviso. O monitor escóllese en
[«Lentes lado a lado»](../configuracion/gafas-lado-a-lado.md).

| Mensaxe | Causa |
|---|---|
| «Windows só detecta un monitor. …» | As lentes non están conectadas como segundo monitor |
| «O monitor das lentes desconectouse …» | Desconectouse o monitor ou a xanela pasou a outro monitor |

## Xanela de RV

Cunhas lentes de realidade virtual (RV) cun contorno de execución de OpenXR (o estándar de Khronos para
realidade virtual), «Xanela de RV» mostra a parella nunha xanela plana fixa na habitación, que se ve en
relevo. Por exemplo, podes usar unhas lentes Meta Quest conectadas ao ordenador con Link.

1. Conecta as lentes de realidade virtual e abre o software do seu fabricante. Cunhas lentes Meta Quest,
   inicia Link nas lentes.
2. Preme «Xanela de RV».
3. Manexa StereoSat co rato e co teclado na xanela principal.
4. Preme «Xanela de RV» de novo para finalizar a sesión de realidade virtual.

A entrada «Recentrar a xanela de RV» da frecha do botón, activada coa sesión en marcha, volve
colocar a xanela diante da túa cabeza. O tamaño, a distancia e a opción de ver a habitación
arredor (passthrough) axústanse en [«Realidade virtual»](../configuracion/realidad-virtual.md). A
xanela de realidade virtual e a das lentes lado a lado non funcionan á vez: abrir unha pecha a outra.

| Mensaxe | Que facer |
|---|---|
| «Non hai ningún runtime de OpenXR dispoñible. …» | Instala o software das lentes e activa o seu contorno de execución de OpenXR |
| «O runtime de OpenXR non atopa ningún visor. …» | Conecta as lentes e comproba que o seu software as detecta |

## Comandos sen botón

Execútalos desde o [cadro de comandos](../cuadro-de-comandos.md) ou cun atallo.

| Comando | Atallo por defecto | Efecto |
|---|---|---|
| «Norte na metade superior» | Ningún | Activa ou desactiva o xiro de 180° (ver [«Estereoscopía»](../configuracion/estereoscopia.md)) |
| «Subir a imaxe dereita» | Maiús + Re Páx | Sobe 1 píxel de pantalla a imaxe do ollo dereito |
| «Baixar a imaxe dereita» | Maiús + Av Páx | Baixa 1 píxel de pantalla a imaxe do ollo dereito |

Os dous últimos corrixen a paralaxe vertical, o desprazamento vertical entre as dúas imaxes que impide
fundilas en relevo. Necesitan unha parella aberta e repítense ao manter premida a tecla. A corrección non
se garda.
