# Xeoide
<!-- id: stereosat.config.geoide -->
<!-- origen: ebfa9fe30ee4deac9aa8f35966d7bab543707498 -->

A sección «Xeoide» descarga a malla do xeoide EGM2008. O xeoide é a superficie de referencia das
alturas ortométricas (as que usan os mapas), e EGM2008 é o modelo gravitatorio terrestre de 2008 da
National Geospatial-Intelligence Agency (NGA). A malla, de 1 minuto de arco, ocupa 933 MB (1 MB = 1.000.000
bytes) e StereoSat non a inclúe.

A malla é necesaria para:

- mostrar a altura EGM2008 do cursor (ver [«Coordenadas»](coordenadas.md));
- usar un [modelo dixital de superficies](../modelos-digitales-de-superficies.md) (MDS) con alturas EGM2008;
- escribir alturas EGM2008 en «Ir a coordenadas» e no ficheiro de puntos do axuste en bloque de RPC
  (coeficientes polinómicos racionais).

## Descargar

1. Preme «Descargar».
2. Confirma en «Descargar a malla EGM2008?».
3. Sigue o progreso nesta sección ou en [Tarefas en segundo plano](../tareas-en-segundo-plano.md). Preme
   «Cancelar» para deter a descarga.

O estado pasa de «Non descargada» a «Descargada (…)». A malla gárdase en
`%LOCALAPPDATA%\StereoSat\Mallas`.

## Borrar

1. Preme «Borrar».
2. Confirma en «Borrar a malla EGM2008?». StereoSat deixa de mostrar alturas EGM2008.

## Erros

| Mensaxe | Que facer |
|---|---|
| «A descarga fallou: …» | Comproba a conexión e o espazo libre e volve descargar |
| «o ficheiro descargado non ten o tamaño esperado. Volve descargalo.» | Volve descargar |
| «o servidor non enviou datos durante 60 segundos. Volve tentar a descarga.» | Volve tentalo máis tarde |
| «Non se puido borrar a malla: …» | Corrixe a causa que indica a mensaxe, por exemplo un ficheiro en uso, e volve borrar |
