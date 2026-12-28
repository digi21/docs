# Grupo «Ir para»
<!-- id: stereosat.view.go-to-coordinates -->
<!-- origen: 7b96d4f7f497e3d44fde1aea47d1f511e2f3fe41 -->

O grupo «Ir para» do separador «Início» leva o cursor, o ponto do terreno da marca central, para uma
posição. Os dois botões precisam de um par aberto e não têm atalhos predefinidos. A escala e a rotação da
vista mantêm-se.

## Ir para a origem

«Ir para a origem» coloca o cursor no ponto de origem do modelo: a longitude, a latitude e a altura de
referência dos coeficientes polinomiais racionais (RPC, o modelo matemático da imagem) da imagem
esquerda.

## Ir para coordenadas

![Caixa «Ir para coordenadas» com os três sistemas de coordenadas e um ficheiro de pontos aberto](../../images/stereosat-ir-a-coordenadas.png)

1. Prima «Ir para coordenadas».
2. Escolha uma opção em «Sistema de coordenadas».
3. Introduza as coordenadas na caixa de texto, com o título «X Y [Z]» ou, para coordenadas geográficas,
   «Longitude Latitude [h]». A caixa abre com a posição atual do cursor.
4. Prima «OK».

| Sistema | O que introduzir |
|---|---|
| «Projetadas (UTM) + altura elipsoidal» | X (este), Y (norte) e Z em metros. UTM significa Universal Transversa de Mercator |
| «Projetadas (UTM) + altura EGM2008» | X e Y em metros, e Z em metros acima do geoide EGM2008, o modelo gravimétrico terrestre de 2008 |
| «Geográficas WGS 84 + altura elipsoidal» | Longitude e latitude em graus decimais do sistema geodésico mundial de 1984 (WGS 84), e altura em metros |

A altura elipsoidal mede-se acima do elipsoide WGS 84. A opção EGM2008 está desativada se ainda não tiver
transferido a grelha do geoide em [«Geoide»](../configuracion/geoide.md).

Introduza 2 ou 3 números separados por espaços, vírgulas, pontos e vírgulas ou tabulações. Use o ponto como
separador decimal, porque a vírgula separa números. Sem o terceiro número, o cursor mantém a altura
atual. Se «Projetar Z» estiver ativado e o destino tiver uma altura, o cursor assume essa altura.

Se as coordenadas não forem válidas ou o ponto ficar fora de uma das imagens, a caixa permanece aberta e
mostra o motivo a vermelho, por exemplo «O ponto … fica fora de pelo menos uma das duas imagens do
par.» ou «Esperavam-se 2 ou 3 números (X Y Z) e foram encontrados …».

O StereoSat memoriza o último sistema escolhido.

## Escolher o ponto de um ficheiro

1. Prima «Abrir ficheiro de pontos…» na caixa de diálogo.
2. Selecione um ficheiro de texto.
3. Clique num ponto da lista, que mostra «Nome», X, Y, Z e «Descrição». As coordenadas desse ponto passam
   para a caixa de texto.
4. Verifique se o «Sistema de coordenadas» corresponde ao do ficheiro. O StereoSat não converte as coordenadas.
5. Prima «OK».

O ficheiro tem um ponto por linha, com o nome, X, Y, Z e uma descrição opcional, separados por
espaços, tabulações, vírgulas, pontos e vírgulas ou pelo sinal de igual. Use o ponto decimal. O StereoSat ignora uma
primeira linha de cabeçalho e mostra os números das linhas inválidas. Exemplo:

```text
V1 431250.20 4475120.75 652.31 Esquina de nave
V2 431400.00 4475300.50 649.10
```
