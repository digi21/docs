# Abrir imagens
<!-- id: stereosat.open-images -->
<!-- origen: 588834dd841266fad0d1f1a67d3e2bb53241b9a6 -->

O StereoSat abre imagens do seu computador e de um contentor do Azure Blob Storage (um repositório de ficheiros na
nuvem da Microsoft). Cada imagem aberta aparece no [painel «Camadas»](panel-capas.md).

## Formatos

| Formato | A partir do seu computador | A partir de um endereço Web (URL) |
|---|---|---|
| TIFF organizado em blocos (dividido em blocos quadrados) | Sim | Sim |
| COG (Cloud Optimized GeoTIFF, um TIFF organizado em blocos com níveis reduzidos) | Sim | Sim |
| TIFF em faixas (dividido em linhas) | Sim, após a conversão para COG | Não |
| JPEG 2000 (`.jp2`, `.j2k`) | Sim, após a conversão para COG | Não |
| Produto DIMAP (formato de distribuição de imagens como as Pléiades; abre-se o respetivo ficheiro `DIM_*.XML`) com imagens JPEG 2000 | Sim, após a conversão para COG | Não |

As amostras têm de ser números inteiros sem sinal de 8 ou 16 bits (12 bits com compressão JPEG).

## Coeficientes RPC

Para formar um par, as duas imagens precisam dos respetivos coeficientes polinomiais racionais (RPC), o modelo
que relaciona cada píxel com um ponto do terreno. O StereoSat procura-os:

- na própria imagem (etiqueta TIFF 50844);
- nos ficheiros da mesma pasta `<nombre de la imagen>.rpb`, `<nombre de la imagen>_rpc.txt`,
  `<nombre de la imagen>.json` e `DIM_*.xml`.

Se o StereoSat não encontrar os RPC de uma imagem de um par, pede-lhe que escolha o ficheiro. Se houver um
ficheiro `<nombre de la imagen>.digi3d_rpcba` junto da imagem, o StereoSat aplica essa correção aos RPC.
Esse ficheiro é criado pelo [ajustamento em bloco de RPC](extensiones/ajuste-en-bloque-de-rpc.md).

## Abrir ficheiros do seu computador

1. Prima «Adicionar imagens…» no painel «Camadas».
2. Selecione um ou vários ficheiros.
3. Prima «Abrir» no seletor de ficheiros.

Se ainda não houver nenhuma imagem visível no centro da janela:

- Com um ficheiro, o StereoSat apresenta essa imagem.
- Com dois ficheiros, o StereoSat apresenta-os como um par estereoscópico: o primeiro é a imagem do olho
  esquerdo e o segundo, a do olho direito.
- Com três ou mais, o StereoSat apresenta a primeira imagem e adiciona as restantes à lista do painel «Camadas».

Se já houver uma imagem ou um par visível, o StereoSat mantém o que está a ver: adiciona as novas imagens à
lista do painel «Camadas». Para as ver, use os botões da respetiva linha (ver [Painel «Camadas»](panel-capas.md)).

O comando «Abrir imagem…» da [caixa de comandos](cuadro-de-comandos.md) abre o mesmo seletor de ficheiros
que «Adicionar imagens…».
O comando «Abrir par estereoscópico…» pede dois ficheiros, um a seguir ao outro: primeiro a imagem esquerda e
depois a direita.

Um ficheiro TIFF local com uma única banda de vírgula flutuante de 32 bits é carregado como
[modelo digital de superfície](modelos-digitales-de-superficies.md), em vez de uma imagem.

## Converter um TIFF em faixas

O StereoSat apresenta a caixa «Converter o TIFF num COG?». O ficheiro original não é alterado.

1. Prima «Converter» para criar `<nombre>_cog.tif` na pasta da imagem, ou «Escolher localização…» para
   o guardar noutra pasta.
2. Aguarde até a conversão terminar. O StereoSat carrega a cópia.

## Converter um JPEG 2000 ou um produto DIMAP

Quando volta a abrir uma imagem JPEG 2000 ou um produto DIMAP, o StereoSat reutiliza o COG existente,
a menos que os ficheiros originais tenham sido alterados.

1. Consulte na caixa «Converter a imagem JPEG 2000 num COG?» o caminho do COG, o tamanho estimado e o
   espaço livre necessário.
2. Prima «Converter» ou «Escolher localização…».
3. Acompanhe o progresso em [Tarefas em segundo plano](tareas-en-segundo-plano.md).

As conversões são executadas uma de cada vez. As partes de um produto DIMAP formam uma única imagem. Num
par, o StereoSat carrega as duas imagens quando ambas as conversões terminam. «Converter» fica desativado
se o destino não for válido, e a caixa indica o motivo (por exemplo, o disco não tem espaço).

## Abrir a partir de um endereço Web

A ligação tem de apontar para um contentor público ou incluir uma assinatura de acesso partilhado (SAS, uma permissão
temporária incluída na ligação) que permita ler e listar. A ligação pode terminar numa pasta do
contentor.

1. Prima «Adicionar a partir de um URL…» no painel «Camadas».
2. Cole a ligação em «Ligação do contentor».
3. Prima «Mostrar imagens». As listas apresentam os ficheiros `.tif` e `.tiff`.
4. Selecione a imagem esquerda e a direita. Para carregar uma única imagem, escolha «(nenhuma)» em
   «Imagem direita».
5. Prima «Abrir».

O comando «Abrir imagem a partir de um URL…» apresenta a caixa com uma lista de imagens.
O comando «Abrir par estereoscópico a partir de um URL…» apresenta a caixa com listas separadas para as imagens esquerda
e direita. O StereoSat não guarda a assinatura SAS no registo nem na configuração.

## Mensagens de erro

| Mensagem | O que fazer |
|---|---|
| «A assinatura de acesso da ligação expirou em … Pede uma nova ligação.» | Peça uma nova ligação ao proprietário do contentor |
| «A assinatura de acesso tem de permitir ler e listar (sp=rl).» | Peça uma ligação com permissões de leitura e listagem |
| «O contentor não tem imagens .tif nem .tiff.» | Verifique a pasta da ligação |
| «A imagem não está organizada em blocos» | Se a imagem for remota, converta-a para COG e carregue-a para o contentor |
| «Coeficientes RPC não encontrados» | Copie o ficheiro RPC para junto da imagem ou escolha-o quando o StereoSat o pedir |
| «As imagens não se sobrepõem» | Escolha duas imagens que cubram o mesmo terreno |
| «As duas imagens são o mesmo ficheiro» | Escolha duas imagens diferentes |
| «Compressão não suportada», «Modelo de cor não suportado» ou «Formato de amostra não suportado» | Converta a imagem para um formato suportado |

Se a assinatura SAS expirar com a imagem aberta, o StereoSat pede uma nova ligação para o mesmo contentor.
