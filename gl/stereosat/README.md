# StereoSat
<!-- id: stereosat -->
<!-- origen: 4ab35cd6ef81a965011817356cf86e282bf250a7 -->

StereoSat é un visor gratuíto de parellas estereoscópicas de imaxes de satélite para Windows. Unha parella
estereoscópica son dúas imaxes do mesmo terreo tomadas desde posicións distintas. StereoSat le os
coeficientes polinómicos racionais (RPC, o modelo matemático que relaciona cada píxel dunha imaxe cun
punto do terreo) das dúas imaxes, calcula a xeometría da parella e mostra unha imaxe para cada ollo.

![Xanela de StereoSat cunha parella aberta en anáglifo, o panel «Capas» á esquerda e as coordenadas sobre a imaxe](../images/stereosat-ventana.jpg)

## Requisitos

- Windows 10 versión 2004 (compilación 19041) ou posterior, de 64 bits.
- Tarxeta gráfica compatible con Direct3D 11.
- Conexión a Internet para abrir imaxes desde un enderezo web, descargar a malla do xeoide, abrir
  mapas, instalar extensións e activar licenzas.

A interface está en alemán, catalán, español, éuscaro, finés, francés, galego, inglés, italiano, portugués e sueco.
StereoSat usa o idioma de Windows e, se ese idioma non é un dos nove, usa o inglés.

## Partes da xanela

| Parte | Contido | Páxina |
|---|---|---|
| Ribbon (cinta de opcións) | A lapela «Inicio» e as lapelas das extensións instaladas | [Lapela «Inicio»](pestana-inicio/README.md) |
| Barra de título | O botón «Crear un ticket de soporte», o botón «Ver o titorial», cun signo de interrogación, e o botón «Configuración», cunha engrenaxe | [Configuración](configuracion/README.md) |
| Panel «Capas» | As imaxes e os modelos dixitais de superficies cargados | [Panel «Capas»](panel-capas.md) |
| Zona da imaxe, no centro | A imaxe ou a parella, e as coordenadas do cursor | [Primeiros pasos](primeros-pasos.md) |
| Panel «Tarefas en segundo plano» | O progreso das conversións, das descargas e dos cálculos | [Tarefas en segundo plano](tareas-en-segundo-plano.md) |
| Panel «Tenda» | A instalación de extensións | [Tenda](tienda.md) |

StereoSat garda a posición dos paneis ao pechar a xanela e restáuraa ao iniciar.

## Axuda coa tecla F1

A tecla F1 executa o comando `help`, que abre no navegador predeterminado a páxina de axuda do
elemento activo da interface, no idioma da interface. Por exemplo:

- Co panel «Capas» activo, F1 abre a páxina do panel «Capas».
- Coa xanela de configuración activa, F1 abre a páxina da sección seleccionada.
- Cun cadro ou un panel dun comando aberto, F1 abre a páxina dese comando.
- Coa lapela «Inicio» e sen outro elemento activo, F1 abre a páxina da lapela «Inicio».

Se non hai unha páxina de axuda para o elemento activo da interface, F1 abre esta portada. Para usar outra tecla, cambia o atallo
do comando `help` en [Atallos de teclado](configuracion/atajos.md).

## Soporte técnico

Para facer unha consulta a Digi21 ou informar dun problema, preme o botón «Crear un ticket de soporte»
da barra de título, á esquerda do signo de interrogación. Os pasos están en
[Informar dun problema](configuracion/acerca-de.md#informar-dun-problema).

## Índice

- [Primeiros pasos](primeros-pasos.md)
- [Abrir imaxes](abrir-imagenes.md)
- [Panel «Capas»](panel-capas.md)
- [Modelos dixitais de superficies](modelos-digitales-de-superficies.md)
- [Lapela «Inicio»](pestana-inicio/README.md)
- [Cadro de comandos](cuadro-de-comandos.md)
- [Tarefas en segundo plano](tareas-en-segundo-plano.md)
- [Tenda](tienda.md)
- [Configuración](configuracion/README.md)
- [Extensións](extensiones/README.md)

## Ficheiros de StereoSat

| Ficheiro ou cartafol | Contido |
|---|---|
| `%APPDATA%\StereoSat\StereoSat.WinUI.configuracion.json` | As opcións de configuración |
| `%APPDATA%\StereoSat\StereoSat.WinUI.layout.xml` | A posición dos paneis |
| `%LOCALAPPDATA%\StereoSat\` | A malla do xeoide, as extensións instaladas e os seus datos, e a autorización de uso |
| `%TEMP%\StereoSat.WinUI.log` | O rexistro de erros; envíao se informas dun problema |

Na versión instalada desde Microsoft Store, Windows pode redirixir `%APPDATA%` e `%LOCALAPPDATA%` ao
cartafol de datos da aplicación.
