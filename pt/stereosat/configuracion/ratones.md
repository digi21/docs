# Ratos
<!-- id: stereosat.config.ratones -->
<!-- origen: 06e963511c64ffbb2cdd23fe09c2abbc2bf5697a -->

A secção «Ratos» atribui uma função a cada rato ou trackball (rato de bola) ligado. Um segundo
dispositivo pode controlar a altura do cursor, o ponto do terreno assinalado pela marca central, enquanto o
principal move a imagem. Com um só rato, a função «Rato XYZ» altera a altura com a roda. A
função aplica-se enquanto [«Mover a imagem com o rato»](../pestana-inicio/raton.md) estiver ativado; a
roda de um rato XYZ também altera a altura sem ativar esse modo.

## Atribuir uma função

1. Escolha o dispositivo em «Rato».
2. Escolha a respetiva função em «Função».

| Função | O que faz o dispositivo |
|---|---|
| «Rato XY: move o cursor» (predefinido) | Desloca a imagem; a roda altera o zoom |
| «Rato XYZ: move o cursor e a roda altera a sua altura» | Desloca a imagem; a roda sobe e desce o cursor |
| «Rato de Z: o movimento horizontal altera a altura do cursor» | O movimento horizontal sobe e desce o cursor |
| «Rato de Z: o movimento vertical altera a altura do cursor» | O movimento vertical sobe e desce o cursor |

Um rato de Z não desloca a imagem. Um dispositivo que não esteja ligado aparece como «(não ligado)».

## Alterar o zoom com um rato XYZ

Ao escolher «Rato XYZ», um aviso por baixo de «Função» lembra que a roda deixa de alterar o zoom. Para
o alterar:

- Clique em «Ampliar» ou «Reduzir» no grupo [«Zoom»](../pestana-inicio/zoom.md).
- Prima Page Down para ampliar ou Page Up para reduzir. Pode alterar estas teclas em
  [«Atalhos de teclado»](atajos.md); o aviso mostra as que estão atribuídas.
- Mantenha Shift premida e rode a roda.

## Passos de altura por contagem

«Passos de altura por contagem» está disponível para um rato de Z. Indica quanto varia a altura por cada
contagem do sensor do rato (a unidade de movimento enviada pelo dispositivo), em passos. Um passo é a
variação de altura correspondente a um entalhe da roda. Aceita valores de -100 a 100, inclusive; o valor predefinido é 1.
Um valor negativo inverte o sentido.

## Roda

| Situação | Roda | Shift + roda |
|---|---|---|
| Rato XY, com um par | Zoom | Altura do cursor |
| Rato XYZ ou rato de Z, com um par | Altura do cursor | Zoom |
| Sem um par | Zoom | Zoom |

Sem capturar o rato, o StereoSat não distingue em que rato se está a rodar a roda: se um dos ratos ligados for
um rato XYZ, a roda de qualquer um deles altera a altura.

O fator «Velocidade em Z» de [«Ajustes de velocidade»](../pestana-inicio/raton.md) multiplica a variação de
altura.

## Mostrar a mensagem de captura do rato

«Mostrar a mensagem de captura do rato», ativado por predefinição, mostra sobre a imagem como terminar a
captura e como libertar o rato temporariamente com Ctrl.
