# Panel «Capas»
<!-- id: stereosat.panel.layers -->
<!-- origen: b4073f5bead4800259d3826e6d8d08369fdc2f00 -->

O panel «Capas» contén as imaxes cargadas e os [modelos dixitais de
superficies](modelos-digitales-de-superficies.md) (MDS, grellas de alturas). Nel escolles que imaxe ve
cada ollo.

![Panel «Capas» coas imaxes esquerda e dereita marcadas, unha terceira imaxe sen marcar e un MDS](../images/stereosat-capas.png)

## Botóns

| Botón | Acción |
|---|---|
| «Engadir imaxes…» | Abre ficheiros do teu equipo (ver [Abrir imaxes](abrir-imagenes.md)) |
| «Engadir desde un URL…» (icona de nube) | Abre imaxes dun contedor de Azure Blob Storage |

## Fila dunha imaxe

| Elemento | Acción |
|---|---|
| Caixa de verificación («Mostrar ou ocultar a imaxe») | Mostra ou oculta o debuxo; a imaxe segue cargada |
| Nome e tamaño en píxeles | Ao deter o punteiro, mostra a ruta ou o enderezo web sen a sinatura de acceso |
| «E» («Imaxe do ollo esquerdo») | Escolle a imaxe para o ollo esquerdo |
| «D» («Imaxe do ollo dereito») | Escolle a imaxe para o ollo dereito |
| «×» («Quitar a imaxe») | Quita a imaxe da lista de imaxes cargadas; non borra o ficheiro |

## Formar unha parella

1. Preme «E» na imaxe do ollo esquerdo.
2. Preme «D» na imaxe do ollo dereito.

StereoSat mostra a parella. Cada marca está como máximo nunha imaxe, e cada imaxe ten como máximo unha
marca. Cunha soa marca, StereoSat mostra só a imaxe marcada. Se a parella non se pode formar (unha
imaxe sen coeficientes polinómicos racionais, RPC, ou dúas imaxes que non se solapan), StereoSat mostra
o motivo e desfai a última asignación de «E» ou «D» a unha imaxe. Se quitas do panel unha imaxe da parella, StereoSat mostra só a outra.

## Menú contextual dunha imaxe

Fai clic co botón dereito na fila.

| Entrada | Acción |
|---|---|
| «Zoom extensión» | Axusta a vista á xanela; está activada se a imaxe se mostra |
| «Mostrar soa» | Mostra a imaxe sen formar parella |
| «Orde das bandas» | Indica que é cada banda; aparece en imaxes de 2 ou máis bandas |
| «Propiedades…» | Mostra a ruta ou o URL, o tamaño, os niveis da pirámide (copias reducidas da imaxe), as bandas, os bits por mostra e a orixe dos RPC |

O dobre clic na fila executa «Zoom extensión» se a imaxe se mostra e, se non, móstraa soa.

## Orde das bandas

Unha banda é cada unha das canles dunha imaxe multiespectral, por exemplo vermello ou infravermello próximo.
StereoSat recoñece as bandas polos metadatos. Se a imaxe non os ten, supón unha orde: nunha imaxe
de 4 bandas, azul, verde, vermello e infravermello. Se as cores son incorrectas, cambia a orde:

1. Fai clic co botón dereito na imaxe.
2. Selecciona «Orde das bandas».
3. Escolle unha opción.

A primeira opción comeza por «Automático» e indica a orde recoñecida e a súa orixe. As demais dependen do
número de bandas:

| Bandas | Opcións |
|---|---|
| 2 | «Gris, transparencia» e «Dúas bandas» |
| 4 | «Vermello, Verde, Azul, Infravermello próximo 1», «Azul, Verde, Vermello, Infravermello próximo 1», «Vermello, Verde, Azul, Transparencia» e «Sen identificar» |
| 8 | «WorldView» (seguida das súas bandas) e «Sen identificar» |
| Outro número, 3 ou máis | «Sen identificar» |

Os nomes de banda que usa StereoSat son «Azul costeiro», «Azul», «Verde», «Amarelo», «Vermello», «Bordo vermello»,
«Infravermello próximo 1», «Infravermello próximo 2», «Pancromática» e «Transparencia». Unha banda sen función
coñecida chámase «Banda» seguida do seu número. StereoSat lembra a opción para esa imaxe. «Automático» borra a orde de bandas gardada para a imaxe seleccionada. As bandas que se ven en
pantalla escóllense no botón [«Bandas»](pestana-inicio/imagen.md).

## Fila dun MDS

Os MDS aparecen debaixo das imaxes, na orde de carga. Cada fila mostra o nome, o tamaño en
celas, o lado da cela en metros e o botón «×» («Quitar o MDS»). StereoSat non debuxa os MDS.
