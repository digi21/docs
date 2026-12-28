# Geoide
<!-- id: stereosat.config.geoide -->
<!-- origen: ebfa9fe30ee4deac9aa8f35966d7bab543707498 -->

A secção «Geoide» permite transferir a grelha do geoide EGM2008. O geoide é a superfície de referência das
alturas ortométricas (as usadas nos mapas), e EGM2008 é o modelo gravitacional terrestre de 2008 da
National Geospatial-Intelligence Agency (NGA). A grelha, de 1 minuto de arco, ocupa 933 MB (1 MB = 1.000.000
bytes) e não está incluída no StereoSat.

A grelha é necessária para:

- mostrar a altura EGM2008 do cursor (ver [«Coordenadas»](coordenadas.md));
- usar um [modelo digital de superfície](../modelos-digitales-de-superficies.md) (MDS) com alturas EGM2008;
- introduzir alturas EGM2008 em «Ir para coordenadas» e no ficheiro de pontos do ajuste em bloco de RPC
  (coeficientes polinomiais racionais).

## Transferir

1. Clique em «Transferir».
2. Confirme em «Transferir a grelha EGM2008?».
3. Acompanhe o progresso nesta secção ou em [Tarefas em segundo plano](../tareas-en-segundo-plano.md). Clique em
   «Cancelar» para interromper a transferência.

O estado passa de «Não transferida» para «Transferida (…)». A grelha é guardada em
`%LOCALAPPDATA%\StereoSat\Mallas`.

## Eliminar

1. Clique em «Eliminar».
2. Confirme em «Eliminar a grelha EGM2008?». O StereoSat deixa de mostrar alturas EGM2008.

## Erros

| Mensagem | O que fazer |
|---|---|
| «A transferência falhou: …» | Verifique a ligação e o espaço livre e volte a transferir |
| «o ficheiro transferido não tem o tamanho esperado. Transfira-o novamente.» | Volte a transferir |
| «o servidor não enviou dados durante 60 segundos. Tente novamente a transferência.» | Tente novamente mais tarde |
| «Não foi possível eliminar a grelha: …» | Corrija a causa indicada na mensagem, por exemplo um ficheiro em utilização, e volte a eliminar |
