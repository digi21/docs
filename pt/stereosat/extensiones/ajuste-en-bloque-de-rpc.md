# Ajuste em bloco de RPC
<!-- id: stereosat.rpc-bundle-adjustment.adjust -->
<!-- origen: 8f389071d6373a413f22c1ee8298fbd50c1f199a -->

A extensão «Ajuste em bloco de RPC» corrige os coeficientes polinomiais racionais (RPC, o modelo que
relaciona cada píxel com um ponto do terreno) das duas imagens do par para que coincidam com pontos
conhecidos. Usa pontos de apoio (com coordenadas conhecidas) e pontos de ligação (o mesmo detalhe medido nas duas
imagens, sem coordenadas conhecidas do terreno). Precisa de um par de imagens locais com RPC e de uma [licença](README.md).

![Painel «Ajuste em bloco de RPC» com os pontos medidos e a tabela de resíduos](../../images/stereosat-ajuste-rpc.png)

## Preparar o ficheiro de pontos

Um ponto por linha: nome, X, Y, Z e, se quiser, uma descrição. Os campos são separados por espaços,
tabulações, vírgulas, pontos e vírgulas ou pelo sinal de igual, e os números usam ponto decimal. Os ficheiros podem ser
`.txt`, `.csv` ou `.xyz`, em UTF-8 ou Windows-1252. Não pode haver dois pontos com o mesmo nome.

## Ajustar

1. Abra um par e clique em «Ajuste em bloco de RPC» no separador «Ajuste», grupo «Orientação». O painel
   abre-se à direita.
2. Escolha «Sistema de coordenadas do ficheiro»: «Projetadas (UTM) + altura elipsoidal», «Projetadas (UTM) +
   altura EGM2008» ou «Geográficas WGS 84 + altura elipsoidal». UTM é a projeção Universal Transversa de
   Mercator, WGS 84 é o sistema geodésico mundial de 1984 e EGM2008 é o geoide do modelo gravitacional de 2008,
   que requer a [grelha](../configuracion/geoide.md).
3. Clique em «Abrir ficheiro de pontos…», em «Ficheiro de pontos», e selecione o ficheiro.
4. Ative [«Mover a imagem com o rato»](../pestana-inicio/raton.md) (barra de espaços).
5. Selecione um ponto, clique em «Medir», posicione a marca sobre o detalhe em planta e em altura e prima o
   botão esquerdo.
6. Repita com os restantes pontos. Para um ponto de ligação, clique em «Adicionar ponto de ligação» e meça-o.
7. Reveja os resíduos.
8. Clique em «Aplicar» e confirme em «Substituir as correções do RPC».

## Botões e opções do painel

| Controlo | Ação |
|---|---|
| «Medir» | Mede o ponto selecionado |
| «Adicionar ponto de ligação» | Mede um novo ponto de ligação |
| «Remover medição» | Elimina a medição; se for um ponto de ligação, elimina também o ponto |
| «Saltar» | Seleciona o ponto de apoio seguinte sem medir |
| «Maior resíduo na imagem» | Vai para o ponto com maior erro em píxeis numa das imagens |
| «Maior resíduo no terreno» | Vai para o ponto de apoio com maior erro em metros |
| «Guardar relatório…» | Guarda um relatório de texto (nome proposto: `informe-ajuste-en-bloque-de-rpc.txt`) |
| «Aplicar» | Grava as correções, volta a mostrar o par e termina o comando |
| «Selecionar automaticamente o ponto de apoio seguinte e pedir a sua medição» | Ativada por predefinição |

A tabela mostra o «Nome», o «Tipo» («Apoio» ou «Ligação»), se está «Medido», a posição em píxeis em cada
imagem («Linha E (px)», «Col. E (px)», «Linha D (px)» e «Col. D (px)»; E corresponde à esquerda e D à direita) e as
coordenadas «E (m)», «N (m)» e «h (m)» (este, norte e altura elipsoidal). «Resíduos» resume a média, o máximo e o RMS (raiz da média dos quadrados).

## Que parâmetros são ajustados

| Pontos medidos | Ajuste |
|---|---|
| Apenas pontos de ligação, menos de 3 | A imagem esquerda não é ajustada; a direita é apenas deslocada |
| Um ponto de apoio e pelo menos um ponto de ligação | Apenas o deslocamento (A0, B0) de cada imagem |
| Apenas pontos de ligação, 3 ou mais, ou outros casos | Todos os parâmetros |

## Ficheiros que grava

«Aplicar» grava `<nombre de la imagen>.digi3d_rpcba` junto de cada imagem. O StereoSat lê-o sempre que
abre a imagem. Para remover a correção, elimine os dois ficheiros. A sessão de medições é guardada e
recuperada ao abrir o mesmo par.

## Mensagens frequentes

| Mensagem | O que fazer |
|---|---|
| «O ajuste requer imagens locais: uma imagem do par é remota.» | Transfira as imagens e abra-as a partir do seu computador |
| «Não foi possível ler o ficheiro de pontos …: …» | Corrija o ficheiro, por exemplo os nomes repetidos |
| «… linhas do ficheiro de pontos não são pontos de apoio (cada ponto precisa de nome, X, Y e Z) e foram ignoradas.» | Reveja essas linhas |
| «Sem resultado: o cálculo não convergiu.» | Reveja as medições e o sistema de coordenadas |
| «Não há nenhum resultado válido para aplicar.» | Meça pontos até haver um resultado |
| «… pontos de apoio não podem ser convertidos para o sistema de coordenadas do par (latitude ou longitude fora do intervalo, ou sem conversão) e não são usados: …» | Verifique o sistema escolhido |
