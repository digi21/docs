# Abrir imaxes
<!-- id: stereosat.open-images -->
<!-- origen: 588834dd841266fad0d1f1a67d3e2bb53241b9a6 -->

StereoSat abre imaxes do teu equipo e dun contedor de Azure Blob Storage (un almacén de ficheiros na
nube de Microsoft). Cada imaxe aberta aparece no [panel «Capas»](panel-capas.md).

## Formatos

| Formato | Desde o teu equipo | Desde un enderezo web (URL) |
|---|---|---|
| TIFF teselado (dividido en bloques cadrados) | Si | Si |
| COG (Cloud Optimized GeoTIFF, un TIFF teselado con niveis reducidos) | Si | Si |
| TIFF en tiras (dividido en filas) | Si, despois de convertelo en COG | Non |
| JPEG 2000 (`.jp2`, `.j2k`) | Si, despois de convertelo en COG | Non |
| Produto DIMAP (formato de entrega de imaxes como as Pléiades; ábrese o seu ficheiro `DIM_*.XML`) con imaxes JPEG 2000 | Si, despois de convertelo en COG | Non |

As mostras deben ser enteiros sen signo de 8 ou 16 bits (12 bits con compresión JPEG).

## Coeficientes RPC

Para formar unha parella, as dúas imaxes necesitan os seus coeficientes polinómicos racionais (RPC), o modelo
que relaciona cada píxel cun punto do terreo. StereoSat búscaos en:

- a propia imaxe (etiqueta TIFF 50844);
- os ficheiros do mesmo cartafol `<nombre de la imagen>.rpb`, `<nombre de la imagen>_rpc.txt`,
  `<nombre de la imagen>.json` e `DIM_*.xml`.

Se StereoSat non atopa os RPC dunha imaxe dunha parella, pídeche que escollas o ficheiro. Se hai un
ficheiro `<nombre de la imagen>.digi3d_rpcba` xunto á imaxe, StereoSat aplica esa corrección aos RPC.
Ese ficheiro escríbeo o [axuste en bloque de RPC](extensiones/ajuste-en-bloque-de-rpc.md).

## Abrir ficheiros do teu equipo

1. Preme «Engadir imaxes…» no panel «Capas».
2. Selecciona un ou varios ficheiros.
3. Preme «Abrir» no selector de ficheiros.

Se aínda non se ve ningunha imaxe no centro da xanela:

- Cun ficheiro, StereoSat mostra esa imaxe.
- Con dous ficheiros, StereoSat móstraos como unha parella estereoscópica: o primeiro é a imaxe do ollo
  esquerdo e o segundo, a do ollo dereito.
- Con tres ou máis, StereoSat mostra a primeira imaxe e engade as demais á lista do panel «Capas».

Se xa se ve unha imaxe ou unha parella, StereoSat non cambia o que estás vendo: engade as imaxes novas á
lista do panel «Capas». Para velas, usa os botóns da súa fila (ver [Panel «Capas»](panel-capas.md)).

O comando «Abrir imaxe…» do [cadro de comandos](cuadro-de-comandos.md) abre o mesmo selector de ficheiros
ca «Engadir imaxes…».
O comando «Abrir parella estereoscópica…» pide dous ficheiros, un detrás doutro: primeiro a imaxe esquerda e
despois a dereita.

Un ficheiro TIFF local cunha soa banda de coma flotante de 32 bits cárgase como
[modelo dixital de superficies](modelos-digitales-de-superficies.md), non como imaxe.

## Converter un TIFF en tiras

StereoSat mostra o cadro «Converter o TIFF nun COG?». O ficheiro orixinal non se modifica.

1. Preme «Converter» para crear `<nombre>_cog.tif` no cartafol da imaxe, ou «Escoller localización…» para
   gardalo noutro cartafol.
2. Agarda a que remate a conversión. StereoSat carga a copia.

## Converter un JPEG 2000 ou un produto DIMAP

Cando volves abrir unha imaxe JPEG 2000 ou un produto DIMAP, StereoSat reutiliza o COG existente,
salvo que os ficheiros orixinais cambiasen.

1. Le no cadro «Converter a imaxe JPEG 2000 nun COG?» a ruta do COG, o seu tamaño estimado e o
   espazo libre necesario.
2. Preme «Converter» ou «Escoller localización…».
3. Segue o progreso en [Tarefas en segundo plano](tareas-en-segundo-plano.md).

As conversións execútanse dunha en unha. As partes dun produto DIMAP forman unha soa imaxe. Nunha
parella, StereoSat carga as dúas imaxes cando rematan as dúas conversións. «Converter» está desactivado
se o destino non é válido, e o cadro indica o motivo (por exemplo, o disco non ten espazo).

## Abrir desde un enderezo web

A ligazón debe ser a dun contedor público ou levar unha sinatura de acceso compartido (SAS, un permiso
temporal incluído na ligazón) que permita ler e listar. A ligazón pode rematar nun cartafol do
contedor.

1. Preme «Engadir desde un URL…» no panel «Capas».
2. Pega a ligazón en «Ligazón do contedor».
3. Preme «Mostrar imaxes». As listas mostran os ficheiros `.tif` e `.tiff`.
4. Selecciona a imaxe esquerda e a dereita. Para cargar unha soa imaxe, escolle «(ningunha)» en
   «Imaxe dereita».
5. Preme «Abrir».

O comando «Abrir imaxe desde un URL…» mostra o cadro cunha lista de imaxes.
O comando «Abrir parella desde un URL…» mostra o cadro con listas separadas para as imaxes esquerda
e dereita. StereoSat non garda a sinatura SAS no rexistro nin na configuración.

## Mensaxes de erro

| Mensaxe | Que facer |
|---|---|
| «A sinatura de acceso da ligazón caducou o … Pide unha ligazón nova.» | Pide unha ligazón nova ao propietario do contedor |
| «A sinatura de acceso debe permitir ler e listar (sp=rl).» | Pide unha ligazón con permisos de lectura e listado |
| «O contedor non ten imaxes .tif nin .tiff.» | Comproba o cartafol da ligazón |
| «A imaxe non está teselada» | Cunha imaxe remota, convértea en COG e súbea ao contedor |
| «Non se atoparon os coeficientes RPC» | Copia o ficheiro RPC xunto á imaxe ou escólleo cando StereoSat o pida |
| «As imaxes non se solapan» | Escolle dúas imaxes que cubran o mesmo terreo |
| «As dúas imaxes son o mesmo ficheiro» | Escolle dúas imaxes distintas |
| «Compresión non admitida», «Modelo de cor non admitido» ou «Formato de mostra non admitido» | Converte a imaxe a un formato admitido |

Se a sinatura SAS caduca coa imaxe aberta, StereoSat pide unha ligazón nova do mesmo contedor.
