# StereoSat
<!-- id: stereosat -->
<!-- origen: 4ab35cd6ef81a965011817356cf86e282bf250a7 -->

StereoSat és un visor gratuït de parells estereoscòpics d'imatges de satèl·lit per a Windows. Un parell
estereoscòpic són dues imatges del mateix terreny preses des de posicions diferents. StereoSat llegeix els
coeficients polinòmics racionals (RPC, el model matemàtic que relaciona cada píxel d'una imatge amb
un punt del terreny) de les dues imatges, calcula la geometria del parell i mostra una imatge per a cada ull.

![Finestra de StereoSat amb un parell obert en anàglif, el tauler «Capes» a l'esquerra i les coordenades sobre la imatge](../images/stereosat-ventana.jpg)

## Requisits

- Windows 10 versió 2004 (compilació 19041) o posterior, de 64 bits.
- Targeta gràfica compatible amb Direct3D 11.
- Connexió a Internet per obrir imatges des d'una adreça web, baixar la reixa del geoide, obrir
  mapes, instal·lar extensions i activar llicències.

La interfície està en alemany, català, espanyol, basc, finès, francès, gallec, anglès, italià, portuguès i suec.
StereoSat fa servir l'idioma de Windows i, si aquest idioma no és un dels nou, fa servir l'anglès.

## Parts de la finestra

| Part | Contingut | Pàgina |
|---|---|---|
| Ribbon (cinta d'opcions) | La pestanya «Inici» i les pestanyes de les extensions instal·lades | [Pestanya «Inici»](pestana-inicio/README.md) |
| Barra de títol | El botó «Crea un ticket de suport», el botó «Mostra el tutorial», amb un signe d'interrogació, i el botó «Configuració», amb un engranatge | [Configuració](configuracion/README.md) |
| Tauler «Capes» | Les imatges i els models digitals de superfícies carregats | [Tauler «Capes»](panel-capas.md) |
| Zona de la imatge, al centre | La imatge o el parell, i les coordenades del cursor | [Primers passos](primeros-pasos.md) |
| Tauler «Tasques en segon pla» | El progrés de les conversions, les baixades i els càlculs | [Tasques en segon pla](tareas-en-segundo-plano.md) |
| Tauler «Botiga» | La instal·lació d'extensions | [Botiga](tienda.md) |

StereoSat desa la posició dels taulers en tancar la finestra i la restaura en iniciar-se.

## Ajuda amb la tecla F1

La tecla F1 executa l'ordre `help`, que obre al navegador predeterminat la pàgina d'ajuda de
l'element actiu de la interfície, en l'idioma de la interfície. Per exemple:

- Amb el tauler «Capes» actiu, F1 obre la pàgina del tauler «Capes».
- Amb la finestra de configuració activa, F1 obre la pàgina de la secció seleccionada.
- Amb un quadre o un tauler d'una ordre obert, F1 obre la pàgina d'aquesta ordre.
- Amb la pestanya «Inici» i sense cap altre element actiu, F1 obre la pàgina de la pestanya «Inici».

Si no hi ha cap pàgina d'ajuda per a l'element actiu de la interfície, F1 obre aquesta portada. Per fer servir una altra tecla, canvia la drecera
de l'ordre `help` a [Dreceres de teclat](configuracion/atajos.md).

## Suport tècnic

Per fer una consulta a Digi21 o informar d'un problema, prem el botó «Crea un ticket de suport»
de la barra de títol, a l'esquerra del signe d'interrogació. Els passos són a
[Informa d'un problema](configuracion/acerca-de.md#informar-dun-problema).

## Índex

- [Primers passos](primeros-pasos.md)
- [Obre imatges](abrir-imagenes.md)
- [Tauler «Capes»](panel-capas.md)
- [Models digitals de superfícies](modelos-digitales-de-superficies.md)
- [Pestanya «Inici»](pestana-inicio/README.md)
- [Quadre d'ordres](cuadro-de-comandos.md)
- [Tasques en segon pla](tareas-en-segundo-plano.md)
- [Botiga](tienda.md)
- [Configuració](configuracion/README.md)
- [Extensions](extensiones/README.md)

## Fitxers de StereoSat

| Fitxer o carpeta | Contingut |
|---|---|
| `%APPDATA%\StereoSat\StereoSat.WinUI.configuracion.json` | Les opcions de configuració |
| `%APPDATA%\StereoSat\StereoSat.WinUI.layout.xml` | La posició dels taulers |
| `%LOCALAPPDATA%\StereoSat\` | La reixa del geoide, les extensions instal·lades i les seves dades, i l'autorització d'ús |
| `%TEMP%\StereoSat.WinUI.log` | El registre d'errors; envia'l si informes d'un problema |

En la versió instal·lada des de Microsoft Store, Windows pot redirigir `%APPDATA%` i `%LOCALAPPDATA%` a la
carpeta de dades de l'aplicació.
