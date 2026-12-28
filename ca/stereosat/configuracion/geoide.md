# Geoide
<!-- id: stereosat.config.geoide -->
<!-- origen: ebfa9fe30ee4deac9aa8f35966d7bab543707498 -->

La secció «Geoide» baixa la reixa del geoide EGM2008. El geoide és la superfície de referència de les
alçades ortomètriques (les que fan servir els mapes), i EGM2008 és el model gravitatori terrestre de 2008 de la
National Geospatial-Intelligence Agency (NGA). La reixa, d'1 minut d'arc, ocupa 933 MB (1 MB = 1.000.000
bytes) i StereoSat no la inclou.

La reixa és necessària per:

- mostrar l'alçada EGM2008 del cursor (vegeu [«Coordenades»](coordenadas.md));
- fer servir un [model digital de superfícies](../modelos-digitales-de-superficies.md) (MDS) amb alçades EGM2008;
- escriure alçades EGM2008 a «Vés a coordenades» i al fitxer de punts de l'ajust en bloc d'RPC
  (coeficients polinòmics racionals).

## Baixar

1. Prem «Baixar».
2. Confirma a «Vols baixar la reixa EGM2008?».
3. Segueix el progrés en aquesta secció o a [Tasques en segon pla](../tareas-en-segundo-plano.md). Prem
   «Cancel·la» per aturar la baixada.

L'estat passa de «No baixada» a «Baixada (…)». La reixa es desa a
`%LOCALAPPDATA%\StereoSat\Mallas`.

## Esborrar

1. Prem «Esborra».
2. Confirma a «Vols esborrar la reixa EGM2008?». StereoSat deixa de mostrar alçades EGM2008.

## Errors

| Missatge | Què cal fer |
|---|---|
| «La baixada ha fallat: …» | Comprova la connexió i l'espai lliure i torna a baixar-la |
| «el fitxer baixat no té la mida esperada. Torna a baixar-lo.» | Torna a baixar-la |
| «el servidor no ha enviat dades durant 60 segons. Torna a provar la baixada.» | Torna-ho a provar més tard |
| «No s'ha pogut esborrar la reixa: …» | Corregeix la causa que indica el missatge, per exemple un fitxer en ús, i torna a esborrar-la |
