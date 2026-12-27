# Realidad virtual
<!-- id: stereosat.config.realidad-virtual -->

La sección «Realidad virtual» ajusta la ventana que muestra el comando [«Ventana de
RV»](../pestana-inicio/vision-estereoscopica.md) (RV, realidad virtual) en las gafas de realidad virtual. La
ventana es plana y queda fija en la habitación.

| Opción | Intervalo | Por defecto | Efecto |
|---|---|---|---|
| «Ancho de la ventana (m)» | De 0,3 a 3 metros, ambos incluidos | 1 | El ancho de la ventana; el alto es 9/16 del ancho |
| «Distancia (m)» | De 0,5 a 5 metros, ambos incluidos | 1,2 | La distancia de tu cabeza al centro de la ventana al centrarla |
| «Passthrough» | Activado o desactivado | Activado | Muestra la habitación alrededor de la ventana |

«Passthrough» (ver el entorno real a través de las gafas) funciona si las gafas y su entorno de ejecución de
OpenXR (el estándar de Khronos para realidad virtual) lo ofrecen. Si las últimas gafas usadas no lo ofrecen,
la descripción de la opción lo indica. Unas Meta Quest conectadas con Link no ofrecen passthrough a StereoSat.

Los cambios se aplican también a una sesión en marcha. Para recolocar la ventana delante de tu cabeza, usa
«Recentrar la ventana de RV».
