# StereoSat
<!-- id: stereosat -->
<!-- origen: 4ab35cd6ef81a965011817356cf86e282bf250a7 -->

O StereoSat é um visualizador gratuito de pares estereoscópicos de imagens de satélite para Windows. Um par
estereoscópico é um conjunto de duas imagens do mesmo terreno captadas a partir de posições diferentes. O StereoSat lê os
coeficientes polinomiais racionais (RPC, o modelo matemático que relaciona cada píxel de uma imagem com
um ponto do terreno) das duas imagens, calcula a geometria do par e apresenta uma imagem para cada olho.

![Janela do StereoSat com um par aberto em anaglifo, o painel «Camadas» à esquerda e as coordenadas sobre a imagem](../images/stereosat-ventana.jpg)

## Requisitos

- Windows 10 versão 2004 (compilação 19041) ou posterior, de 64 bits.
- Placa gráfica compatível com Direct3D 11.
- Ligação à Internet para abrir imagens a partir de um endereço Web, transferir a grelha do geoide, abrir
  mapas, instalar extensões e ativar licenças.

A interface está disponível em alemão, catalão, espanhol, basco, finlandês, francês, galego, inglês, italiano, português e sueco.
O StereoSat usa o idioma do Windows e, se esse idioma não for um dos nove, usa o inglês.

## Partes da janela

| Parte | Conteúdo | Página |
|---|---|---|
| Friso (faixa de opções) | O separador «Início» e os separadores das extensões instaladas | [Separador «Início»](pestana-inicio/README.md) |
| Barra de título | O botão «Criar um ticket de suporte», o botão «Ver o tutorial», com um ponto de interrogação, e o botão «Configuração», com uma roda dentada | [Configuração](configuracion/README.md) |
| Painel «Camadas» | As imagens e os modelos digitais de superfície carregados | [Painel «Camadas»](panel-capas.md) |
| Área da imagem, ao centro | A imagem ou o par e as coordenadas do cursor | [Primeiros passos](primeros-pasos.md) |
| Painel «Tarefas em segundo plano» | O progresso das conversões, das transferências e dos cálculos | [Tarefas em segundo plano](tareas-en-segundo-plano.md) |
| Painel «Loja» | A instalação de extensões | [Loja](tienda.md) |

O StereoSat guarda a posição dos painéis ao fechar a janela e restaura-a ao iniciar.

## Ajuda com a tecla F1

A tecla F1 executa o comando `help`, que abre no navegador predefinido a página de ajuda do
elemento ativo da interface, no idioma da interface. Por exemplo:

- Com o painel «Camadas» ativo, F1 abre a página do painel «Camadas».
- Com a janela de configuração ativa, F1 abre a página da secção selecionada.
- Com uma caixa de diálogo ou um painel de um comando aberto, F1 abre a página desse comando.
- Com o separador «Início» ativo e sem outro elemento ativo, F1 abre a página do separador «Início».

Se não houver uma página de ajuda para o elemento ativo da interface, F1 abre esta página inicial. Para usar outra tecla, altera o atalho
do comando `help` em [Atalhos de teclado](configuracion/atajos.md).

## Suporte técnico

Para colocar uma questão à Digi21 ou comunicar um problema, prime o botão «Criar um ticket de suporte»
da barra de título, à esquerda do ponto de interrogação. Os passos estão em
[Comunicar um problema](configuracion/acerca-de.md#comunicar-um-problema).

## Índice

- [Primeiros passos](primeros-pasos.md)
- [Abrir imagens](abrir-imagenes.md)
- [Painel «Camadas»](panel-capas.md)
- [Modelos digitais de superfície](modelos-digitales-de-superficies.md)
- [Separador «Início»](pestana-inicio/README.md)
- [Caixa de comandos](cuadro-de-comandos.md)
- [Tarefas em segundo plano](tareas-en-segundo-plano.md)
- [Loja](tienda.md)
- [Configuração](configuracion/README.md)
- [Extensões](extensiones/README.md)

## Ficheiros do StereoSat

| Ficheiro ou pasta | Conteúdo |
|---|---|
| `%APPDATA%\StereoSat\StereoSat.WinUI.configuracion.json` | As opções de configuração |
| `%APPDATA%\StereoSat\StereoSat.WinUI.layout.xml` | A posição dos painéis |
| `%LOCALAPPDATA%\StereoSat\` | A grelha do geoide, as extensões instaladas e os respetivos dados, e a autorização de utilização |
| `%TEMP%\StereoSat.WinUI.log` | O registo de erros; envia-o se comunicares um problema |

Na versão instalada a partir da Microsoft Store, o Windows pode redirecionar `%APPDATA%` e `%LOCALAPPDATA%` para a
pasta de dados da aplicação.
