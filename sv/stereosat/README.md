# StereoSat
<!-- id: stereosat -->
<!-- origen: 4ab35cd6ef81a965011817356cf86e282bf250a7 -->

StereoSat är ett gratisprogram för Windows som visar stereopar av satellitbilder. Ett stereopar består av två
bilder av samma terräng tagna från olika positioner. StereoSat läser de rationella polynomkoefficienterna
(RPC, den matematiska modell som kopplar varje pixel i en bild till en punkt i terrängen) från de två
bilderna, beräknar parets geometri och visar en bild för varje öga.

![StereoSat-fönstret med ett stereopar öppet som anaglyf, panelen ”Lager” till vänster och koordinaterna ovanpå bilden](../images/stereosat-ventana.jpg)

## Systemkrav

- Windows 10 version 2004 (OS-version 19041) eller senare, 64 bitar.
- Grafikkort som stöder Direct3D 11.
- Internetanslutning för att öppna bilder från en webbadress, hämta geoidmodellen i rutnät, öppna
  kartor, installera tillägg och aktivera licenser.

Gränssnittet finns på tyska, katalanska, spanska, baskiska, franska, galiciska, engelska, italienska, portugisiska, finska och svenska.
StereoSat använder språket i Windows. Om språket inte är något av dessa elva används engelska.

## Fönstrets delar

| Del | Innehåll | Sida |
|---|---|---|
| Menyfliksområde | Fliken ”Start” och flikar för installerade tillägg | [Fliken ”Start”](pestana-inicio/README.md) |
| Namnlist | Knappen ”Skapa supportärende”, knappen ”Visa Kom igång” med ett frågetecken och knappen ”Inställningar” med ett kugghjul | [Inställningar](configuracion/README.md) |
| Panelen ”Lager” | Inlästa bilder och digitala ytmodeller | [Panelen ”Lager”](panel-capas.md) |
| Bildområde i mitten | Bilden eller stereoparet samt markörens koordinater | [Kom igång](primeros-pasos.md) |
| Panelen ”Bakgrundsaktiviteter” | Förlopp för konverteringar, hämtningar och beräkningar | [Bakgrundsaktiviteter](tareas-en-segundo-plano.md) |
| Panelen ”Butik” | Installation av tillägg | [Butik](tienda.md) |

StereoSat sparar panelernas placering när du stänger fönstret och återställer den vid nästa start.

## Hjälp med tangenten F1

Tangenten F1 kör kommandot `help`, som öppnar hjälpsidan för det aktiva gränssnittselementet i
standardwebbläsaren, på gränssnittets språk. Till exempel:

- När panelen ”Lager” är aktiv öppnar F1 hjälpsidan för panelen ”Lager”.
- När inställningsfönstret är aktivt öppnar F1 hjälpsidan för det valda avsnittet.
- När en dialogruta eller panel för ett kommando är öppen öppnar F1 hjälpsidan för kommandot.
- När fliken ”Start” visas och inget annat element är aktivt öppnar F1 hjälpsidan för fliken ”Start”.

Om det saknas en hjälpsida för det aktiva gränssnittselementet öppnar F1 den här startsidan. Om du vill använda en annan tangent ändrar du kortkommandot
för `help` under [Kortkommandon](configuracion/atajos.md).

## Teknisk support

Om du vill ställa en fråga till Digi21 eller rapportera ett problem klickar du på knappen ”Skapa supportärende”
i namnlisten, till vänster om frågetecknet. Stegen beskrivs under
[Rapportera ett problem](configuracion/acerca-de.md#rapportera-ett-problem).

## Innehåll

- [Kom igång](primeros-pasos.md)
- [Öppna bilder](abrir-imagenes.md)
- [Panelen ”Lager”](panel-capas.md)
- [Digitala ytmodeller](modelos-digitales-de-superficies.md)
- [Fliken ”Start”](pestana-inicio/README.md)
- [Kommandoruta](cuadro-de-comandos.md)
- [Bakgrundsaktiviteter](tareas-en-segundo-plano.md)
- [Butik](tienda.md)
- [Inställningar](configuracion/README.md)
- [Tillägg](extensiones/README.md)

## StereoSats filer

| Fil eller mapp | Innehåll |
|---|---|
| `%APPDATA%\StereoSat\StereoSat.WinUI.configuracion.json` | Inställningar |
| `%APPDATA%\StereoSat\StereoSat.WinUI.layout.xml` | Panelernas placering |
| `%LOCALAPPDATA%\StereoSat\` | Geoidmodellen i rutnät, installerade tillägg med tillhörande data samt användningsbehörighet |
| `%TEMP%\StereoSat.WinUI.log` | Fellogg; skicka med den när du rapporterar ett problem |

I versionen som installeras från Microsoft Store kan Windows omdirigera `%APPDATA%` och `%LOCALAPPDATA%` till
programmets datamapp.
