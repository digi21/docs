# Grupo «Ir a»
<!-- id: stereosat.view.go-to-coordinates -->
<!-- origen: 7b96d4f7f497e3d44fde1aea47d1f511e2f3fe41 -->

O grupo «Ir a» da lapela «Inicio» leva o cursor, o punto do terreo da marca central, a unha
posición. Os dous botóns necesitan unha parella aberta e non teñen atallo por defecto. A escala e o xiro da
vista non cambian.

## Ir á orixe

«Ir á orixe» coloca o cursor no punto de orixe do modelo: a lonxitude, a latitude e a altura de
referencia dos coeficientes polinómicos racionais (RPC, o modelo matemático da imaxe) da imaxe
esquerda.

## Ir a coordenadas

![Cadro «Ir a coordenadas» cos tres sistemas de coordenadas e un ficheiro de puntos aberto](../../images/stereosat-ir-a-coordenadas.png)

1. Preme «Ir a coordenadas».
2. Escolle unha opción en «Sistema de coordenadas».
3. Escribe as coordenadas no cadro de texto, titulado «X Y [Z]» ou, con coordenadas xeográficas,
   «Lonxitude Latitude [h]». O cadro ábrese coa posición actual do cursor.
4. Preme «Aceptar».

| Sistema | Que escribes |
|---|---|
| «Proxectadas (UTM) + altura elipsoidal» | X (leste), Y (norte) e Z en metros. UTM significa Universal Transversa de Mercator |
| «Proxectadas (UTM) + altura EGM2008» | X e Y en metros, e Z en metros sobre o xeoide EGM2008, o modelo gravitatorio terrestre de 2008 |
| «Xeográficas WGS 84 + altura elipsoidal» | Lonxitude e latitude en graos decimais do sistema xeodésico mundial de 1984 (WGS 84), e altura en metros |

A altura elipsoidal mídese sobre o elipsoide WGS 84. A opción EGM2008 está desactivada se non
descargaches a malla do xeoide en [«Xeoide»](../configuracion/geoide.md).

Escribe 2 ou 3 números separados por espazos, comas, puntos e comas ou tabulacións. Usa o punto como
separador decimal, porque a coma separa números. Sen o terceiro número, o cursor conserva a altura
actual. Se «Proxectar Z» está activado e hai altura no destino, o cursor toma esa altura.

Se as coordenadas non son válidas ou o punto queda fóra dunha das imaxes, o cadro segue aberto e
mostra o motivo en vermello, por exemplo «O punto … queda fóra de polo menos unha das dúas imaxes da
parella.» ou «Agardábanse 2 ou 3 números (X Y Z) e atopáronse …».

StereoSat lembra o último sistema escollido.

## Escoller o punto dun ficheiro

1. Preme «Abrir ficheiro de puntos…» no cadro.
2. Selecciona un ficheiro de texto.
3. Fai clic nun punto da lista, que mostra «Nome», X, Y, Z e «Descrición». As súas coordenadas pasan
   ao cadro de texto.
4. Comproba que «Sistema de coordenadas» é o do ficheiro. StereoSat non converte as coordenadas.
5. Preme «Aceptar».

O ficheiro ten un punto por liña, co nome, X, Y, Z e unha descrición opcional, separados por
espazos, tabulacións, comas, puntos e comas ou o signo igual. Usa o punto decimal. StereoSat ignora unha
primeira liña de cabeceira e mostra o número das liñas non válidas. Exemplo:

```text
V1 431250.20 4475120.75 652.31 Esquina de nave
V2 431400.00 4475300.50 649.10
```
