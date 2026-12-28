# Digitala ytmodeller
<!-- id: stereosat.dsm -->
<!-- origen: 6d509edf1d0f8e3e4dad13b52ec2f05184eec020 -->

En digital ytmodell (DSM, från engelskans digital surface model) är ett rutnät med höjden för terrängen och
det som finns på den (byggnader, träd). StereoSat använder inlästa digitala ytmodeller för att placera markören på rätt
höjd, och tilläggen använder dem för att beräkna ortofoton. StereoSat ritar inte upp digitala ytmodeller.

## Filkrav

- En lokal TIFF-fil med ett enda 32-bitars flyttalsband.
- GeoTIFF-georeferering (rutnätets läge i terrängen) med norr uppåt och utan rotation.
- Ett projicerat koordinatreferenssystem med EPSG-kod (registret över koordinatsystem
  hos International Association of Oil & Gas Producers (IOGP)).
- Höjder över ellipsoiden (mätta från ellipsoiden, som i de rationella polynomkoefficienterna,
  RPC) eller EGM2008-höjder (relaterade till geoiden i jordens gravitationsmodell från 2008, kod
  EPSG 3855).

## Läs in en DSM

1. Klicka på ”Lägg till bilder…” i [panelen ”Lager”](panel-capas.md).
2. Välj filen med den digitala ytmodellen. Du kan välja bilder och digitala ytmodeller samtidigt.

Den digitala ytmodellen visas under bilderna. Klicka på knappen ”×” på dess rad för att ta bort den.

## Använd en DSM med ”Projicera Z”

1. Öppna ett stereopar.
2. Klicka på [”Projicera Z”](pestana-inicio/raton.md).

Markören får höjden från den första digitala ytmodellen i listan som har ett höjdvärde på markörens plats, interpolerat mellan de
4 intilliggande cellerna. Där ingen digital ytmodell har ett höjdvärde beräknar StereoSat höjden genom bildmatchning av de två
bilderna. StereoSat skriver ”(DSM)” eller ”(bildmatchning)” efter höjden som visas på bilden.

## DSM med EGM2008-höjder

För att använda EGM2008-höjder behövs geoidmodellen i rutnät (933 MB), som innehåller skillnaden mellan
höjder över ellipsoiden och EGM2008-höjder. Om du läser in en DSM med EGM2008-höjder utan att ha geoidmodellen visar StereoSat dialogrutan
”Geoidmodellen i rutnät för EGM2008 har inte hämtats”:

1. Klicka på ”Ja” för att hämta geoidmodellen i bakgrunden eller på ”Nej” för att hämta den senare i avsnittet
   [”Geoid”](configuracion/geoide.md) i inställningarna.

Utan geoidmodellen slutar raden för den digitala ytmodellen med ”· EGM2008 (rutnätet har inte hämtats)”, och ”Projicera Z” använder inte den digitala ytmodellen.

## Fel vid inläsning

Dialogrutan ”Den digitala ytmodellen kunde inte läsas in” anger orsaken:

| Orsak i meddelandet | Förklaring |
|---|---|
| ”kan inte öppnas som TIFF” | Filen kan inte läsas |
| ”är inte en digital ytmodell som stöds” | Filen består inte av exakt ett band med 32-bitars flyttal |
| ”saknar GeoTIFF-georeferering” | Filen anger inte var rutnätet ligger |
| ”rutnätet måste ha norr uppåt, utan rotation” | Rutnätet är roterat |
| ”måste vara projicerat” eller ”saknar EPSG-kod” | Koordinatsystemet stöds inte |
| ”har ett vertikalt koordinatreferenssystem” | Det vertikala systemet är inte EGM2008 |
| ”Koordinatreferenssystemet EPSG kan inte skapas” | StereoSat känner inte till koden |

## Skapa en DSM

Tillägget [DSM och tätt punktmoln](extensiones/mds-y-nube-densa.md) beräknar en digital ytmodell från ett stereopar. Om
alternativet ”Läs in DSM när beräkningen är klar” är aktiverat läser StereoSat in den i panelen ”Lager”.
