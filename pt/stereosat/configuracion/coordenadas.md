# Coordenadas
<!-- id: stereosat.config.coordenadas -->
<!-- origen: 2ed8ff3a50070a8287d4d76169dc485029eb4b7c -->

A secção «Coordenadas» permite escolher as coordenadas do cursor que o StereoSat mostra sobre a imagem, em baixo à
esquerda. O cursor é o ponto do terreno da marca central. As coordenadas só são apresentadas com um
par aberto.

![Coordenadas UTM e altura elipsoidal do cursor sobre a imagem](../../images/stereosat-coordenadas.jpg)

## Coordenadas horizontais

1. Escolha uma opção em «Coordenadas horizontais».

| Opção | Mostra |
|---|---|
| «Nenhuma» | Nada |
| «Geográficas (WGS 84)» | Longitude e latitude em graus com 7 casas decimais, no sistema geodésico mundial de 1984 |
| «UTM» (por predefinição) | Este e norte em metros com 3 casas decimais e o nome do sistema da projeção Universal Transversa de Mercator |
| «Píxel do nível 0» | Linha e coluna em cada imagem à resolução máxima, com 1 casa decimal |

## Altura

1. Escolha uma opção em «Altura».

| Opção | Mostra |
|---|---|
| «Nenhuma» | Nada |
| «Elipsoidal» (por predefinição) | A altura em metros acima do elipsoide WGS 84, com 3 casas decimais |
| «Ortométrica (EGM2008)» | A altura em metros acima do geoide EGM2008 (modelo gravimétrico terrestre de 2008), com 3 casas decimais |

A altura ortométrica precisa da grelha do [geoide](geoide.md). Sem ela, o StereoSat mostra «Grelha EGM2008
não transferida (ver Configuração… → Geoide)».

Com [«Projetar Z»](../pestana-inicio/raton.md) ativado, a altura termina em «(MDS)» se for fornecida por um modelo
digital de superfície ou em «(correlação)» se o StereoSat a calcular comparando as duas imagens. Um valor que
não pode ser calculado é apresentado como «—».
