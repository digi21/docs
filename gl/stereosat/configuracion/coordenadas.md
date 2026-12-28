# Coordenadas
<!-- id: stereosat.config.coordenadas -->
<!-- origen: 2ed8ff3a50070a8287d4d76169dc485029eb4b7c -->

A sección «Coordenadas» escolle que coordenadas do cursor mostra StereoSat sobre a imaxe, abaixo á
esquerda. O cursor é o punto do terreo da marca central. As coordenadas móstranse só cunha
parella aberta.

![Coordenadas UTM e altura elipsoidal do cursor sobre a imaxe](../../images/stereosat-coordenadas.jpg)

## Coordenadas horizontais

1. Escolle unha opción en «Coordenadas horizontais».

| Opción | Mostra |
|---|---|
| «Ningunha» | Nada |
| «Xeográficas (WGS 84)» | Lonxitude e latitude en graos con 7 decimais, no sistema xeodésico mundial de 1984 |
| «UTM» (por defecto) | Leste e norte en metros con 3 decimais e o nome do sistema da proxección Universal Transversa de Mercator |
| «Píxel do nivel 0» | Fila e columna en cada imaxe a resolución completa, con 1 decimal |

## Altura

1. Escolle unha opción en «Altura».

| Opción | Mostra |
|---|---|
| «Ningunha» | Nada |
| «Elipsoidal» (por defecto) | A altura en metros sobre o elipsoide WGS 84, con 3 decimais |
| «Ortométrica (EGM2008)» | A altura en metros sobre o xeoide EGM2008 (modelo gravitatorio terrestre de 2008), con 3 decimais |

A altura ortométrica necesita a malla do [xeoide](geoide.md). Sen ela, StereoSat mostra «Malla EGM2008
non descargada (ver Configuración… → Xeoide)».

Con [«Proxectar Z»](../pestana-inicio/raton.md) activado, a altura remata en «(MDS)» se a dá un modelo
dixital de superficies ou en «(correlación)» se StereoSat a calcula comparando as dúas imaxes. Un valor que
non se pode calcular móstrase como «—».
