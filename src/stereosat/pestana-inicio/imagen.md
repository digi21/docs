# Grupo «Imagen»
<!-- id: stereosat.group.image -->

El grupo «Imagen» de la pestaña «Inicio» cambia cómo se ven las imágenes. No modifica los ficheros. Sus dos
botones son desplegables: al pulsarlos aparece un panel de controles.

## Ajustes de imagen

![Desplegable «Ajustes de imagen» con el brillo, el contraste y la gamma](../../images/stereosat-ajustes-de-imagen.png)

| Control | Efecto |
|---|---|
| «Brillo (%)» | Aclara u oscurece; de -100 a 100, ambos incluidos |
| «Contraste (%)» | Aumenta o reduce la diferencia entre claros y oscuros; de -100 a 100 |
| «Gamma» | Aclara u oscurece los tonos medios; de 0,1 a 10 |
| «Negativo» | Invierte los colores |
| «Tonos de gris» | Muestra la imagen en blanco y negro |
| «Restablecer» | Quita todos los ajustes |

Los ajustes se aplican a las dos imágenes y no se guardan: StereoSat arranca sin ajustes.

## Bandas

Una banda es cada uno de los canales de una imagen multiespectral. «Bandas» elige qué bandas se ven como
rojo, verde y azul en la pantalla.

![Desplegable «Bandas» con «Falso color infrarrojo» elegido](../../images/stereosat-bandas.png)

| Opción | Muestra | Requisito |
|---|---|---|
| «Color natural» | Los colores que ve el ojo (opción inicial) | Ninguno |
| «Falso color infrarrojo» | La vegetación en tonos rojos | 3 bandas o más, con infrarrojo cercano, rojo y verde |
| «Agua y costa» | Detalles del agua y de la costa | 3 bandas o más, con verde, azul y azul costero |
| «Una banda en grises» | La banda que eliges en la lista | 2 bandas o más |
| «Personalizada» | Las tres bandas que eliges para rojo, verde y azul | 3 bandas o más |
| «Restablecer» | Vuelve a «Color natural» | |

Las bandas de transparencia no cuentan. Las opciones que la imagen no admite están deshabilitadas. Con un
par, las dos imágenes deben tener las bandas elegidas. El panel indica de dónde sale el orden de las
bandas:

- «Orden de bandas leído de los metadatos de la imagen.»
- «Orden de bandas elegido en el panel «Capas».»
- «Orden de bandas supuesto. Para cambiarlo, haz clic con el botón derecho en la imagen en «Capas».» Ver
  [Orden de las bandas](../panel-capas.md).

Una imagen de rojo, verde y azul no tiene infrarrojo ni azul costero, así que «Falso color infrarrojo» y
«Agua y costa» están deshabilitadas. El modelo de ejemplo de [Primeros pasos](../primeros-pasos.md) tiene 8
bandas y admite todas las opciones.

Para ver otras bandas:

1. Pulsa «Bandas».
2. Selecciona una opción.
3. En «Una banda en grises» o «Personalizada», elige las bandas en las listas.

Con la disposición «Anaglifo», si los tres canales no muestran la misma banda, el anaglifo entrega a cada
ojo una banda distinta y el relieve se percibe mal. El panel lo advierte; pulsa «Mostrar en grises» para
activar «Tonos de gris».

La elección se mantiene hasta que cierras StereoSat. Con imágenes de 16 bits, StereoSat ajusta el
contraste de cada banda automáticamente.
