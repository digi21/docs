# Atalhos de teclado
<!-- id: stereosat.config.atajos -->
<!-- origen: 8a6b63d0aeb45b503410dc0ae3f048ebb8b1d45a -->

A secção «Atalhos de teclado» atribui teclas aos comandos. Um atalho pode ser uma combinação, como
Ctrl+K, ou duas combinações seguidas, como Ctrl+K e depois Ctrl+L. Os atalhos predefinidos estão na tabela
da [caixa de comandos](../cuadro-de-comandos.md).

![Secção «Atalhos de teclado» com os campos para atribuir uma combinação e a tabela de comandos](../../images/stereosat-atajos.png)

A tabela mostra «Comando», «Nome do comando», «Atalho», «Predefinido» e «Nota». A nota indica se o atalho
predefinido não se aplica por entrar em conflito com outro atalho. «Pesquisar por comando, nome do comando ou teclas»
filtra a tabela.

## Atribuir um atalho

1. Clique na caixa «Combinação» e prima as teclas. Para um atalho de dois passos, prima em seguida
   a segunda combinação.
2. Escolha o comando em «Comando».
3. Clique em «Atribuir».
4. Se as teclas já estiverem atribuídas a outro comando, confirme em «Substituir o atalho?» com «Substituir».

O botão «Limpar a combinação» esvazia a caixa.

## Botões de cada linha

| Botão | Ação |
|---|---|
| «Selecionar este comando para capturar um atalho» | Coloca o comando no campo «Comando» |
| «Remover este atalho» | Deixa o comando sem esse atalho |
| «Repor os atalhos deste comando para o atalho predefinido» | Repõe o atalho predefinido |

As alterações aplicam-se sem reiniciar o StereoSat.

## Teclas especiais

- F1 é o atalho predefinido do comando `help`, que abre a ajuda. Pode atribuir outro atalho ao comando `help` ou remover o atalho desse comando.
- Esc sem Ctrl nem Alt não pode ser o segundo passo de um atalho, porque cancela a espera pelo segundo passo.
- O primeiro passo de um atalho de dois passos não pode ser também um atalho de um passo.
- Sem Ctrl nem Alt, algumas teclas são usadas pelo ribbon para navegar nele com o teclado. Se as atribuir, o
  ribbon deixa de as receber.

Os atalhos não funcionam enquanto escreve numa caixa de texto ou quando há uma caixa de diálogo ou um menu aberto. O atalho de
`help` funciona nesses casos se for uma tecla de função (F1 a F24) ou uma combinação com Ctrl ou Alt que não seja
usada para editar texto. As combinações usadas para editar texto, como Ctrl+C, ficam excluídas.
