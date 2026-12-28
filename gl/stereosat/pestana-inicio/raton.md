# Grupo «Rato»
<!-- id: stereosat.group.mouse -->
<!-- origen: f0f6af13eefda2c44b5df6adbdd51c788dff276b -->

O grupo «Rato» da pestana «Inicio» controla como moves a imaxe e a altura do cursor. O cursor é
o punto do terreo que sinala a marca fixa do centro da zona da imaxe.

## Mover a imaxe co rato

Este modo captura o rato: o punteiro desaparece e o movemento do rato despraza a imaxe. Ten o
atallo de teclado barra espazadora.

1. Preme «Mover a imaxe co rato» ou a barra espazadora.
2. Move o rato. A marca avanza sobre a imaxe no sentido do rato.
3. Preme a barra espazadora ou Esc para desactivar a captura do rato.

| Acción co rato capturado | Resultado |
|---|---|
| Xirar a roda | Cambia o zoom; cunha parella e un rato XYZ, a altura do cursor |
| Maiús + roda, cunha parella | Cambia a altura do cursor; cun rato XYZ, o zoom |
| Manter premida Ctrl | Libera o rato temporalmente |
| Botón esquerdo, mentres unha extensión pide un punto | Mide o punto na posición do cursor |

Mentres o modo está activado, StereoSat mostra sobre a imaxe a mensaxe «Captura do rato activada.
Preme … ou Esc para desactivar a captura do rato. Mantén premida Ctrl para liberar o rato
temporalmente.», co atallo no lugar dos puntos suspensivos. Podes ocultar a mensaxe na
sección [«Ratos»](../configuracion/ratones.md). Nesa sección tamén escolles que a roda cambie a
altura («Rato XYZ») ou asignas esa función a un segundo rato ou trackball.

Sen capturar o rato, podes arrastrar a imaxe co botón esquerdo ou central, cambiar o zoom coa
roda, cambiar a altura con Maiús + roda (cunha parella) e axustar a vista cun dobre clic. Cun rato
XYZ e unha parella, a roda cambia a altura e Maiús + roda, o zoom.

## Axustes de velocidade

O botón «Axustes de velocidade» abre dous controis desprazables, cada un cun factor de 0,1 a 10, ambos incluídos.
O factor 1 non cambia a velocidade.

| Control | Multiplica |
|---|---|
| «Velocidade en XY» | O desprazamento da imaxe co rato capturado |
| «Velocidade en Z» | O cambio da altura do cursor coa roda, os ratos de Z e Maiús + roda |

1. Move o control desprazable ata o factor que queiras. O panel mostra o valor, por exemplo ×1,00.
2. Preme «Restablecer» para restablecer ambos factores a 1.

StereoSat garda os dous factores. Non cambian o arrastre co punteiro, o zoom nin os comandos.

## Proxectar Z

«Proxectar Z» é un botón de alternancia. Está dispoñible cunha parella aberta e desactivado cada vez que
se inicia StereoSat. Non ten atallo por defecto.

1. Preme «Proxectar Z».
2. Move a imaxe. A altura do cursor actualízase en cada posición.

StereoSat toma a altura do primeiro modelo dixital de superficies (MDS, unha grella de alturas) cargado que
a ten nesa posición. Se ningún a ten, calcula a altura por correlación, é dicir, buscando os
mesmos detalles nas dúas imaxes. StereoSat engade «(MDS)» ou «(correlación)» á altura mostrada sobre a imaxe.

- Onde un MDS ou a correlación dan a altura, a roda e os ratos de Z non a cambian.
- Onde non se pode calcular, o cursor conserva a altura anterior.
- A altura por correlación pode ser aproximada ata que remata o cálculo do punto.
- Un MDS con alturas EGM2008 (referidas ao xeoide do modelo gravitatorio de 2008) necesita a malla do
  xeoide (ver [«Xeoide»](../configuracion/geoide.md)).
