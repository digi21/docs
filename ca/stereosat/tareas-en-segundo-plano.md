# Tasques en segon pla
<!-- id: stereosat.panel.background-tasks -->
<!-- origen: 74d47b9eb450f49b06c77857d9204cb3db94093f -->

El panell «Tasques en segon pla», sota la imatge, mostra els treballs llargs que StereoSat executa
mentre continues fent servir el programa:

- la conversió d'imatges JPEG 2000 i productes DIMAP (format de lliurament d'imatges de satèl·lit) a COG
  (Cloud Optimized GeoTIFF);
- la baixada de la reixa del geoide EGM2008 (la diferència entre alçades el·lipsoïdals i alçades sobre el
  geoide);
- els càlculs de les extensions: MDS (model digital de superfícies), núvol de punts i ortofoto.

![Panell «Tasques en segon pla» amb una tasca finalitzada, una amb error i una altra en curs](../images/stereosat-tareas.png)

Sense tasques, el panell mostra «No hi ha tasques en segon pla». El panell demana atenció quan comença una
tasca.

## Elements d'una fila

Cada tasca té un nom, un estat, una barra de progrés i un botó.

| Estat | Significat |
|---|---|
| Text de la fase en curs, per exemple «S'està escrivint el COG» | La tasca continua en marxa |
| «S'està cancel·lant…» | Has premut el botó de cancel·lar |
| «Tasca finalitzada» | La tasca ha acabat correctament |
| «Cancel·lada» | La tasca s'ha cancel·lat |
| «Error: …» | La tasca ha fallat; el text indica el motiu |

## Cancel·lar o treure una tasca

1. Prem el botó «Cancel·la» d'una tasca en curs per aturar-la. StereoSat esborra els fitxers
   temporals.
2. Prem el botó «Treu» d'una tasca acabada per eliminar-ne la fila.
3. Prem «Treu les tasques acabades» per eliminar totes les files que no estan en curs.

StereoSat no treu cap fila automàticament. Una sol·licitud de cancel·lació rebuda mentre la tasca escriu
els fitxers de destinació pot no interrompre l'escriptura; en aquest cas, la tasca finalitza i escriu els
fitxers de destinació.

## Tancar StereoSat amb tasques en curs

StereoSat mostra el quadre «Vols tancar StereoSat?» amb el nombre de tasques en curs.

1. Prem «No tanquis StereoSat» per continuar treballant. És l'opció predeterminada.
2. Prem «Cancel·la les tasques i tanca» per aturar-les. StereoSat espera fins a 30 segons que acabin
   i mostra «S'estan cancel·lant les tasques en segon pla abans de tancar StereoSat…».
