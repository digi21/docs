# Tenda
<!-- id: stereosat.panel.store -->
<!-- origen: 3777dac5bb9f20df624ed72d44c6a1c2042d0131 -->

O panel «Tenda» instala [extensións](extensiones/README.md), que engaden funcións a StereoSat, desde
stereosat.xyz. De forma predeterminada, o panel está oculto no bordo dereito da xanela. Ábreo coa súa lapela «Tenda» ou co
comando `store` do [cadro de comandos](cuadro-de-comandos.md). Necesita conexión a Internet.

![Panel «Tenda» coa lista de extensións e a ficha dunha delas](../images/stereosat-tienda.png)

## A lista e a ficha

A lista separa «Instaladas» e «Dispoñibles». Ao seleccionar unha extensión aparece a súa ficha, coas
lapelas «Detalles», «Instrucións» e «Novidades».

| Control | Acción |
|---|---|
| «Buscar extensións» | Filtra a lista |
| «Buscar cun código de acceso» | Mostra unha extensión oculta co código de 20 letras e cifras, ou a ligazón, que che enviou o seu desenvolvedor |
| «Actualizar o catálogo» | Volve descargar a lista |
| «Cancelar a operación en curso» | Detén a descarga ou a instalación |
| «Pechar a ficha» | Volve á lista |
| «Ver a ficha en stereosat.xyz» | Abre a ficha no navegador |

## Instalar unha extensión

1. Selecciona a extensión.
2. Preme «Instalar».
3. Confirma no cadro «Instalar …». A extensión executa código no teu equipo cos mesmos permisos que
   StereoSat; Digi21 revisa cada versión antes de publicala.
4. Pecha StereoSat e volve abrilo. As extensións cárganse ao arrancar.

As extensións instálanse en `%LOCALAPPDATA%\StereoSat\extensions`.

## Licenza e demostración

Unha extensión de pagamento necesita que este equipo teña activada unha licenza do módulo da extensión
(ver [«Licenzas»](configuracion/licencias.md)). Algunhas ofrecen unha demostración gratuíta durante un número
de días.

1. Selecciona a extensión.
2. Preme «Pedir unha demostración».
3. Se aparece o cadro «Este equipo non está activado», continúa: StereoSat abre a páxina de rexistro no
   navegador e mostra o código na sección «Licenzas». Aproba o rexistro. StereoSat volve pedir a
   demostración.
4. Se a extensión non está instalada, instálaa. Reinicia StereoSat.

Cada conta e cada equipo poden ter unha soa demostración por módulo.

Se executas un comando dunha extensión de pagamento sen unha licenza para esa extensión, StereoSat mostra
«Licenza necesaria» co botón «Abrir a Tenda».

## Actualizar e desinstalar

StereoSat comproba as versións novas e mostra un aviso sobre a imaxe co botón «Abrir a Tenda».
Para actualizar, preme «Instalar a versión …» e reinicia StereoSat. Para quitar unha extensión, preme
«Desinstalar».

As versións beta (de proba) instálanse con «Instalar a versión beta …». Preme «Volver á versión estable …»
para substituír a versión beta instalada da extensión pola súa versión estable.

## Mensaxes frecuentes

| Mensaxe | Que facer |
|---|---|
| «Non se puido descargar de stereosat.xyz o catálogo da tenda ou a lista de versións retiradas.» | Comproba a conexión e preme «Actualizar o catálogo» |
| «Require StereoSat … ou posterior» | Preme «Actualizar StereoSat en Microsoft Store» |
| «O paquete descargado non coincide co manifesto asinado; non se instalou.» | Volve instalar a extensión |
| «A versión … publicouse despois da fin do soporte da túa licenza (…)» | Renova o soporte ou adquire unha licenza nova |
| «Licenza activada. Reinicia StereoSat para cargar a extensión.» | Reinicia StereoSat |
