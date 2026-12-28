# Tarefas em segundo plano
<!-- id: stereosat.panel.background-tasks -->
<!-- origen: 74d47b9eb450f49b06c77857d9204cb3db94093f -->

O painel «Tarefas em segundo plano», por baixo da imagem, mostra os trabalhos demorados que o StereoSat executa
enquanto continua a usar o programa:

- a conversão de imagens JPEG 2000 e produtos DIMAP (formato de entrega de imagens de satélite) para COG
  (Cloud Optimized GeoTIFF);
- a transferência da grelha do geoide EGM2008 (a diferença entre alturas elipsoidais e alturas acima do
  geoide);
- os cálculos das extensões: MDS (modelo digital de superfície), nuvem de pontos e ortofoto.

![Painel «Tarefas em segundo plano» com uma tarefa concluída, uma com erro e outra em curso](../images/stereosat-tareas.png)

Sem tarefas, o painel mostra «Não há tarefas em segundo plano». O painel chama a atenção quando começa uma
tarefa.

## Elementos de uma linha

Cada tarefa tem um nome, um estado, uma barra de progresso e um botão.

| Estado | Significado |
|---|---|
| Texto da fase em curso, por exemplo «A escrever o COG» | A tarefa continua em curso |
| «A cancelar…» | Premiu o botão de cancelar |
| «Tarefa concluída» | A tarefa terminou sem erros |
| «Cancelada» | A tarefa foi cancelada |
| «Erro: …» | A tarefa falhou; o texto indica o motivo |

## Cancelar ou remover uma tarefa

1. Prima o botão «Cancelar» de uma tarefa em curso para a parar. O StereoSat elimina os ficheiros
   temporários.
2. Prima o botão «Remover» de uma tarefa terminada para eliminar a respetiva linha.
3. Prima «Remover as tarefas terminadas» para eliminar todas as linhas de tarefas que não estão em curso.

O StereoSat não remove nenhuma linha automaticamente. Um pedido de cancelamento recebido enquanto a tarefa escreve
os ficheiros de destino pode não interromper a escrita; nesse caso, a tarefa termina e escreve os
ficheiros de destino.

## Fechar o StereoSat com tarefas em curso

O StereoSat mostra a caixa de diálogo «Fechar o StereoSat?» com o número de tarefas em curso.

1. Prima «Não fechar o StereoSat» para continuar a trabalhar. É a opção predefinida.
2. Prima «Cancelar as tarefas e fechar» para as parar. O StereoSat espera até 30 segundos que terminem
   e mostra «A cancelar as tarefas em segundo plano antes de fechar o StereoSat…».
