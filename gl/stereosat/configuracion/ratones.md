# Ratos
<!-- id: stereosat.config.ratones -->
<!-- origen: 06e963511c64ffbb2cdd23fe09c2abbc2bf5697a -->

A sección «Ratos» asigna unha función a cada rato ou trackball (rato de bóla) conectado. Un segundo
dispositivo pode controlar a altura do cursor, o punto do terreo da marca central, mentres o
principal move a imaxe. Cun só rato, a función «Rato XYZ» cambia a altura coa roda. A
función aplícase mentres está activado [«Mover a imaxe co rato»](../pestana-inicio/raton.md); a
roda dun rato XYZ cambia a altura tamén sen activar ese modo.

## Asignar unha función

1. Escolle o dispositivo en «Rato».
2. Escolle a súa función en «Función».

| Función | Que fai o dispositivo |
|---|---|
| «Rato XY: move o cursor» (predeterminado) | Despraza a imaxe; a roda cambia o zoom |
| «Rato XYZ: move o cursor e a roda cambia a súa altura» | Despraza a imaxe; a roda sobe e baixa o cursor |
| «Rato de Z: o movemento horizontal cambia a altura do cursor» | O seu movemento horizontal sobe e baixa o cursor |
| «Rato de Z: o movemento vertical cambia a altura do cursor» | O seu movemento vertical sobe e baixa o cursor |

Un rato de Z non despraza a imaxe. Un dispositivo que non está conectado aparece como «(non conectado)».

## Cambiar o zoom cun rato XYZ

Ao escoller «Rato XYZ», un aviso debaixo de «Función» lembra que a roda xa non cambia o zoom. Para
cambialo:

- Preme «Ampliar» ou «Reducir» no grupo [«Zoom»](../pestana-inicio/zoom.md).
- Preme Av Páx para ampliar ou Re Páx para reducir. Podes cambiar estas teclas en
  [«Atallos de teclado»](atajos.md); o aviso mostra as que están asignadas.
- Mantén premida Maiús e xira a roda.

## Pasos de altura por reconto

«Pasos de altura por reconto» está habilitado para un rato de Z. Indica canto cambia a altura con cada
reconto do sensor do rato (a unidade de movemento que envía o dispositivo), en pasos. Un paso é o
cambio de altura dunha muesca da roda. Admite de -100 a 100, ambos incluídos; o valor predeterminado é 1.
Un valor negativo inverte o sentido.

## Roda

| Situación | Roda | Maiús + roda |
|---|---|---|
| Rato XY, cunha parella | Zoom | Altura do cursor |
| Rato XYZ ou rato de Z, cunha parella | Altura do cursor | Zoom |
| Sen unha parella | Zoom | Zoom |

Sen capturar o rato, StereoSat non distingue que rato xira a roda: se un dos ratos conectados é
un rato XYZ, a roda de calquera deles cambia a altura.

O factor «Velocidade en Z» de [«Axustes de velocidade»](../pestana-inicio/raton.md) multiplica o cambio de
altura.

## Mostrar a mensaxe de captura do rato

«Mostrar a mensaxe de captura do rato», activado de xeito predeterminado, mostra sobre a imaxe como rematar a
captura e como liberar o rato temporalmente con Ctrl.
