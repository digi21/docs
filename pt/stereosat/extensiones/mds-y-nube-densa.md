# MDS e nuvem densa
<!-- id: stereosat.dense-matching.compute-dsm -->
<!-- origen: 1663fc90df11224244adbedba096d9b667bb8be7 -->

A extensão «Calcular MDS» calcula as alturas da zona abrangida pelas duas imagens do par. Procura os
mesmos detalhes em ambas (correlação densa) e guarda o resultado como modelo digital de superfície (MDS,
uma grelha com a altura do terreno e do que existe sobre ele), como nuvem de pontos LAS (formato de
intercâmbio de nuvens de pontos) ou nos dois formatos. Precisa de um par com coeficientes polinomiais racionais (RPC) e
de uma [licença](README.md). As alturas são elipsoidais, como as dos RPC.

## Calcular

![Caixa «Calcular MDS» com o lado da célula, os ficheiros de saída e a estimativa do número de pontos](../../images/stereosat-mds.png)

1. Abra um par.
2. Clique em «Calcular MDS» no separador «MDS», grupo «Correlação densa».
3. Ajuste as opções e clique em «Calcular».
4. Escolha onde guardar cada ficheiro.
5. Acompanhe o progresso em [Tarefas em segundo plano](../tareas-en-segundo-plano.md).

| Opção | Efeito | Predefinido |
|---|---|---|
| «Lado da célula (m)» | O lado de cada célula do MDS. Um lado menor dá mais detalhe e demora mais tempo | O tamanho no terreno de um píxel da imagem esquerda |
| «Guardar o MDS como GeoTIFF» | Grava um GeoTIFF (TIFF com georreferenciação) | Ativada |
| «Carregar o MDS quando o cálculo terminar» | Adiciona o MDS ao painel «Camadas» | Ativada; apenas com o GeoTIFF |
| «Guardar uma nuvem de pontos LAS com a cor da imagem esquerda» | Grava a nuvem de pontos | Desativada |

Se ativar a saída de nuvem de pontos LAS, a caixa de diálogo indica o número máximo de pontos e o tamanho estimado
do ficheiro LAS.

## Ficheiros que grava

| Ficheiro | Nome proposto | Conteúdo |
|---|---|---|
| GeoTIFF | `<imagen izquierda>_mds.tif` | Alturas em metros armazenadas em vírgula flutuante de 32 bits, no sistema de coordenadas do par; -32767 indica uma célula sem altura |
| LAS 1.2 | O nome do GeoTIFF com `.las`, ou `<imagen izquierda>_nube.las` | Um ponto no centro de cada célula com altura, com a cor da imagem esquerda |

O cancelamento elimina os ficheiros temporários e mantém os ficheiros de destino que já existiam.

## Zonas sem altura

Uma célula fica sem altura se não for possível encontrar o mesmo detalhe nas duas imagens: superfícies uniformes,
água, sombras ou zonas ocultas. Os píxeis com todas as bandas no valor máximo, como o rebordo branco de uma
imagem, são considerados sem dados.

## Mensagens frequentes

| Mensagem | O que fazer |
|---|---|
| «O lado da célula tem de ser um número superior a 0 m.» | Introduza um número |
| «Escolha pelo menos uma saída: o GeoTIFF ou a nuvem de pontos LAS.» | Ative uma caixa de verificação para guardar |
| «O GeoTIFF e o ficheiro LAS não podem ser o mesmo ficheiro. Escolha um caminho diferente para cada ficheiro.» | Escolha dois caminhos |
| «Com um lado da célula de … m, o MDS teria mais de … células por lado. Escolha um lado da célula maior.» | Aumente o lado da célula |
| «Com este lado da célula, a grelha tem … células, mais do que os … pontos que um ficheiro LAS 1.2 admite. Escolha um lado da célula maior.» | Aumente «Lado da célula (m)» ou desmarque «Guardar uma nuvem de pontos LAS com a cor da imagem esquerda» |
| «Não é possível abrir o GeoTIFF em modo exclusivo para escrita. Se o MDS estiver carregado no painel «Camadas», remova-o do painel e calcule-o novamente. Detalhe: …» | Remova o MDS do painel |
| «Não foi possível ler a imagem …: …» | Verifique se a imagem continua acessível |
| «Os intervalos de alturas dos RPC das duas imagens (HEIGHT_OFF ± HEIGHT_SCALE) não se sobrepõem ou não são válidos.» | Verifique se cada RPC corresponde à respetiva imagem |
