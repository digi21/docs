# Tarefas en segundo plano
<!-- id: stereosat.panel.background-tasks -->
<!-- origen: 74d47b9eb450f49b06c77857d9204cb3db94093f -->

O panel «Tarefas en segundo plano», debaixo da imaxe, mostra os traballos longos que StereoSat executa
mentres segues usando o programa:

- a conversión de imaxes JPEG 2000 e produtos DIMAP (formato de entrega de imaxes de satélite) a COG
  (Cloud Optimized GeoTIFF);
- a descarga da malla do xeoide EGM2008 (a diferenza entre alturas elipsoidais e alturas sobre o
  xeoide);
- os cálculos das extensións: MDS (modelo dixital de superficies), nube de puntos e ortofoto.

![Panel «Tarefas en segundo plano» cunha tarefa finalizada, unha con erro e outra en curso](../images/stereosat-tareas.png)

Sen tarefas, o panel mostra «Non hai tarefas en segundo plano». O panel reclama atención cando comeza unha
tarefa.

## Elementos dunha fila

Cada tarefa ten un nome, un estado, unha barra de progreso e un botón.

| Estado | Significado |
|---|---|
| Texto da fase en curso, por exemplo «Escribindo o COG» | A tarefa segue en marcha |
| «Cancelando…» | Premiches o botón de cancelar |
| «Tarefa finalizada» | A tarefa finalizou sen erros |
| «Cancelada» | A tarefa cancelouse |
| «Erro: …» | A tarefa fallou; o texto indica o motivo |

## Cancelar ou quitar unha tarefa

1. Preme o botón «Cancelar» dunha tarefa en curso para detela. StereoSat borra os ficheiros
   temporais.
2. Preme o botón «Quitar» dunha tarefa rematada para eliminar a súa fila.
3. Preme «Quitar as tarefas rematadas» para eliminar todas as filas que non están en curso.

StereoSat non quita ningunha fila automaticamente. Unha solicitude de cancelación recibida mentres a tarefa escribe
os ficheiros de destino pode non interromper a escritura; nese caso, a tarefa finaliza e escribe os
ficheiros de destino.

## Pechar StereoSat con tarefas en curso

StereoSat mostra o cadro «Pechar StereoSat?» co número de tarefas en curso.

1. Preme «Non pechar StereoSat» para seguir traballando. É a opción predeterminada.
2. Preme «Cancelar as tarefas e pechar» para detelas. StereoSat agarda ata 30 segundos a que rematen
   e mostra «Cancelando as tarefas en segundo plano antes de pechar StereoSat…».
