# Geoide
<!-- id: stereosat.config.geoide -->

La sección «Geoide» descarga la malla del geoide EGM2008. El geoide es la superficie de referencia de las
alturas ortométricas (las que usan los mapas), y EGM2008 es el modelo gravitatorio terrestre de 2008 de la
National Geospatial-Intelligence Agency (NGA). La malla, de 1 minuto de arco, ocupa 933 MB (1 MB = 1.000.000
bytes) y StereoSat no la incluye.

La malla es necesaria para:

- mostrar la altura EGM2008 del cursor (ver [«Coordenadas»](coordenadas.md));
- usar un [modelo digital de superficies](../modelos-digitales-de-superficies.md) (MDS) con alturas EGM2008;
- escribir alturas EGM2008 en «Ir a coordenadas» y en el archivo de puntos del ajuste en bloque de RPC
  (coeficientes polinómicos racionales).

## Descargar

1. Pulsa «Descargar».
2. Confirma en «¿Descargar la malla EGM2008?».
3. Sigue el progreso en esta sección o en [Tareas en segundo plano](../tareas-en-segundo-plano.md). Pulsa
   «Cancelar» para detener la descarga.

El estado pasa de «No descargada» a «Descargada (…)». La malla se guarda en
`%LOCALAPPDATA%\StereoSat\Mallas`.

## Borrar

1. Pulsa «Borrar».
2. Confirma en «¿Borrar la malla EGM2008?». StereoSat deja de mostrar alturas EGM2008.

## Errores

| Mensaje | Qué hacer |
|---|---|
| «La descarga ha fallado: …» | Comprueba la conexión y el espacio libre y vuelve a descargar |
| «el fichero descargado no tiene el tamaño esperado. Vuelve a descargarlo.» | Vuelve a descargar |
| «el servidor no ha enviado datos durante 60 segundos. Vuelve a intentar la descarga.» | Vuelve a intentarlo más tarde |
| «No se pudo borrar la malla: …» | Corrige la causa que indica el mensaje, por ejemplo un fichero en uso, y vuelve a borrar |
