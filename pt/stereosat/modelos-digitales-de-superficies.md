# Modelos digitais de superfície
<!-- id: stereosat.dsm -->
<!-- origen: 6d509edf1d0f8e3e4dad13b52ec2f05184eec020 -->

Um modelo digital de superfície (MDS; em inglês, DSM) é uma grelha que guarda a altura do terreno e do
que existe sobre ele (edifícios, árvores). O StereoSat usa os MDS carregados para colocar o cursor à altura
correta e as extensões usam-nos para calcular ortofotos. O StereoSat não apresenta uma representação dos MDS.

## Requisitos do ficheiro

- Um ficheiro TIFF local com uma única banda de números de vírgula flutuante de 32 bits.
- Georreferenciação GeoTIFF (a posição da grelha no terreno) com o norte para cima e sem rotação.
- Um sistema de referência de coordenadas projetado com código EPSG (o registo de sistemas de
  coordenadas da Associação Internacional de Produtores de Petróleo e Gás (IOGP)).
- Alturas elipsoidais (medidas em relação ao elipsoide, como as dos coeficientes polinomiais racionais,
  RPC) ou alturas EGM2008 (referidas ao geoide do modelo gravitacional terrestre de 2008, código
  EPSG 3855).

## Carregar um MDS

1. Prima «Adicionar imagens…» no [painel «Camadas»](panel-capas.md).
2. Selecione o ficheiro do MDS. Pode selecionar imagens e MDS ao mesmo tempo.

O MDS aparece por baixo das imagens. Para o remover, prima o botão «×» da respetiva linha.

## Usar o MDS com «Projetar Z»

1. Abra um par.
2. Prima [«Projetar Z»](pestana-inicio/raton.md).

O cursor assume a altura do primeiro MDS da lista que tem uma altura na sua posição, interpolada entre as
4 células vizinhas. Onde nenhum MDS tem uma altura, o StereoSat calcula-a por correlação das duas
imagens. O StereoSat escreve «(MDS)» ou «(correlação)» a seguir à altura que apresenta sobre a imagem.

## MDS com alturas EGM2008

Para usar alturas EGM2008 é necessária a grelha do geoide (933 MB), que contém a diferença entre as
alturas elipsoidais e as EGM2008. Se carregar um MDS EGM2008 sem a ter, o StereoSat apresenta a caixa
«Grelha do geoide EGM2008 não transferida»:

1. Prima «Sim» para transferir a grelha em segundo plano, ou «Não» para a transferir mais tarde na secção
   [«Geoide»](configuracion/geoide.md) da configuração.

Sem a grelha, a linha do MDS termina em «· EGM2008 (grelha não transferida)» e «Projetar Z» não usa esse MDS.

## Erros de carregamento

A caixa «Não foi possível carregar o MDS» indica o motivo:

| Motivo da mensagem | Causa |
|---|---|
| «Não é possível abrir como TIFF» | Não é possível ler o ficheiro |
| «não é um MDS suportado» | Não tem uma única banda de vírgula flutuante de 32 bits |
| «não tem georreferenciação GeoTIFF» | O ficheiro não indica onde está a grelha |
| «a grelha tem de estar orientada a norte, sem rotação» | A grelha está rodada |
| «tem de ser projetado» ou «não tem código EPSG» | O sistema de coordenadas não é suportado |
| «tem um sistema de referência de coordenadas vertical» | O sistema vertical não é EGM2008 |
| «Não é possível criar o sistema de referência de coordenadas EPSG» | O StereoSat não conhece esse código |

## Criar um MDS

A extensão [MDS e nuvem densa](extensiones/mds-y-nube-densa.md) calcula o MDS de um par. Se a opção
«Carregar o MDS quando o cálculo terminar» estiver ativada, o StereoSat carrega-o no painel «Camadas».
