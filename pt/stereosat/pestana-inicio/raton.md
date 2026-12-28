# Grupo «Rato»
<!-- id: stereosat.group.mouse -->
<!-- origen: f0f6af13eefda2c44b5df6adbdd51c788dff276b -->

O grupo «Rato» do separador «Início» controla a forma como move a imagem e a altura do cursor. O cursor é
o ponto do terreno assinalado pela marca fixa no centro da área da imagem.

## Mover a imagem com o rato

Este modo captura o rato: o ponteiro desaparece e o movimento do rato desloca a imagem. O respetivo
atalho de teclado é a barra de espaços.

1. Prima «Mover a imagem com o rato» ou a barra de espaços.
2. Mova o rato. A marca avança sobre a imagem no sentido do movimento do rato.
3. Prima a barra de espaços ou Esc para desativar a captura do rato.

| Ação com o rato capturado | Resultado |
|---|---|
| Rodar a roda | Altera o zoom; com um par e um rato XYZ, a altura do cursor |
| Shift + roda, com um par | Altera a altura do cursor; com um rato XYZ, o zoom |
| Manter a tecla Ctrl premida | Liberta o rato temporariamente |
| Botão esquerdo, enquanto uma extensão pede um ponto | Mede o ponto na posição do cursor |

Enquanto o modo está ativo, o StereoSat apresenta sobre a imagem a mensagem «Captura do rato ativada.
Prime … ou Esc para desativar a captura do rato. Mantém a tecla Ctrl premida para libertar o rato
temporariamente.», com o atalho no lugar das reticências. Pode ocultar a mensagem na
secção [«Ratos»](../configuracion/ratones.md). Nessa secção também pode escolher que a roda altere a
altura («Rato XYZ») ou atribuir essa função a um segundo rato ou trackball.

Sem capturar o rato, pode arrastar a imagem com o botão esquerdo ou central, alterar o zoom com a
roda, alterar a altura com Shift + roda (com um par) e ajustar a vista com um duplo clique. Com um rato
XYZ e um par, a roda altera a altura e Shift + roda, o zoom.

## Ajustes de velocidade

O botão «Ajustes de velocidade» abre dois controlos de deslize, cada um com um fator de 0,1 a 10, inclusive.
O fator 1 não altera a velocidade.

| Controlo | Multiplica |
|---|---|
| «Velocidade em XY» | O deslocamento da imagem com o rato capturado |
| «Velocidade em Z» | A alteração da altura do cursor com a roda, os ratos de Z e Shift + roda |

1. Mova o controlo de deslize até ao fator que pretende. O painel apresenta o valor, por exemplo ×1,00.
2. Prima «Repor» para voltar a definir ambos os fatores como 1.

O StereoSat guarda os dois fatores. Estes não alteram o arrastamento com o ponteiro, o zoom nem os comandos.

## Projetar Z

«Projetar Z» é um botão de alternância. Está disponível com um par aberto e fica desligado sempre que
o StereoSat arranca. Não tem um atalho predefinido.

1. Prima «Projetar Z».
2. Mova a imagem. A altura do cursor é atualizada em cada posição.

O StereoSat usa a altura do primeiro modelo digital de superfície (MDS, uma grelha de alturas) carregado que
a tem nessa posição. Se nenhum a tiver, calcula a altura por correlação, ou seja, procurando os
mesmos detalhes nas duas imagens. A altura apresentada sobre a imagem termina em «(MDS)» ou «(correlação)».

- Onde um MDS ou a correlação fornecem a altura, a roda e os ratos de Z não a alteram.
- Onde não é possível calculá-la, o cursor mantém a altura anterior.
- A altura obtida por correlação pode ser aproximada até o cálculo do ponto terminar.
- Um MDS com alturas EGM2008 (referidas ao geoide do modelo gravitacional de 2008) precisa da grelha do
  geoide (ver [«Geoide»](../configuracion/geoide.md)).
