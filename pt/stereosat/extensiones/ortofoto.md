# Ortofoto
<!-- id: stereosat.orthophoto.compute-orthophoto -->
<!-- origen: 522d22ed0b56b38ea146678069b768273a4195c6 -->

A extensão «Calcular ortofoto» gera uma ortofoto: uma imagem sem os deslocamentos causados pela perspetiva e
pelo relevo, que pode ser sobreposta a um mapa. Usa uma das duas imagens do par e as alturas de um
modelo digital de superfície (MDS) ou uma altura constante. Precisa de um par com coeficientes polinomiais
racionais (RPC) e de uma [licença](README.md).

## Calcular

![Parte superior da caixa «Calcular ortofoto», com a imagem de origem e o tamanho do píxel](../../images/stereosat-ortofoto.png)

![Parte inferior da caixa «Calcular ortofoto», com a zona, a interpolação e as opções de saída](../../images/stereosat-ortofoto-opciones.png)

1. Abra um par e, se quiser usar um MDS, carregue-o no [painel «Camadas»](../panel-capas.md).
2. Clique em «Calcular ortofoto» no separador «Ortofoto», grupo «Ortorretificação».
3. Ajuste as opções e clique em «Calcular».
4. Escolha o nome do GeoTIFF. O nome proposto é `<imagen>_orto.tif`.
5. Acompanhe o progresso em [Tarefas em segundo plano](../tareas-en-segundo-plano.md).

| Opção | Valores | Predefinido |
|---|---|---|
| «Imagem de origem» | «Imagem esquerda» ou «Imagem direita» | Esquerda |
| «Tamanho do píxel (m)» | Superior a 0 | O tamanho de um píxel da imagem no terreno |
| «Alturas» | «MDS do painel Camadas» ou «Altura constante» | «MDS do painel Camadas» |
| «Altura elipsoidal constante (m)» | Apenas com «Altura constante» | A altura do cursor ou, se não tiver altura, a altura de referência do RPC |
| «Distância máxima de pesquisa para preencher falhas do MDS (m)» | De 0 a 100, inclusive; 0 desativa o preenchimento de falhas do MDS | 10 |
| «Zona» | «Cobertura da imagem» (a zona abrangida) ou «Retângulo» | Cobertura |
| «Este mínimo (m)», «Norte mínimo (m)», «Este máximo (m)», «Norte máximo (m)» | Apenas com «Retângulo» | O retângulo que contém a cobertura |
| «Interpolação» | «Vizinho mais próximo», «Bilinear» ou «Bicúbica» | «Bilinear» |
| «Guardar um canal alfa (de transparência)» | Sim ou não | Sim |
| «Guardar também um ficheiro TIFF World File (.tfw)» | Sim ou não | Não |
| «Adicionar a ortofoto ao painel Camadas» | Sim ou não | Sim |

Se houver vários MDS, o StereoSat usa, para cada ponto de saída, o primeiro da lista que fornece altura
nesse ponto. O preenchimento de falhas estima a
altura das pequenas zonas sem dados, como as que ficam junto a árvores.

A caixa de diálogo mostra o tamanho máximo estimado sem compressão. Durante o cálculo, o disco precisa de ter espaço livre
equivalente a quatro vezes esse tamanho.

## Ficheiros que grava

- Um GeoTIFF otimizado para a nuvem (COG, com mosaicos e níveis reduzidos) com todas as bandas da imagem
  e, se o escolher, um canal alfa. Com o canal alfa, os píxeis sem altura ou sem imagem ficam transparentes.
- Se o escolher, um ficheiro `.tfw`, um texto de 6 linhas com a posição e o tamanho do píxel.

## Limitações

O StereoSat não deteta oclusões: com um MDS, a ortofoto pode repetir fachadas sobre zonas do terreno que
não aparecem na imagem de origem. Também não une as duas imagens num mosaico.

## Mensagens frequentes

| Mensagem | O que fazer |
|---|---|
| «Nenhum MDS do painel Camadas fornece alturas. Carregue um MDS ou escolha uma altura constante.» | Carregue um MDS que abranja a zona |
| «O retângulo envolvente dos MDS do painel Camadas que fornecem alturas não se sobrepõe à cobertura da imagem ….» | Carregue um MDS da zona |
| «O tamanho do píxel tem de ser um número superior a 0 m.» | Introduza um número |
| «Com um tamanho de píxel de … m, a ortofoto teria mais de … píxeis por lado. Escolha um tamanho de píxel maior ou uma zona menor.» | Aumente o valor de «Tamanho do píxel (m)» |
| «O disco de … tem … GB livres e o cálculo precisa de … GB (quatro vezes o tamanho sem compressão da ortofoto).» | Liberte espaço ou escolha outro disco |
| «A ortofoto não pode substituir …. Se a imagem de destino estiver carregada no painel Camadas, remova-a e tente novamente.» | Remova-a do painel ou use outro nome |
