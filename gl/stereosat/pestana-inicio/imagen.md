# Grupo «Imaxe»
<!-- id: stereosat.group.image -->
<!-- origen: 6eb8edbc80142877e184b1f6cd355cedf52a0fd4 -->

O grupo «Imaxe» da lapela «Inicio» cambia como se ven as imaxes. Non modifica os ficheiros. Os seus dous
botóns son despregables: ao premelos aparece un panel de controis.

## Axustes de imaxe

![Despregable «Axustes de imaxe» co brillo, o contraste e a gamma](../../images/stereosat-ajustes-de-imagen.png)

| Control | Efecto |
|---|---|
| «Brillo (%)» | Aclara ou escurece; de -100 a 100, ambos incluídos |
| «Contraste (%)» | Aumenta ou reduce a diferenza entre claros e escuros; de -100 a 100 |
| «Gamma» | Aclara ou escurece os tons medios; de 0,1 a 10 |
| «Negativo» | Inverte as cores |
| «Tons de gris» | Mostra a imaxe en branco e negro |
| «Restablecer» | Quita todos os axustes |

Os axustes aplícanse ás dúas imaxes e non se gardan: StereoSat arranca sen axustes.

## Bandas

Unha banda é cada unha das canles dunha imaxe multiespectral. «Bandas» escolle que bandas se ven como
vermello, verde e azul na pantalla.

![Despregable «Bandas» con «Falsa cor infravermella» escollida](../../images/stereosat-bandas.png)

| Opción | Mostra | Requisito |
|---|---|---|
| «Cor natural» | As cores que ve o ollo (opción inicial) | Ningún |
| «Falsa cor infravermella» | A vexetación en tons vermellos | 3 bandas ou máis, con infravermello próximo, vermello e verde |
| «Auga e costa» | Detalles da auga e da costa | 3 bandas ou máis, con verde, azul e azul costeiro |
| «Unha banda en grises» | A banda que escolles na lista | 2 bandas ou máis |
| «Personalizada» | As tres bandas que escolles para vermello, verde e azul | 3 bandas ou máis |
| «Restablecer» | Volve a «Cor natural» | |

As bandas de transparencia non contan. As opcións que a imaxe non admite están desactivadas. Cunha
parella, as dúas imaxes deben ter as bandas escollidas. O panel indica de onde sae a orde das
bandas:

- «Orde das bandas lida dos metadatos da imaxe.»
- «Orde das bandas escollida no panel «Capas».»
- «Orde das bandas suposta. Para cambiala, fai clic co botón dereito na imaxe en «Capas».» Ver
  [Orde das bandas](../panel-capas.md).

Unha imaxe de vermello, verde e azul non ten infravermello nin azul costeiro, así que «Falsa cor infravermella» e
«Auga e costa» están desactivadas. O modelo de exemplo de [Primeiros pasos](../primeros-pasos.md) ten 8
bandas e admite todas as opcións.

Para ver outras bandas:

1. Preme «Bandas».
2. Selecciona unha opción.
3. En «Unha banda en grises» ou «Personalizada», escolle as bandas nas listas.

Coa disposición «Anaglifo», se as tres canles non mostran a mesma banda, o anaglifo envía a cada
ollo unha banda distinta e o relevo percíbese mal. O panel advírteo; preme «Mostrar en grises» para
activar «Tons de gris».

A elección mantense ata que pechas StereoSat. Con imaxes de 16 bits, StereoSat axusta o
contraste de cada banda automaticamente.
