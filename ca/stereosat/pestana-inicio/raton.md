# Grup «Ratolí»
<!-- id: stereosat.group.mouse -->
<!-- origen: f0f6af13eefda2c44b5df6adbdd51c788dff276b -->

El grup «Ratolí» de la pestanya «Inici» controla com mous la imatge i l'alçada del cursor. El cursor és
el punt del terreny que assenyala la marca fixa del centre de la zona de la imatge.

## Moure la imatge amb el ratolí

Aquest mode captura el ratolí: el punter desapareix i el moviment del ratolí desplaça la imatge. Té com a
drecera de teclat la barra espaiadora.

1. Prem «Mou la imatge amb el ratolí» o la barra espaiadora.
2. Mou el ratolí. La marca avança sobre la imatge en el sentit del ratolí.
3. Prem la barra espaiadora o Esc per desactivar la captura del ratolí.

| Acció amb el ratolí capturat | Resultat |
|---|---|
| Girar la roda | Canvia el zoom; amb un parell i un ratolí XYZ, l'alçada del cursor |
| Maj + roda, amb un parell | Canvia l'alçada del cursor; amb un ratolí XYZ, el zoom |
| Mantenir premuda Ctrl | Allibera el ratolí temporalment |
| Botó esquerre, mentre una extensió demana un punt | Mesura el punt a la posició del cursor |

Mentre el mode està activat, StereoSat mostra sobre la imatge el missatge «Captura del ratolí activada.
Prem … o Esc per desactivar la captura del ratolí. Mantén premuda Ctrl per alliberar el ratolí
temporalment.», amb la drecera al lloc dels punts suspensius. Pots amagar el missatge a la
secció [«Ratolins»](../configuracion/ratones.md). En aquesta secció també tries que la roda canviï
l'alçada («Ratolí XYZ») o assignes aquesta funció a un segon ratolí o una bola de control.

Sense capturar el ratolí, pots arrossegar la imatge amb el botó esquerre o central, canviar el zoom amb la
roda, canviar l'alçada amb Maj + roda (amb un parell) i ajustar la vista amb un doble clic. Amb un ratolí
XYZ i un parell, la roda canvia l'alçada i Maj + roda, el zoom.

## Ajustos de velocitat

El botó «Ajustos de velocitat» obre dos controls lliscants, cadascun amb un factor de 0,1 a 10, tots dos inclosos.
El factor 1 no canvia la velocitat.

| Control | Multiplica |
|---|---|
| «Velocitat en XY» | El desplaçament de la imatge amb el ratolí capturat |
| «Velocitat en Z» | El canvi de l'alçada del cursor amb la roda, els ratolins de Z i Maj + roda |

1. Mou el control lliscant fins al factor que vulguis. El tauler mostra el valor, per exemple ×1,00.
2. Prem «Restableix» per tornar a posar els dos factors a 1.

StereoSat desa els dos factors. No canvien l'arrossegament amb el punter, el zoom ni les ordres.

## Projectar Z

«Projecta Z» és un botó de commutació. Està habilitat amb un parell obert i desactivat cada vegada que
s'inicia StereoSat. No té cap drecera per defecte.

1. Prem «Projecta Z».
2. Mou la imatge. L'alçada del cursor s'actualitza a cada posició.

StereoSat pren l'alçada del primer model digital de superfícies (MDS, una graella d'alçades) carregat que
en té en aquesta posició. Si cap no en té, calcula l'alçada per correlació, és a dir, buscant els
mateixos detalls a les dues imatges. StereoSat afegeix «(MDS)» o «(correlació)» a l'alçada que es mostra sobre la imatge.

- On un MDS o la correlació donen l'alçada, la roda i els ratolins de Z no la canvien.
- On no es pot calcular, el cursor conserva l'alçada anterior.
- L'alçada per correlació pot ser aproximada fins que acaba el càlcul del punt.
- Un MDS amb alçades EGM2008 (referides al geoide del model gravitatori de 2008) necessita la reixa del
  geoide (vegeu [«Geoide»](../configuracion/geoide.md)).
