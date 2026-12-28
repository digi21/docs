# Grupo «Imagem»
<!-- id: stereosat.group.image -->
<!-- origen: 6eb8edbc80142877e184b1f6cd355cedf52a0fd4 -->

O grupo «Imagem» do separador «Início» altera a apresentação das imagens. Não modifica os ficheiros. Os seus dois
botões abrem painéis de controlos ao serem premidos.

## Ajustes de imagem

![Painel pendente «Ajustes de imagem» com o brilho, o contraste e a gama](../../images/stereosat-ajustes-de-imagen.png)

| Controlo | Efeito |
|---|---|
| «Brilho (%)» | Clareia ou escurece; de -100 a 100, inclusive |
| «Contraste (%)» | Aumenta ou reduz a diferença entre claros e escuros; de -100 a 100 |
| «Gama» | Clareia ou escurece os tons médios; de 0,1 a 10 |
| «Negativo» | Inverte as cores |
| «Escala de cinzentos» | Mostra a imagem a preto e branco |
| «Repor» | Remove todos os ajustes |

Os ajustes aplicam-se às duas imagens e não são guardados: o StereoSat inicia sem ajustes.

## Bandas

Uma banda é cada um dos canais de uma imagem multiespectral. «Bandas» permite escolher as bandas apresentadas como
vermelho, verde e azul no ecrã.

![Painel pendente «Bandas» com «Falsa cor infravermelha» selecionada](../../images/stereosat-bandas.png)

| Opção | Mostra | Requisito |
|---|---|---|
| «Cor natural» | As cores que o olho vê (opção inicial) | Nenhum |
| «Falsa cor infravermelha» | A vegetação em tons vermelhos | 3 bandas ou mais, com infravermelho próximo, vermelho e verde |
| «Água e costa» | Pormenores da água e da costa | 3 bandas ou mais, com verde, azul e azul costeiro |
| «Uma banda em cinzentos» | A banda que escolher na lista | 2 bandas ou mais |
| «Personalizada» | As três bandas que escolher para vermelho, verde e azul | 3 bandas ou mais |
| «Repor» | Volta a «Cor natural» | |

As bandas de transparência não contam. As opções que a imagem não suporta estão desativadas. Num
par, as duas imagens têm de ter as bandas escolhidas. O painel indica a origem da ordem das
bandas:

- «Ordem das bandas lida dos metadados da imagem.»
- «Ordem das bandas escolhida no painel «Camadas».»
- «Ordem das bandas presumida. Para a alterar, clique com o botão direito na imagem em «Camadas».» Ver
  [Ordem das bandas](../panel-capas.md).

Uma imagem de vermelho, verde e azul não tem infravermelho nem azul costeiro, pelo que «Falsa cor infravermelha» e
«Água e costa» estão desativadas. O modelo de exemplo de [Primeiros passos](../primeros-pasos.md) tem 8
bandas e suporta todas as opções.

Para ver outras bandas:

1. Prima «Bandas».
2. Selecione uma opção.
3. Em «Uma banda em cinzentos» ou «Personalizada», escolha as bandas nas listas.

Com a disposição «Anaglifo», se os três canais não mostrarem a mesma banda, o anaglifo apresenta a cada
olho uma banda diferente e torna difícil perceber o relevo. O painel apresenta um aviso; prima «Mostrar em cinzentos» para
ativar «Escala de cinzentos».

A escolha mantém-se até fechar o StereoSat. Com imagens de 16 bits, o StereoSat ajusta
automaticamente o contraste de cada banda.
