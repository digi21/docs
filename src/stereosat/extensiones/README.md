# Extensiones
<!-- id: stereosat.extensions -->

Una extensión añade funciones a StereoSat. Las instalas desde la [Tienda](../tienda.md). Las tres extensiones
de Digi21 son de pago, necesitan una licencia y tienen una demostración de 7 días. Cada una crea su propia
pestaña en el ribbon (la cinta de opciones).

| Extensión | Qué calcula | Pestaña | Página |
|---|---|---|---|
| MDS y nube densa | El modelo digital de superficies (MDS, una rejilla de alturas) y una nube de puntos del terreno que cubren las dos imágenes | «MDS» | [MDS y nube densa](mds-y-nube-densa.md) |
| Ortofoto | Una imagen corregida de la perspectiva y el relieve, que se superpone a un mapa | «Ortofoto» | [Ortofoto](ortofoto.md) |
| Ajuste en bloque de RPC | Correcciones de los coeficientes polinómicos racionales (RPC) de las dos imágenes a partir de puntos medidos | «Ajuste» | [Ajuste en bloque de RPC](ajuste-en-bloque-de-rpc.md) |

Las tres necesitan un par abierto con RPC.

## Instalar una extensión

1. Abre la [Tienda](../tienda.md).
2. Selecciona la extensión y pulsa «Instalar».
3. Pulsa «Pedir una demostración», o activa la licencia que hayas comprado (ver
   [«Licencias»](../configuracion/licencias.md)).
4. Cierra StereoSat y vuelve a abrirlo.

La pestaña de la extensión aparece en el ribbon. Si ejecutas su comando sin licencia, StereoSat muestra
«Licencia necesaria».

## Elegir la extensión

- Para calcular un MDS o una nube de puntos a partir del par, usa MDS y nube densa.
- Para obtener una imagen que se superponga a un mapa, usa Ortofoto. La extensión Ortofoto puede usar el MDS que calcula MDS y nube densa.
- Para corregir la posición de las imágenes con puntos de apoyo, usa Ajuste en bloque de RPC antes de
  calcular el MDS o la ortofoto.

Las extensiones calculan con las correcciones que el ajuste guarda en los ficheros `.digi3d_rpcba`.
